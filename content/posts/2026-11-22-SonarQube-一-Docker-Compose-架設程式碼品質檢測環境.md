+++
title = '【SonarQube】使用 Docker Compose 架設程式碼品質檢測環境 (一) - Server 與 PostgreSQL 部署'
date = '2026-11-22T15:00:00+08:00'
slug = 'SonarQube-一-Docker-Compose-架設程式碼品質檢測環境'
description = '記錄在 Windows / Linux 環境使用 Docker Compose 一鍵架設 SonarQube Community 與 PostgreSQL 16 的完整流程，包含持久化 Volume 規劃、內部網路配置與初始環境設定。'
categories = ['DevOps', 'Docker']
tags = ['SonarQube', 'Docker', 'Docker Compose', 'PostgreSQL', '程式碼品質']
keywords = ['SonarQube Docker Compose', 'SonarQube 安裝教學', 'PostgreSQL 16', '靜態程式碼分析', 'Code Quality']
image = '/image/cover-sonarqube-docker-setup.png'
+++

## 前言

最近看到不少新聞都在報導各種系統被 AI 找出漏洞甚至直接攻破。現在 AI 不只幫開發者寫程式，攻擊者同樣也在用 AI 自動化探測弱點、分析原始碼與發動攻擊——當攻擊方的效率因為 AI 大幅提升時，如果我們還是只靠人工看 code 或等出事才補救，防線很容易一下就被打穿。

與其擔心寫出來的專案哪天成為下一個被 AI 攻破的目標，**不如自己先在開發流程裡把弱點掃描機制強化起來！**

同時，我們自己日常在寫 Side Project（或搭配 AI 輔助開發）時，也很容易在不知不覺間留下硬編碼設定、沒檢查的外部輸入、不安全的正則表達式，或是各種邏輯瑕疵（Bugs）與壞味道（Code Smells）。因此我決定在自己的本機環境用 Docker 架設一套 **[SonarQube](https://www.sonarsource.com/products/sonarqube/)** 靜態程式碼分析與弱點掃描平台，在程式碼推上 GitHub 或部署上線前，先幫自己的專案做一輪資安體檢。

本系列文章將分成兩章，完整記錄我使用 Docker Compose 建立本機 SonarQube 弱點掃描環境的流程：
- **第一章（本文）**：為什麼需要本機弱點掃描，以及如何使用 `Docker Compose` 架設 `SonarQube Community` 與 `PostgreSQL 16` 伺服器環境。
- **第二章**：在 SonarQube 中串接 **GitHub App（DevOps Platform Integration）** 匯入儲存庫，並透過 Docker 版 `SonarScanner` 一鍵掃描本機專案。

---

## 一、已經有 GitHub CodeQL 與套件弱點掃描了，為什麼還要自己架 SonarQube？

有人可能會問：「GitHub 上面不是已經有內建 **Dependabot（套件弱點掃描）** 和 **CodeQL** 了嗎？」

沒錯，GitHub 確實有提供這些機制，但在實際開發 Side Project 時，只靠它們還是遠遠不夠：
1. **私有儲存庫（Private Repo）的限制**：GitHub 的 CodeQL（隸屬 GitHub Advanced Security）雖然對 Public Repo 免費，但對個人的 **Private Repo** 並不是免費開放的；很多還沒準備公開、或包含自用邏輯的 Side Project 根本用不到 CodeQL。
2. **套件掃描 vs 自身商業邏輯漏洞**：Dependabot 主要幫你盯第三方 `npm`、`Cargo`、`NuGet` 套件有沒有已知 CVE，但對於**我們自己（或 AI 幫我們）寫出來的邏輯漏洞、Security Hotspots（資安熱點）、未清理的路徑與認證流程缺陷**，套件掃描是抓不到的。
3. **本機「未 Push 前」的即時防線**：雲端 CI 掃描要等程式碼 Commit 甚至 Push 上去之後才會觸發（若不小心寫死金鑰，推上去那一刻就已經留在 Git 歷史裡了）。

而我們這次架設的 **`sonarqube:community` 是完全免費的社群版本（Community Edition）**！用 Docker 跑在自己電腦上：
- **零成本、不限 Private Repo 數量**：不管是公開還是私有的 Side Project 都能無限掃。
- **還沒 Push 前就能在本地先掃過一遍**：有效解決 Side Project 因為防護不足、推上線後很快被自動化 AI 工具找漏洞攻破的問題。

在「原始碼階段（SAST，靜態應用程式安全測試）」，SonarQube 社群版就能幫我們提前攔截四大類問題：

- **Security Vulnerabilities（資安弱點）**：直接標示出可被利用的安全性漏洞（例如路徑穿越 Path Traversal、SQL / 命令注入風險、不安全的加密演算法或憑證驗證缺口）。
- **Security Hotspots（資安熱點複核）**：這是 SonarQube 非常實用的機制，它會把高風險的敏感程式碼片段（例如處理認證、Cookie、外部請求、檔案讀寫或正規表示式 DoS 風險）特別抓出來，提供完整的互動式介面讓你逐一審查「這裡到底安不安全」。
- **Reliability（可靠性與 Bugs）**：找出空指標、未處理的例外、資源未釋放或死結等可能造成服務崩潰的錯誤。
- **Maintainability（可維護性與技術債）**：抓出過於複雜的函式（Cognitive Complexity）、重複程式碼與壞味道（Code Smells），避免專案越改越脆弱。

---

## 二、架構規劃：為什麼要搭配 PostgreSQL 與 Docker Profile？

很多初學者在第一次試跑 SonarQube 容器時，會直接執行單一的 `docker run sonarqube`，這時 SonarQube 會使用內建的 **H2 記憶體資料庫**。但官方明確標示 H2 僅供臨時評估使用，不支援版本升級，且一旦容器重建就可能面臨資料遷移困難。

因此，即使是個人開發使用的本機環境，也強烈建議直接採用 **`SonarQube + PostgreSQL`** 的標準組合。我們在 `docker-compose.yml` 中規劃了三個容器服務，並讓它們共處於同一個 Docker 內部網路 `sonarnet`：

```mermaid
flowchart LR
    subgraph DockerHost["Docker Compose 環境 (sonarnet 內部網路)"]
        SQ["sonarqube\n(sonarqube:community)\nPort: 9000"]
        DB[("db\n(postgres:16-alpine)\nPort: 5432")]
        Scanner["scanner\n(sonar-scanner-cli)\nprofile: scan"]
        
        SQ -->|JDBC 連線| DB
        Scanner -->|http://sonarqube:9000| SQ
    end

    Browser["開發者瀏覽器\nhttp://localhost:9000"] --> SQ
    LocalRepo["本機專案目錄\n${SCAN_PROJECT_PATH}"] -.->|唯讀/工作掛載 /usr/src| Scanner
```

這套配置有三個關鍵特點：
1. **資料完整持久化**：透過 4 個獨立的 Docker Named Volumes（`sonarqube_data`、`sonarqube_extensions`、`sonarqube_logs`、`postgresql_data`），確保檢測報告、自訂規則、外掛與資料庫在容器停止或更新後依然完整保留。
2. **內部網路隔離（`sonarnet`）**：PostgreSQL 的 `5432` Port 不需要對宿主機開放，只讓同在 `sonarnet` 內的 `sonarqube` 容器存取，既乾淨又安全。
3. **利用 `profiles: ["scan"]` 整合 Scanner**：我們把 `sonar-scanner-cli` 也寫進同一個 `docker-compose.yml`，但掛上 `scan` Profile。這樣平時執行 `docker compose up -d` 時只會啟動伺服器與資料庫；需要掃描程式碼時，再用單行指令喚醒 `scanner` 容器即可。

---

## 三、建立專案目錄與 `docker-compose.yml`

首先在本機建立一個專門存放 SonarQube 配置的資料夾（例如 `D:\Docker\SonarQube`），整體目錄結構非常精簡：

```text
D:\Docker\SonarQube\
├── docker-compose.yml
├── .env
└── README.md
```

接著建立 `docker-compose.yml`，完整內容如下（請將 `SONAR_JDBC_PASSWORD` 與 `POSTGRES_PASSWORD` 替換為你自己的強密碼）：

```yaml
name: sonarqube-services
services:
  sonarqube:
    image: sonarqube:community
    container_name: sonarqube
    depends_on:
      - db
    environment:
      - SONAR_JDBC_URL=jdbc:postgresql://db:5432/sonar
      - SONAR_JDBC_USERNAME=sonar
      - SONAR_JDBC_PASSWORD=your_strong_db_password
    volumes:
      - sonarqube_data:/opt/sonarqube/data
      - sonarqube_extensions:/opt/sonarqube/extensions
      - sonarqube_logs:/opt/sonarqube/logs
    ports:
      - "9000:9000"
    networks:
      - sonarnet
    restart: unless-stopped

  db:
    image: postgres:16-alpine
    container_name: sonarqube_db
    environment:
      - POSTGRES_USER=sonar
      - POSTGRES_PASSWORD=your_strong_db_password
      - POSTGRES_DB=sonar
    volumes:
      - postgresql_data:/var/lib/postgresql/data
    networks:
      - sonarnet
    restart: unless-stopped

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

volumes:
  sonarqube_data:
  sonarqube_extensions:
  sonarqube_logs:
  postgresql_data:

networks:
  sonarnet:
    driver: bridge
```

### 設定檔重點解析

- **`SONAR_JDBC_URL=jdbc:postgresql://db:5432/sonar`**：因為 `sonarqube` 與 `db` 都在 `sonarnet` 網路中，可以直接以服務名稱 `db` 作為主機名稱連線至 PostgreSQL。
- **`postgres:16-alpine`**：採用輕量化的 Alpine 版本 PostgreSQL 16，資源佔用極低且啟動迅速。
- **`profiles: ["scan"]`**：這是 Docker Compose 非常實用的功能。標記了 `profiles` 的服務不會在預設的 `docker compose up -d` 中被啟動，只有明確指定 `--profile scan` 時才會執行，非常適合用來封裝一次性執行的 CLI 工具容器。

---

## 四、啟動 SonarQube 服務與首次登入

### 1. 啟動容器

在 `D:\Docker\SonarQube` 目錄下開啟 PowerShell 或終端機，執行：

```powershell
docker compose up -d
```

接著可以檢查容器是否正常運行：

```powershell
docker compose ps
```

你應該會看到 `sonarqube` 與 `sonarqube_db` 兩個容器處於 `Up` 狀態（而 `scanner` 不會被啟動）。

### 2. 觀察啟動日誌

SonarQube 內部包含了 Web Server、Compute Engine 以及 Elasticsearch 索引引擎，因此**第一次啟動並建立資料庫 Schema 通常需要 1 到 2 分鐘**。可以透過以下指令即時觀察啟動進度：

```powershell
docker compose logs -f sonarqube
```

當在終端機看到類似以下訊息時，代表 SonarQube 已經準備就緒：

```text
sonarqube  | ... INFO  app[][o.s.a.SchedulerImpl] Process[ce] is up
sonarqube  | ... INFO  app[][o.s.a.SchedulerImpl] SonarQube is operational
```

### 3. 登入 Web 介面與修改預設密碼

打開瀏覽器前往：

```text
http://localhost:9000
```

首次登入請輸入官方預設的管理員帳號與密碼：
- **Login**：`admin`
- **Password**：`admin`

登入後系統會立即要求你修改預設密碼。修改完成後，就會進入 SonarQube 的主控台首頁！

---

## 五、常見問題與日常維護指令

### 1. Elasticsearch 啟動失敗：`max virtual memory areas vm.max_map_count [65530] is too low`

SonarQube 底層使用 Elasticsearch 來建立程式碼與問題索引，對系統的 `vm.max_map_count` 要求至少為 `262144`。如果在 Windows Docker Desktop (WSL2) 或 Linux 上看到容器啟動後自動退出，且 Log 提示 `vm.max_map_count` 太低，可以在 PowerShell 執行以下指令調整 WSL2 核心參數：

```powershell
wsl -d docker-desktop sysctl -w vm.max_map_count=262144
```

若是一般 Linux 主機，則可執行：

```bash
sudo sysctl -w vm.max_map_count=262144
```

調整完畢後，再重新執行一次 `docker compose up -d` 即可正常啟動。

### 2. 常用維護指令

平時如果不需使用 SonarQube，可以先將容器停止以釋放記憶體（因為有設定 Named Volumes，所有資料與設定都會完整保留）：

```powershell
# 查看 SonarQube 即時日誌
docker compose logs -f sonarqube

# 停止並移除容器（保留資料庫與 SonarQube 設定 Volume）
docker compose down

# 下次需要掃描時再次啟動
docker compose up -d
```

---

## 結論

透過這份 `docker-compose.yml`，我們只用一個指令就在本機建立好具備 PostgreSQL 16 持久化資料庫的 SonarQube 伺服器環境，而且完全不需要在電腦上手動安裝 Java、PostgreSQL 或設定複雜的系統環境變數。

伺服器架設好之後，下一篇《[【SonarQube】使用 Docker Compose 架設程式碼品質檢測環境 (二) - 串接 GitHub App 與本機 SonarScanner 掃描實戰](/posts/sonarqube-二-串接github-app與docker-sonarscanner本機掃描/)》我們將接著設定 **GitHub App 整合**，直接從 GitHub 匯入專案，並利用剛剛預留的 `scanner` 容器與 `.env` 配置，一鍵完成本機專案的程式碼品質掃描！
