+++
title = '【SonarQube】使用 Docker Compose 架設程式碼品質檢測環境 (二) - 串接 GitHub App 與本機 SonarScanner 掃描實戰'
date = '2026-11-22T15:30:00+08:00'
slug = 'SonarQube-二-串接GitHub-App與Docker-SonarScanner本機掃描'
description = '延續 SonarQube Docker 環境架設，教學如何建立 GitHub App 串接 DevOps Platform Integrations 匯入儲存庫，並透過 Docker Compose Profile 與 .env 動態掛載本機專案目錄執行 SonarScanner 掃描。'
categories = ['DevOps', 'Docker']
tags = ['SonarQube', 'SonarScanner', 'GitHub App', 'Docker Compose', '靜態程式碼分析']
keywords = ['SonarQube GitHub App', 'DevOps Platform Integration', 'sonar-scanner-cli', 'Docker Compose profile scan', '程式碼掃描']
image = '/image/cover-sonarqube-github-scanner.png'
+++

## 前言

在上一篇《[【SonarQube】使用 Docker Compose 架設程式碼品質檢測環境 (一) - Server 與 PostgreSQL 部署](/posts/sonarqube-一-docker-compose-架設程式碼品質檢測環境/)》中，我們已經成功在本機啟動了 `http://localhost:9000` 的 SonarQube Server 與 PostgreSQL 16 資料庫。

接下來要解決兩個實際開發時最常面對的問題：
1. **如何把 GitHub 上的專案優雅地匯入 SonarQube？**（透過建立 **GitHub App** 串接 SonarQube 的 DevOps Platform Integration，不只能直接在畫面上勾選 GitHub Repo 匯入，權限控管也比傳統 Personal Access Token 更安全。）
2. **如何在不污染本機環境的前提下執行掃描？**（不需在本機安裝 JDK 或 SonarScanner CLI，直接利用我們在 `docker-compose.yml` 預留的 `scanner` 服務與 `.env` 設定，一行指令掛載本機資料夾完成掃描！）

---

## 一、建立 GitHub App 並與 SonarQube 串接

SonarQube 支援與 GitHub、GitLab、Bitbucket、Azure DevOps 等平台整合。串接完成後，你可以直接從 SonarQube 介面瀏覽並匯入自己的 GitHub 儲存庫。

整體串接流程如下：

```mermaid
sequenceDiagram
    participant GH as GitHub (GitHub App)
    participant SQ as SonarQube Server (:9000)
    participant Env as 本機 .env 設定檔
    participant Scanner as Docker SonarScanner

    GH->>GH: 1. 建立 GitHub App 並產生 Private Key (.pem)
    GH->>GH: 2. Install App 至個人帳號或組織儲存庫
    GH->>SQ: 3. 於 DevOps Platform Integrations 填入 App ID、Secret 與 Private Key
    SQ->>GH: 4. 驗證連線並讀取 GitHub Repositories 清單
    SQ->>SQ: 5. 點選匯入專案，取得 Project Key 與 Analysis Token (sqp_...)
    SQ->>Env: 6. 將路徑、Project Key 與 Token 寫入 .env
    Scanner->>SQ: 7. 執行 docker compose --profile scan run --rm scanner 上傳分析結果
```

### 1. 在 GitHub 建立 GitHub App

1. 登入 GitHub，點擊右上角頭像進入 **Settings** > 拉到最下方選擇 **Developer settings**。
2. 點選左側的 **GitHub Apps** > 點擊右上角 **New GitHub App**。
3. 填寫基本資訊：
   - **GitHub App name**：填入唯一名稱，例如 `sonarqube-yourname-desktop`。
   - **Homepage URL**：本機使用可填 `http://localhost:9000`。
   - **Callback URL**：填入 `http://localhost:9000/oauth2/callback/github`。
   - **Webhook**：如果是純本機 `localhost` 環境、沒有對外公開網址，可以先取消勾選 **Active**（若後續有搭配 Cloudflare Tunnel 對外，再開啟並填入網址）。
4. 設定 **Permissions（權限）**：
   - **Repository permissions**：
     - `Checks`：**Read and write**
     - `Commit statuses`：**Read and write**
     - `Contents`：**Read-only**
     - `Metadata`：**Read-only**
     - `Pull requests`：**Read and write**
   - **Organization permissions**（若有掃描組織 Repo 的需求）：
     - `Members`：**Read-only**
5. **Where can this GitHub App be installed?**：選擇 `Any account` 或 `Only on this account`，點擊 **Create GitHub App**。

### 2. 取得 App ID、Client Secret 與 Private Key (`.pem`)

建立完成後，在該 GitHub App 的設定頁記下或產生以下三項資訊：
1. **App ID**：位於頁面最上方（一串數字）。
2. **Client ID & Client Secret**：在 `Client secrets` 區塊點擊 **Generate a new client secret**，並立刻複製產生的 Secret。
3. **Private Key**：往下捲動到 `Private keys` 區塊，點擊 **Generate a private key**，瀏覽器會自動下載一個類似 `sonarqube-yourname-desktop.YYYY-MM-DD.private-key.pem` 的金鑰檔案。
4. **安裝 App（重要！）**：點選左側選單的 **Install App**，選擇你的 GitHub 帳號，並授權給所有儲存庫（All repositories）或你要掃描的指定儲存庫（Only select repositories）。**如果漏掉這一步，SonarQube 會找不到任何 Repo！**

> [!CAUTION]
> 下載的 `.private-key.pem` 私鑰檔與後續產生的 Token 屬於高機密憑證，請妥善保存在本機安全目錄，**切勿提交至公開的 Git 儲存庫**。

### 3. 在 SonarQube 設定 DevOps Platform Integration

1. 登入 `http://localhost:9000`，點選頂部選單的 **Administration** > **Configuration** > **General Settings**。
2. 在左側分類選擇 **DevOps Platform Integrations** > 切換到 **GitHub** 分頁 > 點擊 **Create configuration**。
3. 依序填入剛剛取得的資訊：
   - **Configuration Name**：自訂名稱（例如 `github-personal`）。
   - **GitHub API URL**：填入 `https://api.github.com`。
   - **GitHub App ID**：填入剛剛記下的數字 App ID。
   - **Client ID** 與 **Client Secret**：填入對應的值。
   - **Private Key**：用記事本或 VS Code 打開剛剛下載的 `.private-key.pem` 檔案，將從 `-----BEGIN RSA PRIVATE KEY-----` 到 `-----END RSA PRIVATE KEY-----` 的**完整內容（包含頭尾標記）**複製貼上。
4. 儲存後點擊 **Check configuration**，看到綠色的成功提示即代表 SonarQube 已成功連上 GitHub！

---

## 二、匯入專案並取得 Project Key 與 Token

完成 GitHub 串接後，建立檢測專案就變得非常直覺：

1. 點選 SonarQube 頂部選單的 **Projects** > **Create Project** > 選擇 **From GitHub**。
2. 畫面上會直接列出你授權給 GitHub App 的所有儲存庫，找到你要掃描的專案（例如 `travel-site` 或 `discord-channel-bot`），點擊 **Import**。
3. 選擇新程式碼基準（New Code Definition，一般可選 `Previous version` 或 `Number of days`）後完成建立。
4. 進入專案頁面後，SonarQube 會詢問分析方式（How do you want to analyze your repository?），請選擇 **Locally**：
   - **Step 1 - 產生 Token**：點擊 **Generate** 產生一組該專案專用的分析 Token（格式為 `sqp_...` 開頭），複製下來保存。
   - **Step 2 - 記下 Project Key**：畫面上會顯示系統為此 GitHub 專案產生的唯一識別碼（格式通常為 `<GitHub帳號>_<Repo名稱>_<UUID>`，若是手動建立的 Local Project 則是你自訂的名稱）。

---

## 三、設定 `.env` 與執行 Docker 版 SonarScanner

有了 **Project Key** 與 **Token** 後，我們完全不需要在 Windows 本機安裝 Java 或下載 `sonar-scanner` 執行檔，直接回到第一章建立的 `D:\Docker\SonarQube` 目錄即可。

### 1. 編輯 `.env` 設定檔

在 `D:\Docker\SonarQube\.env` 中填入要掃描的本機專案路徑與剛剛取得的專案資訊：

```env
# 要掃描的專案本機路徑（Windows 建議使用正斜線 /）
SCAN_PROJECT_PATH=D:/repository/travel-site

# SonarQube 專案設定
SONAR_PROJECT_KEY=your_project_key
SONAR_TOKEN=sqp_your_token_here
```

為什麼這樣設定就能運作？回顧我們在 `docker-compose.yml` 裡的 `scanner` 定義：

```yaml
  scanner:
    image: sonarsource/sonar-scanner-cli:latest
    container_name: sonar-scanner
    profiles:
      - scan
    environment:
      - SONAR_HOST_URL=http://sonarqube:9000
      - SONAR_TOKEN=${SONAR_TOKEN}
      - SONAR_SCANNER_OPTS=-Dsonar.projectKey=${SONAR_PROJECT_KEY} -Dsonar.sources=.
    volumes:
      - ${SCAN_PROJECT_PATH}:/usr/src
    networks:
      - sonarnet
```

當 `scanner` 容器啟動時，Docker Compose 會自動讀取同目錄下的 `.env`：
- 將本機的 `${SCAN_PROJECT_PATH}` 掛載到容器預設的工作目錄 `/usr/src`。
- 把 `${SONAR_PROJECT_KEY}` 與 `${SONAR_TOKEN}` 注入環境變數。
- 透過 `sonarnet` 內部網路直接把分析結果送到 `http://sonarqube:9000`（避開容器內連 `localhost:9000` 會指向容器自己的常見陷阱）。

### 2. 一行指令啟動程式碼掃描

確認 `sonarqube` 容器正在運行後，在 `D:\Docker\SonarQube` 目錄下執行：

```powershell
docker compose --profile scan run --rm scanner
```

- `--profile scan`：啟用帶有 `scan` Profile 的 `scanner` 服務。
- `run --rm scanner`：建立單次執行的容器，掃描結束後自動刪除該臨時容器，不殘留垃圾容器。

執行過程中，終端機會顯示各語言感測器（Sensors）的分析進度。當最後看到以下輸出，就代表掃描與報告上傳皆已完成：

```text
INFO: Analysis report generated in 152ms, dir size=428.5 kB
INFO: Analysis report compressed in 85ms, zip size=192.1 kB
INFO: Analysis report uploaded in 64ms
INFO: ANALYSIS SUCCESSFUL, you can find the results at: http://sonarqube:9000/dashboard?id=...
INFO: Note that you will be able to access the updated dashboard once the server has processed the submitted analysis report
INFO: EXECUTION SUCCESS
```

> [!NOTE]
> 掃描完成後，你的本機專案目錄底下會產生一個 `.scannerwork/` 暫存資料夾（裡面包含 `report-task.txt` 記錄該次任務的 `dashboardUrl` 與 `ceTaskId`）。記得在專案的 `.gitignore` 中加入 `.scannerwork/`，避免將掃描暫存檔提交進 Git。

---

## 四、檢視分析報告與多專案切換技巧

### 1. 在儀表板檢視檢測結果

回到瀏覽器的 `http://localhost:9000`，點進剛剛掃描的專案，就能看到完整的程式碼體檢報告：
- **Quality Gate（品質門檻）**：是否通過預設的 `Sonar way` 標準（針對新增程式碼的覆蓋率、重複率與零新弱點要求）。
- **Security（安全性）**：是否有潛在的資安漏洞（Vulnerabilities）或需要人工複核的 **Security Hotspots**（例如硬編碼憑證、不安全的正規表示式、命令執行或加密設定）。
- **Reliability（可靠性）**：可能導致執行期崩潰或非預期行為的 Bugs。
- **Maintainability（可維護性）**：影響可讀性與維護成本的 Code Smells 與預估修復技術債時間。

### 2. 如何快速切換掃描不同專案？

這套架構最方便的地方在於「**掃描配置與專案原始碼解耦**」。當我今天掃完 `travel-site`，接著想掃描另一個專案（例如 `discord-channel-bot` 或 `synology-drive-client`）時：
1. 完全不需要在各個專案裡安裝任何套件。
2. 只要打開 `D:\Docker\SonarQube\.env`，把 `SCAN_PROJECT_PATH`、`SONAR_PROJECT_KEY` 與 `SONAR_TOKEN` 換成目標專案的值（也可以在 `.env` 裡用 `#` 註解保留多組專案設定方便切換）。
3. 再次執行 `docker compose --profile scan run --rm scanner`，幾十秒後就能在 SonarQube 看到新專案的分析報告！

---

## 結論

總結這兩章的 SonarQube 實戰配置：
- **第一章**我們利用 `Docker Compose` 將 `SonarQube Community` 與 `PostgreSQL 16` 封裝在獨立的 `sonarnet` 內部網路，並做好 Volume 持久化。
- **第二章**我們透過 **GitHub App** 串接了 GitHub 儲存庫，並利用 Docker Compose 的 **`--profile scan`** 與 **`.env` 變數注入**，打造出零本機環境污染的一鍵掃描流程。

把這套環境建好之後，無論是日常開發的功能分支，還是請 AI Agent 大幅重構後的程式碼，都能隨時跑一次 `docker compose --profile scan run --rm scanner`，讓 SonarQube 幫你做一次全面的靜態品質與資安體檢！
