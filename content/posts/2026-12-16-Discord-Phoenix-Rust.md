+++
title = '【技術解析】Discord Phoenix - 甩掉 Electron 改 Rust 重寫，Chromium 為什麼這麼肥'
date = 2026-12-16T18:30:00+08:00
slug = 'Discord-Phoenix-Rust'
description = 'Discord Project Phoenix 底層解析'
categories = ['技術解析']
tags = ['Discord', 'Electron', 'Rust', 'Chromium']
image = '/image/cover-discord-phoenix.svg'
+++

![Discord Phoenix](/image/cover-discord-phoenix.svg)


## 1. 前言

本人最近看到 Discord 出新版，代號 **Project Phoenix**。

不是換皮，是整個用戶端重寫。

桌面甩掉 **Electron**，手機甩掉 **React Native**，改用 **Rust**。

本人以前寫過 Electron，package 大這件事很有感。

這篇從底層拆：Chromium 為什麼肥、Discord 為什麼換、換了之後取捨是什麼。

文件依據：

- InfoQ 報導：https://www.infoq.com/news/2026/11/discord-rust-rewrite-gpui-zed/

## 2. Discord Phoenix 是什麼

### 2.1 現況：Nitro 搶先體驗

- 2026-12-10 開放 **Nitro** 會員搶先體驗
- 設定裡打開 Phoenix，可以隨時切回舊版
- 正式版時間未定，穩定後免費給所有人
- 早期版有 bug，Android **Go Live** 目前壞的

### 2.2 為什麼要換

Discord 2015 上線，桌面選 Electron 是為了快速跨平台。

一份網頁程式碼跑 Windows、macOS、Linux，省人力。

代價慢慢浮現：

- **記憶體**用量一直被罵
- **啟動**慢
- 手機 React Native 在訊息列表這種高頻更新畫面容易卡

Discord 其實 2018 就開始用 Rust，基礎設施、語音、部分用戶端元件都搬過去了。

這次是把最後一塊用戶端也搬完。

官方內部版雙帳號登入約 **290MB**，冷啟動不到一秒，舊版約 5.5 秒。

數字是官方的，獨立實測還少，先當參考。

文件依據：

- Discord CTO Stanislav Vishnevskiy 公開說法，InfoQ 整理：https://www.infoq.com/news/2026/11/discord-rust-rewrite-gpui-zed/

## 3. Chromium 架構拆解

要懂 Electron 為什麼肥，先拆 Chromium。

Chromium 是 Google 開源的瀏覽器核心，Chrome、Edge、Brave 都是它的底。

### 3.1 單個 Renderer process 裡面有什麼

一個分頁的網頁內容，跑在一個 **Renderer process** 裡。

這裡把四個名詞抱在一起講分工，但要分清楚位置：**Blink 和 V8 在 Renderer 裡，Compositor 有一條執行緒在 Renderer 裡、最後的合成在 GPU process，Skia 的 GPU 後端也在 GPU process 那邊做光柵化。** 不是四個全部塞在同一個 process。

- **Blink**：排版引擎，從 WebKit 分叉。解析 HTML 建 DOM，解析 CSS 建 CSSOM，合併算 Layout，再 Paint 產生繪製指令（display list），不是直接畫像素
- **V8**：JavaScript 引擎，JIT 編譯跑網頁邏輯。JS 改 DOM 會觸發重排、重繪
- **Compositor**：圖層合成。Renderer 裡的 compositor 執行緒整理圖層、切 tile、送出 compositor frame，滾動和動畫盡量不卡主執行緒；最後由 GPU process 的 Viz 合成上螢幕
- **Skia**：2D 繪圖庫，負責把繪製指令光柵化成像素，GPU 後端在 GPU process 執行

四個分工接起來，才是一個分頁能顯示網頁的完整管線。

問題是，每個 Renderer 都帶一份 Blink 和 V8。

### 3.2 多 process 與沙盒

Chromium 不是單一程式，是多 process 架構：

- **Browser process**：主程序，管視窗、分頁，權限最高
- **Renderer process**：跑網頁，每個分頁或每個網站一個
- **GPU process**：管圖形硬體
- **Network process**：管連線

為什麼切這麼多？為了**隔離**。

一個分頁崩潰或被惡意網站攻擊，不會拖垮整個瀏覽器，也拿不到其他分頁資料。

Renderer 被**沙盒**關著，權限很低，碰檔案、網路都要透過主程序。

代價是每個 process 都有基礎記憶體開銷。

開 20 個分頁，就是 20 份 Renderer 疊上去。

安全和穩定換效能，這是 Chromium 的取捨。

### 3.3 渲染流程

流程大概這樣：

HTML、CSS、JS 進來，Blink 建 DOM 和 CSSOM，算 Layout，Paint 產生繪製指令，Compositor 整理圖層並送出 frame，GPU process 用 Skia 光柵化、合成上螢幕。

JS 在 V8 跑，隨時可能改 DOM，把流程打回去重算。

![Chromium 流程圖](/image/cover-chromium-flow.svg)

文件依據：

- Chromium 官方多 process 設計文件：https://www.chromium.org/developers/design-documents/multi-process-resource-loading
- Chromium 官方頁面顯示文件：https://www.chromium.org/developers/design-documents/displaying-a-web-page-in-chrome
- Chromium 官方 IPC 文件：https://www.chromium.org/developers/design-documents/inter-process-communication

## 4. Electron 為什麼肥

Electron 就是把 **Chromium + Node.js** 包起來，讓人用網頁技術寫桌面 App。

肥的原因三個：

- **package 大**：整包 Chromium 打進安裝檔，動不動上百 MB
- **記憶體重複**：系統裡開 Discord、VS Code、Slack，每個都自帶一份 Chromium，沒辦法共用
- **多 process 開銷**：瀏覽器的 tabs 架構原封不動搬進 App，單一視窗也要背主程序、Renderer、GPU、網路這一整套

本人 2022 年寫過 Electron，Html-Electron 和 NetMVC-Electron 兩個專案。

前端寫起來比純網頁麻煩，要處理 main 和 renderer process 溝通、IPC、打包。

package 大、啟動慢，當年就很有感。

文件依據：

- Electron 官方 Process Model 文件：https://az.electronjs.org/docs/latest/tutorial/process-model

## 5. Phoenix 新架構

### 桌面：Rust + GPUI

- **Rust** 核心直接管狀態
- **GPUI** 用 GPU 畫介面，Zed 編輯器團隊的框架
- 沒有 webview、沒有 Chromium、沒有 DOM、沒有 V8

### 手機：原生 view + Rust 核心

- 保留 iOS、Android 原生介面
- 邏輯跟桌面共用同一份 Rust 核心

### 網頁：HTML + WASM

- 網頁版維持 HTML 渲染
- 邏輯編譯成 **WebAssembly**，跟桌面手機共用核心
- 嵌入式網頁功能改走 OS webview

文件依據：

- GPUI 官方 README：https://github.com/zed-industries/gpui
- InfoQ 報導：https://www.infoq.com/news/2026/11/discord-rust-rewrite-gpui-zed/

## 6. 取捨與風險

好處：

- **效能**：啟動、記憶體、延遲都改善
- **跨平台**：邏輯一份，Linux overlay、macOS 功能有機會追平 Windows

風險：

- **GPUI 未滿 1.0**，API 還在變，Discord 要維護自己的 patch
- 以前 Chromium 幫忙處理的輸入法、無障礙、螢幕分享，現在要自己接 OS API
- Android Go Live 目前就是壞的，功能追平需要時間

文件依據：

- InfoQ 報導（GPUI、Go Live、官方數字）：https://www.infoq.com/news/2026/11/discord-rust-rewrite-gpui-zed/
- GPUI README（pre-1.0、breaking changes 警告）：https://github.com/zed-industries/gpui
- BetterDiscord 這類靠 Electron 注入的改版用戶端，換掉後原本的注入方式就沒地方掛，這塊要重新想（本人推論，官方沒公開說法）

## 7. 總結

這不是追新潮，是十年技術債到期。

Electron 當年幫 Discord 快速長大，現在規模到了，效能帳算不過來。

拿掉 Chromium 那層，記憶體降下來的主因是沒有 DOM、沒有 V8、沒有多 process 重複開銷，不是 Rust 本身有什麼魔法。

成敗看功能追平速度和 GPUI 穩定度。

本人判斷：方向合理，短期別急著切主力，等正式版穩定再說。

文件依據：

- InfoQ 報導：https://www.infoq.com/news/2026/11/discord-rust-rewrite-gpui-zed/
- Chromium 官方文件：https://www.chromium.org/developers/design-documents/multi-process-resource-loading