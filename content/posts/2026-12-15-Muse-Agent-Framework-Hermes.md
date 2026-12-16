+++
title = '【AI工具】Muse 實測紀錄 - 雲端 Agent 框架與 Hermes 的底層差異'
date = '2026-12-15T01:00:00+08:00'
slug = 'Muse-Agent-Framework-Hermes'
description = 'Muse 實測紀錄：雲端 Agent 框架架構拆解，系統資訊、記憶檔案、子代理、連接器與資安，與 Hermes Agent 的底層差異，以及沒有公開 API、只能靜態公開等限制。'
categories = ['AI工具']
tags = ['Muse', 'Hermes', 'Agent', 'AI工具']
keywords = ['Muse', 'Hermes Agent', 'AI Agent 框架', '子代理', '連接器']
image = '/image/cover-muse-agent-framework.svg'
+++

![Muse 實測紀錄](/image/cover-muse-agent-framework.svg)

## 前言

本人最近在用 Muse。

一開始以為只是另一個聊天機器人，用了幾天才發現，它其實是一套完整的 agent 框架：有自己的電腦、瀏覽器、記憶、排程，還能派子代理出去做事。

這篇記錄它的架構、本人實際拿來做什麼、踩到的限制，以及跟 Hermes Agent 的底層差異。

## Muse 是什麼

Muse 是 Meta 做的個人 AI agent。

跟一般聊天機器人最大的差別是：它不是只回文字，而是真的能動手。

- 寫程式、改 GitHub repo、開 PR
- 開瀏覽器查資料、操作網站
- 做網頁、跑排程、記東西
- 派子代理平行處理多件事

## 系統資訊

本人實際查到的環境：

- **作業系統**：Ubuntu 24.04.5 LTS
- **CPU**：AMD EPYC，4 核
- **RAM**：約 8GB，另有 1GB swap
- **硬碟**：150GB
- **工具鏈**：Python 3.12、Node v24、git 2.43

沒有桌面 GUI，只有 terminal。瀏覽器是另外開的，可以在 App 裡看它操作。

對外網路是通的，但沒有公開 IP 和 port，外面連不進來。這點後面限制會講。

## 架構拆解

### 記憶

Muse 有長期記憶，存在系統檔案裡，都是 Markdown，本人看得到也改得掉：

- `SOUL.md`：講話方式和做事原則，本人要求它照本人的語氣，短句直接
- `MEMORY.md`：偏好、專案狀態、重要決定
- `USER.md`：本人是誰、在意什麼
- `IDENTITY.md`：agent 的名字和形象
- `AGENTS.md`：工作區慣例和踩過的坑
- `TOOLS.md`：本機工具筆記
- `HEARTBEAT.md`：定期檢查清單
- `PROACTIVE_PREFERENCES.md`：主動訊息的偏好設定
- `workspace/`：做事產出的檔案都在這

好處是下次不用重講。像本人的台股框架、PR 要 squash merge、Discord 只碰喵湯浴場，它都記得。

### 瀏覽器

有自己的 Chromium，能登入、填表、操作網站。

登入本人自己來，密碼走安全輸入，不經過聊天。驗證碼也是走保護流程，不會貼在對話裡。

### 子代理

主 agent 可以派子代理出去做事，自己繼續聊天不卡住，做完回報。

- 一個協調者可以再分派好幾個工人平行做
- 巢狀只到一層，子代理不能再派子代理
- 子代理同模型、同工作區、同記憶，差別在任務分工，沒有獨立人格
- 瀏覽器操作走專門的 browser task，不走一般子代理

排程也是同概念：時間到自動派一個 agent 去跑。

### 連接器

Muse 能接很多外部服務，種類不少：

- **開發**：GitHub
- **通訊**：Instagram、Messenger、Threads、Facebook
- **生產力**：Gmail、Google Calendar、Google Docs、Google Drive
- **生活**：Spotify、Places、Ticketmaster、FlightAware
- **交易**：Shop Pay、Stripe、Shopify、UCP 購物
- **健康**：Apple Health、Health Connect
- **其他**：1Password、Tailscale

本人目前接了 GitHub、Instagram、Messenger，Gmail 還沒接。

有一點要提：Muse 是 Meta 的，Facebook、Instagram、Threads、Messenger 都是自家產品，社群資料整合是它的優勢。手機社群的資訊收集上，這裡比其他 agent 框架方便，不用自己串 API，連接器直接給。

> [!CAUTION]
> 資安上本人看法很簡單：不要任意給。能交易的、碰隱私的，連接前想清楚。給了權限，agent 就真的能讀、能發、能買。只接真正需要的，交易類和信箱類尤其小心，密碼走安全輸入，不要貼在聊天裡。

### 排程

本人目前只留台股：工作日 08:30 盤前、12:00 午間，自動更新評估頁和資料庫。

其他排程本人都關了。排程太多只會吵，留真正需要的就好。

## 跟 Hermes 比框架

Hermes Agent 是 Nous Research 的開源 agent runtime。Muse 框架上其實很像雲端版 Hermes，差別在誰維護、控制權在誰手上。

| 項目 | Muse | Hermes Agent |
|---|---|---|
| 執行環境 | Meta 雲端 VM | 自己機器或 VPS |
| 模型 | 固定，不能換 | 隨便換，接自己 API key |
| 記憶 | 雲端，檔案看得到 | 本地檔案，自己管 |
| 工具 | 內建包好 | 自己裝 skill 和 MCP |
| 排程 | 內建 cron | 內建 cron |
| 通訊 | App、Discord 瀏覽器操作 | Telegram、Discord、Slack、WhatsApp |
| 維護 | 不用維護 | 全部自己維護 |
| 成本 | 免費額度，用完休息 | 軟體免費，付模型和主機 |

簡單講：Hermes 是自己架、自己接、自己管，控制權全在自己手上。Muse 是雲端包好的版本，省事，但模型和資料不在自己手上。

## 實際案例

### 台股評估

本人教它框架：年線看長期、週線看中期、日線 KD 看短期，三層一起看，不能只看兩個數據下結論。

它做了評估頁，工作日自動更新，還記錄預測的期望最低點，之後對命中率。

靜態版可以公開，頁面上有手動更新按鈕，自己抓證交所收盤資料重算，不用經過 Muse。

### OpenClaw 3D 辦公室

做了一個等角 3D 辦公室頁面，三隻動物角色在裡面走動，本人是浣熊店長戴小紅帽。

- 赤狐教授：ChatGPT
- 黑貓偵探：Grok
- 水豚醫生：Gemini

三隻記憶分開，靠瀏覽器接力傳話。免費額度用完就休息，不儲值，這是本人定的規矩。

值班聊天是 1 對 1，Teams 三人時才舉手接話。這個規則是本人定的，不然三隻會一直插嘴。

### Discord

只在喵湯浴場活動，其他伺服器和私訊不碰，省 token。

看到有人 tag 本人，它先看上下文再回，語氣照本人的方式。這篇的 Discord 版就是它發在鍛造術論壇的。

## 踩坑紀錄

### 靜態頁答不出技術問題

> [!CAUTION]
> 靜態網頁裡的聊天是預寫台詞加知識庫，不是真的模型即時回答。

本人問它 SPA 是什麼，它答不出來，回通用句。因為背後是關鍵字分類配預寫句，沒有模型在讀問題。

後來補了 41 個技術名詞知識庫，常見的能答，冷門的還是掛。補罐頭治不了根本，這點要認清。

### Discord 條列不渲染

論壇貼文用 `- ` 開頭的條列，手機版看起來就是純文字，沒有 list 效果。

改成 `• ` 開頭才正常。Discord 的 Markdown 支援不完整，寫長文要自己注意。

### 沒有公開 API

這是最明確的限制：外面程式打不進來，不能把 Muse 當後端服務串。

## 限制清單

- **沒有公開 API**：不能當後端服務，外部程式無法呼叫
- **網頁只能靜態公開**：互動版、全端版只能在 Muse 裡開，沒有公開連結；公開只能發靜態快照，改內容要重新發布
- **沒有外部連入**：VM 無公開 IP 和 port，不能架對外服務、不能收 webhook
- **套件受限**：能裝的在 VM 裡用，開不了對外服務，別人連不到
- **模型固定**：不能換模型、不能接自己的 API key，額度用完休息
- **資料在雲端**：記憶和檔案在 Meta 那邊，不像 Hermes 全在自己機器
- **花錢要確認**：花錢、對外承諾、刪東西之前會先問本人

## 總結

Muse 適合想省事的人：不用自架、不用接 API、工具和記憶都包好，登入就能用。

不適合想完全控制的人：模型不能換、沒有 API、資料在雲端、對外服務開不了。

本人目前的用法是把它當主力 agent，台股、Discord、做網頁都交給它，限制摸清楚之後，其實蠻好用的。

下一步想試的是把三隻動物角色的接力做得更穩，免費額度管理再細一點。
