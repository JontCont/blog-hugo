+++
title = '【Synology】為什麼我用 Tauri v2 + Rust 自己寫了一套 Synology Drive Client？與官方桌面版的技術差異全解析'
date = '2026-11-22T14:00:00+08:00'
slug = 'Synology-自製-Tauri-Rust-Synology-Drive-Client'
description = '解析為什麼放棄官方桌面同步工具，改用 Tauri v2、Rust 與 React 19 自製跨平台 Synology Drive Client：從 TCP 6690 改走純 HTTPS DSM Web API、區網直連突破 Cloudflare 100 MB 限制，到 SQLite 三方比對與防呆熔斷機制。'
categories = ['Synology', '桌面開發']
tags = ['Synology', 'Synology Drive Client', 'Tauri', 'Rust', 'React', 'SQLite']
keywords = ['Synology Drive Client', 'Tauri v2', 'Rust 同步引擎', 'DSM Web API', 'TCP 6690', 'Cloudflare 100MB', '區網直連']
image = '/image/cover-tauri-synology-drive-client.png'
+++

## 前言

在先前那篇《[【Synology】Drive Client 使用自訂網域連線失敗，但手機 App 正常](/posts/synology-drive-client-自訂網域連線失敗/)》中，我記錄過一個讓人非常困擾的現象：明明 NAS 已經透過自訂網域與反向代理設定好 HTTPS `443`，瀏覽器跟手機版 App 都能順暢連線，唯獨桌面版的官方 `Synology Drive Client` 死活連不上。

當時查出的根本原因是「**官方桌面版預設抓的是 `TCP 6690` 通訊埠，而不是標準的 HTTPS `443`**」。我猜想官方當初的設計邏輯，桌面版主要是預設給區網（Local）直連或是搭配 `QuickConnect` 的用戶使用；如果要用自訂 Domain，就得另外折騰設定或額外轉發 `6690` Port。

但我覺得這樣的設計實在太過繁瑣——**明明是同一個 Drive 服務，實在不應該把 Mobile 跟 Desktop 拆成兩套不同的連線邏輯！** 既然手機版與網頁版都能直接透過標準 HTTPS 反向代理運作，桌面端也應該能共用同一條通道才對。於是最後我決定自己動手，用 **Tauri v2 + Rust + React 19** 打造一套真正跨平台（Windows / macOS / Linux）、與網頁及手機端共用標準 HTTPS API 的輕量級桌面同步工具：`synology-drive-client`。

這篇文章就來聊聊：**為什麼要自己重造輪子？為什麼選擇 Tauri + Rust 這套技術框架？以及它跟官方桌面版 App 在底層技術與設計上有什麼差異？**

---

## 一、為什麼要自己寫一套？官方 Drive Client 的三大痛點

在使用官方版 Synology Drive Client 的過程中，最常踩到以下三個結構性的痛點：

### 1. Mobile 與 Desktop 協定分裂（`TCP 6690` vs 純 `HTTPS 443`）

現在很多人的家用或工作室 NAS 都會搭配自訂網域與反向代理（或 Cloudflare Tunnel），只對外統一走標準的 `HTTPS 443`。

然而官方卻把行動端與桌面端做成了兩套模式：
- **手機版 App / 網頁版**：直接走 `HTTPS 443` 反向代理，輸入自訂 Domain 就能通。
- **官方桌面版 Drive Client**：預設死抓 `TCP 6690`，主要是針對 Local 區網或 `QuickConnect` 用戶設計。如果要用自訂網域，不是得額外處理 `6690` 轉發，就是得退回 `QuickConnect Relay` 轉送（同步大檔時速度與延遲都受限）。

為了用一個桌面同步工具還要維護兩套不同的連線規則，實在太過繁瑣。既然 Synology DSM 與 Drive 本身就有完整的 **HTTPS Web API**，桌面端只要統一改走純 HTTPS Web API，就能直接共用現有的自訂網域與反向代理，完全不必搞兩套設定！

### 2. 外部代理的單檔上限與「內外網切換」的不便

就算全面改走 HTTPS 與 Cloudflare 代理，又會遇到第二個現實問題：**Cloudflare 免費方案對單次 HTTP 請求有約 `100 MB` 的上傳大小限制**（超過會直接回傳 `HTTP 413 Payload Too Large`），而 Synology Drive 的 Web API 上傳是單一 Multipart 請求，沒有分塊上傳機制。

更尷尬的是，當我帶著筆電回到家、明明跟 NAS 連在同一個 Wi-Fi 區網內，如果連線位址還是填外網的自訂網域，流量不但要繞一圈外部代理，還會被 100 MB 上限卡住；但如果要手動去設定裡把網址改成區網 IP，出門時又得改回來，非常不切實際。

### 3. 同步決策與刪除風險像個「黑盒子」

一般同步工具在背景運作時，使用者很難直觀看到「**目前佇列裡到底有哪些檔案在排隊？為什麼某個檔案同步失敗？**」

此外，傳統雙向同步最怕的就是「**誤刪連鎖反應**」——當某個資料夾路徑掛載異常或本機誤刪大量檔案時，如果同步引擎沒有剎車機制，遠端 NAS 上的資料也會在幾秒內跟著被清空。我希望同步規則能做到：
- 每個資料夾獨立設定**雙向同步**、**僅上傳**或**僅下載**。
- **預設不刪除檔案**；就算手動開啟「同步刪除」，也只移到資源回收桶，而且遇到「單次大量刪除」時必須自動熔斷中止。
- 兩邊同時修改同一份檔案時，**絕不盲目覆蓋**，必須保留雙份並列入「衝突管理」面板讓我自己確認。

---

## 二、自製版 vs 官方桌面版：核心技術與功能差異對照

為了清楚呈現兩者的設計取向，以下整理自製版 `synology-drive-client` 與官方桌面版的主要差異：

| 比較項目 | 官方 Synology Drive Client | 自製版 `synology-drive-client` | 解決的痛點與優勢 |
| :--- | :--- | :--- | :--- |
| **桌面底層框架** | C++ / Qt 傳統肥厚客戶端 | **Tauri v2 + Rust + React 19** | 共用系統原生 WebView2，安裝包極小、系統匣常駐記憶體極低 |
| **通訊協定** | 專屬同步協定（需 `TCP 6690`） | **純 HTTPS DSM Web API**（`443`） | 直接相容反向代理與 Cloudflare，免開 `6690` Port |
| **內外網大檔傳輸** | 固定單一連入位址或走 QC Relay | **智慧區網直連（LAN Direct Transfer）** | 依 Wi-Fi SSID 與連通性自動切換區網直傳，突破 Cloudflare 100 MB 限制 |
| **登入與憑證保存** | 本機自有設定檔管理 | **`SYNO.API.Auth` + 2FA OTP + OS Keyring** | Windows 認證管理員僅存 Session Token，絕不落盤明文密碼與 OTP |
| **Session 傳遞安全** | 專屬通道 | **HTTP `Cookie: id=<sid>` + `Zeroizing`** | 不把 `_sid` 放在 URL Query，防止反向代理 Access Log 洩漏憑證 |
| **同步決策引擎** | 封閉式內部狀態 | **SQLite `baseline` 三方比對純函式引擎** | 比對「本機 / NAS / 上次同步紀錄」，缺檔自動補回、決策完全透明 |
| **衝突處理機制** | 依預設規則覆蓋或重命名 | **強制保留雙份 + 獨立「衝突管理」視圖** | 本機自動另存 `(衝突副本 時間)` 再下載 NAS 版，並於 UI 集中追蹤 |
| **刪除保護機制** | 雙向同步預設直接連動刪除 | **預設關閉刪除 + 資源回收桶 + 大量刪除熔斷** | 單次刪除超過已同步檔案 50%（且 ≥10 個）自動中止計畫，防止誤刪災難 |
| **檔案總管圖示** | Shell Extension 同步圖示 | **Windows Cloud Files API (`cloud-filter`)** | 原生註冊 Windows Sync Root，顯示檔案總管「綠色勾／同步箭頭」 |

整體系統架構如下：

```mermaid
flowchart TB
    subgraph Frontend["前端介面 (React 19 + TypeScript + Vite)"]
        UI_Dash["總覽 KPI 與即時圖表"]
        UI_Folders["多資料夾同步設定"]
        UI_Queue["操作佇列與進度監看"]
        UI_Conflict["同步衝突管理"]
    end

    subgraph Backend["Tauri v2 核心同步引擎 (Rust)"]
        IPC["Tauri IPC (最小權限控制)"]
        Watcher["notify v8 本機即時監看"]
        Engine["folder_sync 三方比對引擎"]
        DB[("rusqlite (SQLite)\nbaseline / queue / conflicts")]
        Keyring["keyring (Windows 認證管理員)\n+ zeroize 記憶體清零"]
        CloudFilter["cloud-filter\nWindows 檔案總管同步圖示"]
        Router["智慧選路器 (lan.rs)\nWi-Fi SSID 檢查 + 區網探測"]
    end

    subgraph Network["連線路徑與 Synology NAS"]
        CF["外網自訂網域 (HTTPS 443)\n例如 Cloudflare 反向代理"]
        LAN["區網直連端點 (LAN HTTPS)\n避開 100 MB 單檔限制"]
        DSM["Synology DSM Web API\nSYNO.API.Auth / SynologyDrive.Files"]
    end

    Frontend <--> IPC
    IPC --> Engine
    Watcher -->|防抖 ≥30s| Engine
    Engine <--> DB
    Engine --> CloudFilter
    Engine --> Keyring
    Engine --> Router
    Router -->|區網可達 & 符合 Wi-Fi| LAN
    Router -->|外網或區網未命中| CF
    CF --> DSM
    LAN --> DSM
```

---

## 三、為什麼選擇 Tauri v2 + Rust + React 19 這套技術框架？

在決定自己寫桌面端時，技術選型是第一個關鍵。這套工具的核心定位是「**開機後就縮在右下角系統匣（System Tray）24 小時常駐背景的系統工具**」，因此我採用了 **Tauri v2 + Rust + React 19** 的組合。

### 1. 為什麼用 Tauri v2 而不是 Electron？

如果用 Electron 開發跨平台桌面應用，雖然前端生態系很方便，但每個 Electron App 都會打包一整套 Chromium 與 Node.js runtime：
- 安裝檔動輒 100~200 MB 起跳。
- 就算只是縮在系統匣背景待命，常駐記憶體往往也要吃掉 200~400 MB。

而 **Tauri v2** 的架構完全不同：
- **極致輕量的原生 WebView**：前端畫面直接渲染在作業系統內建的 WebView（例如 Windows 的 WebView2、macOS 的 WKWebView、Linux 的 WebKitGTK），不重複打包瀏覽器核心。
- **桌面級體驗鎖定**：透過 Tauri 設定與前端封裝，直接支援**單一實例（Single Instance）**、**關閉視窗自動縮至系統匣常駐**、背景失焦時自動改發 **Windows 系統原生通知**，並鎖定了一般網頁的右鍵選單、瀏覽器快捷鍵與誤觸縮放，用起來就像原生桌面軟體。

### 2. 為什麼後端同步引擎堅持用 Rust？

檔案同步本質上是高頻率的檔案系統 I/O、網路串流與狀態機運算。如果把這些邏輯放在前端 JavaScript 或單執行緒環境，遇到幾千個檔案掃描或幾百 MB 的大檔傳輸時，很容易卡死 UI 或造成記憶體暴增。

在這個專案中，所有核心邏輯全部由 **Rust** 在後端獨立執行：

```toml
[dependencies]
tauri = { version = "2", features = ["tray-icon"] }
tauri-plugin-single-instance = "2"
notify = "8"
rusqlite = { version = "0.37", features = ["bundled"] }
ureq = "3"
zeroize = "1"
trash = "5.4.0"

[target."cfg(windows)".dependencies]
cloud-filter = "0.0.7"
keyring = { version = "3", features = ["windows-native"] }
```

各個 Rust 模組的分工非常明確：
- **`notify` v8 即時檔案監看**：只用單一 Watcher 就能同時監看所有啟用中的本機同步資料夾，並自動忽略 `.synodl-part` 暫存檔、Office `~$` 鎖定檔、`desktop.ini`、`Thumbs.db`、`.DS_Store` 與符號連結（Symlink）。當本機有檔案異動時，等待距離上次同步結束滿 30 秒後自動觸發上傳。
- **`rusqlite` (Bundled SQLite) 狀態引擎**：內嵌 SQLite 資料庫，不依賴外部資料庫服務，用來持久化儲存同步基準線（`baseline`）、佇列（`operations`）與衝突紀錄（`conflicts`），程式重開也不會遺失同步狀態。
- **`ureq` v3 串流與 `.synodl-part` 原子下載**：上傳時以精確的 `Content-Length` 進行檔案串流；下載時則先串流寫入 `.synodl-part` 暫存檔，確認下載位元組大小與 NAS 完全一致後，才進行原子改名（Atomic Rename），徹底避免網路斷線留下損壞的半成品檔案。
- **`cloud-filter` 整合 Windows 檔案總管圖示**：在 Windows 上透過 Cloud Files API 將同步資料夾註冊為同步根（Sync Root），傳輸時即時標示為「同步中」，完成後標示為「已同步（綠色勾勾）」，不用自己寫複雜的 C++ COM Shell Extension！

### 3. 為什麼前端搭配 React 19 + TypeScript + Vite？

雖然同步引擎需要底層效能，但「設定與監控介面」則需要高度的可視化與互動體驗。透過 React 19 與 TypeScript：
- **總覽儀表板（Overview Dashboard）**：把背景同步服務狀態、本機 Watcher 事件數、同步佇列總計與待處理衝突做成一目了然的 KPI 卡片與每 2 秒即時更新的長條／折線圖。
- **操作佇列與進度可視化**：每個資料夾目前掃描到幾個檔案、正在上傳或下載哪一個檔案、已傳輸位元組數都能即時查看，也能隨時點擊「立即同步」或「取消同步」。
- **多國語言與版面切換**：內建繁體中文、簡體中文、英文、日文四語系即時切換，支援深色／淺色／跟隨系統主題，以及「寬版（1160×768）」與「精簡版（930×680）」兩種視窗解析度預設。

---

## 四、解決關鍵痛點的三大核心設計

除了框架本身，這套客戶端在實作上有三個特別針對 Synology NAS 玩家設計的亮點：

### 1. 純 DSM Web API 整合與資安強化（Cookie SID + Keyring + Zeroize）

我們徹底捨棄了 `TCP 6690` 與 WebDAV，直接對接 Synology 官方的 DSM Web API：
- **登入與 2FA 兩步驟驗證**：呼叫 `SYNO.API.Auth`（v6），支援帳號密碼與 6 位數 OTP 二階段驗證（錯誤碼 `403` 自動彈出 OTP 輸入視窗）。
- **密碼絕不落盤、記憶體自動清零**：勾選「記住登入」時，後端只會透過 `keyring` 將驗證後的 **Session Token** 與 NAS 位址存入 **Windows 認證管理員（Credential Manager）**，設定檔與資料庫裡完全不會有密碼。而在等待使用者輸入 OTP 的最多 5 分鐘期間，暫存在記憶體中的密碼則使用 `Zeroizing<String>` 包裝，一旦驗證完成、取消或逾時就會自動從記憶體清零。
- **以 `Cookie: id=<sid>` 取代 URL `_sid`**：許多串接 DSM API 的教學會把 `&_sid=...` 直接拼在下載或上傳的 URL 後面，這會導致敏感的 Session ID 被寫進反向代理或伺服器的 Access Log。我們依據 DSM Login Web API 規範，在下載、串流上傳與建立資料夾時改走明確的 `Cookie: id=<sid>` Header，並關閉自動 Redirect，大幅降低憑證外洩風險。

### 2. 智慧區網直連（LAN Direct Transfer）：自動繞開 Cloudflare 100 MB 限制

為了解決「外網走 Cloudflare 方便安全，但單檔超過 100 MB 會被 `HTTP 413` 擋下；回家想走區網又懶得手動改網址」的問題，我在連線設定中設計了**雙端點自動選路機制**：

```mermaid
flowchart LR
    Start["開始同步任務"] --> CheckLAN{"是否設定區網位址？"}
    CheckLAN -->|否| UsePublic["使用一般 NAS 位址\n(例如 Cloudflare HTTPS)"]
    CheckLAN -->|是| CheckWifi{"是否限定 Wi-Fi SSID？"}
    CheckWifi -->|有設定 SSID| MatchSSID{"目前 Wi-Fi 是否吻合？"}
    CheckWifi -->|未限定 SSID| ProbeLAN{"探測區網端點可達？"}
    MatchSSID -->|吻合| ProbeLAN
    MatchSSID -->|不吻合| UsePublic
    ProbeLAN -->|可連通| UseLAN["自動切換：使用區網直連\n(高速傳輸 / 無 100MB 限制)"]
    ProbeLAN -->|無法連通或列表失敗| UsePublic
```

1. **一般位址（必填）**：填寫外網隨時連得上的 HTTPS 網址（例如 `https://nas.example.com`）。
2. **區網位址與限定 Wi-Fi 名稱（選填）**：填寫家中的區網位址與家裡的 Wi-Fi SSID（支援多個以逗號分隔）。
3. **無感自動切換**：每次同步開始前，Rust 後端會檢查目前連線的 Wi-Fi SSID 並探測區網位址是否可達；只要連得通就自動改走區網直連（實機測試 148 MB 的 `.mp4` 影片檔可直接在區網高速上傳成功！），帶著筆電出門連不到的時候，則自動退回一般外網位址。
4. **代理 `HTTP 413` 智慧防呆**：萬一人在外網沒有區網可用，又剛好有超過 100 MB 的大檔被 Cloudflare 拒絕，系統會顯示明確提示並記住該大小門檻，在離開代理限制前不再無止境重傳該大檔，也不會把它計入連續失敗而中斷其他小檔案的同步。

### 3. 三方比對（Three-Way Comparison）與防誤刪熔斷機制

在 `folder_sync.rs` 中，同步決策被設計成可獨立單元測試的**純函式（Pure Function）**。每一輪同步都會將「**本機目前狀態**」、「**NAS 目前狀態**」與「**上次同步成功時的基準線紀錄（Baseline）**」進行三方比對：

| 本機狀態 | NAS 狀態 | 同步引擎決策（雙向模式） |
| :--- | :--- | :--- |
| 有修改 | 未修改 | **上傳新版本**（`conflict_action=version`，NAS 自動保留歷史舊版） |
| 未修改 | 有修改 | **下載取代本機舊版**（先寫入 `.synodl-part` 確認大小後原子置換） |
| **有修改** | **也有修改** | **觸發衝突保護**：本機檔改名為 `檔名 (衝突副本 時間).副檔名`，再下載 NAS 版，並寫入「衝突管理」 |
| 檔案遺失（未開同步刪除） | 檔案存在 | **缺檔自動補回**：從 NAS 重新下載回本機 |
| 檔案被刪除（已開同步刪除） | 未修改 | 將 NAS 上的檔案**移至 Drive 資源回收桶**（`permanent=false`，絕不永久刪除） |

此外，在新增同步資料夾時，後端 `validate_new_folder` 會嚴格檢查**父子資料夾重疊規則**（本機與 NAS 兩側只要選了父層就不能重複選子層，反之亦然）；而在開啟「同步刪除」時，除了保證「從未有同步紀錄的檔案絕不刪除」之外，只要**單次同步計算出的刪除數量超過已同步檔案總數的一半（且 ≥10 個）**，同步引擎就會立即觸發**大量刪除保護**並中止計畫，把誤刪風險降到最低。

---

## 五、開發與跨平台建置

整個專案採用標準的 npm 與 Cargo 工具鏈，並且已在 GitHub Actions 配置好跨平台 CI/CD（同時涵蓋 `ubuntu-22.04`、`windows-latest` 與 `macos-latest` Apple Silicon / Intel）：

```powershell
# 安裝前端相依套件
npm ci

# 啟動開發模式（React Vite + Tauri Desktop）
npm run tauri:dev

# 執行後端 Rust 單元測試（涵蓋三方比對、Cookie SID、路徑清理、區網選路等 60+ 項測試）
cargo test --manifest-path src-tauri/Cargo.toml --lib

# 打包正式版桌面安裝檔
npm run tauri build
```

> [!TIP]
> 針對 Linux 平台常見的 GTK/WebKit 相依套件 `glib 0.18.5` 迭代器記憶體安全問題（`RUSTSEC-2024-0429`），專案也透過 Cargo `[patch.crates-io]` 在本地 `src-tauri/vendor/glib-0.18.5` 回植了上游的指標修正與 `--release` 回歸測試，確保跨平台發佈的安全性。

---

## 結論

回頭看這次自製 `synology-drive-client` 的過程，最大的收穫並不是「把官方有的功能重寫一遍」，而是針對自己實際的使用場景做出取捨：

1. **在網路層**：用純 **HTTPS DSM Web API + 智慧區網直連** 取代了必須開 Port 的 `TCP 6690`，同時兼顧外網穿透的便利性與內網傳大檔的高速度。
2. **在框架層**：用 **Tauri v2 + Rust** 取代肥厚的傳統框架，讓 24 小時常駐系統匣的同步工具保持極致輕量，同時還能透過 `keyring` 與 `cloud-filter` 深度整合 Windows 認證管理員與檔案總管同步圖示。
3. **在資料安全層**：透過 **SQLite 三方基準線比對、衝突雙份保留與大量刪除熔斷機制**，讓每一次檔案同步都在可預期、可追蹤、可還原的安全邊界內執行。

如果你也曾經因為反向代理、Cloudflare 100 MB 限制或 `TCP 6690` 而對 NAS 桌面同步感到頭痛，透過 Tauri + Rust 搭配 DSM Web API 打造自己的同步工具，會是非常值得嘗試的一條路！
