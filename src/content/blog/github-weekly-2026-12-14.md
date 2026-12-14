---
title: "GitHub 週榜前十：Magnitude、LangBot 與 OpenUI"
description: "12 月 14 日 GitHub Trending 週榜，從本機模型推論、聊天平台機器人到生成式介面，整理前十名的近況與適用範圍。"
publishDate: 2026-12-14T09:06:59+08:00
draft: false
featured: false
tags: [開源專案, AI Agent Workflow, 技術選型]
series: GitHub 熱門專案週報
seriesOrder: 7
cover: ../../assets/github-weekly-2026-12-14.webp
coverAlt: "深藍底白字的雙欄 GitHub 週榜，左欄列第 1 到 5 名，右欄列第 6 到 10 名，各附約略累積星數。"
---

Magnitude 本週排第一。它把模型分放到 GPU、系統記憶體和 SSD，讓原先放不進顯示記憶體的模型也有機會在本機跑。第五名 Basalt 也處理類似的問題，但針對 NVIDIA Blackwell。手上只有 Mac，兩個專案就不用從同一張效能圖開始比。

擷取時間為 2026 年 12 月 14 日 09:04（台灣時間）。資料來自 [GitHub Trending 官方週榜](https://github.com/trending?since=weekly)。保留 This week 的原始順序，程式語言和 Spoken Language 都不設限。累積星數和本週新增都是榜單當時的數字；GitHub 未列精確統計起訖。版本日期以 UTC 計。以下查核文件和發行說明，沒有安裝或實測上榜工具。

## 1. magnitudedev/magnitude

累積 19,028 星，本週新增 8,800 星。

[Magnitude](https://github.com/magnitudedev/magnitude)適合想用手上電腦跑開放模型的開發者。引擎可以把工作分配到 GPU、RAM 和 SSD；支援硬體多，不代表同一個模型在每台機器上都適合日常使用。12 月 13 日 [0.3.29 發行記錄](https://github.com/magnitudedev/magnitude/releases/tag/%40magnitudedev/cli%400.3.29)列出桌面及網頁聊天新增的圖片、純文字和 PDF 附件。拿自有的短 PDF 驗收時，可分開看附件有沒有正確讀入，以及加上附件後首字要等多久。若問題出在磁碟讀取，可接著看站內的 [Magnitude 推論引擎分析](/blog/magnitude-local-agent-inference-engine/)。程式庫採 [Apache-2.0](https://github.com/magnitudedev/magnitude/blob/main/LICENSE)。

## 2. RinDig/icm-architect

累積 12,002 星，本週新增 5,251 星。

[icm-architect](https://github.com/RinDig/icm-architect)用目錄表示流程順序、用 Markdown 保存工作狀態。適合原本用手動交接、每一步都有明確產物的流程，例如把來源查核、初稿和核對清單分開。README 說重整既有目錄時，會先提出遷移對照供批准。我會先從一個沒有未提交修改的副本試，檢查改名前後的相對連結，再看中途中斷的工作能不能從檔案接回來。目錄容易讀，但本身不負責並行鎖或權限隔離。專案採 [MIT](https://github.com/RinDig/icm-architect/blob/main/LICENSE)，[GitHub Releases](https://github.com/RinDig/icm-architect/releases)未列發行項。

## 3. langbot-app/LangBot

累積 24,418 星，本週新增 4,981 星。

[LangBot](https://github.com/langbot-app/LangBot)把模型、知識庫和工作流程接到聊天平台，適合已有 Slack 或 LINE 群組、不想另做客服介面的團隊。[官方文件](https://docs.langbot.app/en/)依平台分開說明設定。12 月 12 日的 [v4.12.2](https://github.com/langbot-app/LangBot/releases/tag/v4.12.2)加入對話中的工具呼叫和知識檢索進度，並擴充 Runner 檔案交換。先用兩個測試頻道與不同的合成文件，檢查一邊的檔案或引用不會出現在另一邊；進度提示只能說明流程走到哪裡，不能證明資料邊界沒問題。程式庫採 [Apache-2.0](https://github.com/langbot-app/LangBot/blob/master/LICENSE)。

## 4. mksglu/context-mode

累積 39,075 星，本週新增 3,596 星。

[Context Mode](https://github.com/mksglu/context-mode)適合經常讓開發代理讀大量測試與建置輸出的人。依 README，本機外掛把完整輸出存到 SQLite 索引，回傳代理查到的片段；託管 Gateway 是另一項服務。12 月 13 日 [v2.2.20](https://github.com/mksglu/context-mode/releases/tag/v2.2.20)修正清理專案儲存時誤判仍在使用的資料庫。在同一份含多個錯誤的測試日誌上，可對照有無索引時是否都找得到最後一個失敗案例，再記錄送入模型的文字大小。拿不到原始行號或漏掉第二個錯誤，就不值得只為少送文字而切換。專案採 [Elastic License 2.0](https://github.com/mksglu/context-mode/blob/main/LICENSE)，有託管服務等用途限制，不是 MIT。

## 5. jesdga95/basalt

累積 6,796 星，本週新增 3,397 星。

[Basalt](https://github.com/jesdga95/basalt)是面向 NVIDIA Blackwell 的本機推論引擎，專案說明列出 VRAM 不足時可把部分混合專家模型的專家權重放在系統 RAM。12 月 11 日掛出的 [v0.7.3](https://github.com/jesdga95/basalt/releases/tag/v0.7.3)發行說明列出 Qwen4-35B-A3B 在雙卡及批次解碼的變更。手上有相符的 GPU，先讀[平台與預編譯套件說明](https://github.com/jesdga95/basalt/blob/v0.7.3/docs/platforms.md)檢查驅動及系統版本。拿相同量化與提示長度測短請求、長請求和多請求，才能知道順序回覆快，還是一起送也快。程式庫採 [MIT](https://github.com/jesdga95/basalt/blob/main/LICENSE)。

## 6. BitterSecurity/Decepticon

累積 11,906 星，本週新增 3,924 星。

Decepticon 是以自主紅隊作業為定位的研究專案。查核時 GitHub 標為 latest 的版本仍是 10 月 28 日的 v2.2.2。[Apache-2.0 授權](https://github.com/BitterSecurity/Decepticon/blob/main/LICENSE)給的是程式碼使用條件，不給任何外部系統的測試權。防禦團隊如果在評估這類風險，可先盤點自家代理是否拿得到網路出口、長效憑證或不必要的寫入權。本期保留原名次，不提供操作流程。

## 7. thesysdev/openui

累積 23,405 星，本週新增 4,643 星。

[OpenUI](https://github.com/thesysdev/openui)讓模型用結構化描述挑選前端提供的元件，適合在聊天中顯示圖表或篩選器。它和[上期](/blog/github-weekly-2026-12-07/#7-thesysdevopenui)同樣排第七。這週的變化在 [dashboard-library 1.2.0](https://github.com/thesysdev/openui/releases/tag/%40openuidev%2Fdashboard-library%401.2.0)：日期區間支援預設和自訂區間，發行說明也列出前一期比較。驗收可挑月底、跨年、空資料各一個案例，對照畫面顯示與後端實際查詢區間。即使日期選單由模型產生，查詢仍由應用程式驗證。程式庫採 [MIT](https://github.com/thesysdev/openui/blob/main/LICENSE)。

## 8. Niko1221/Strata

累積 62,600 星，本週新增 9,653 星。

[Strata](https://github.com/Niko1221/Strata)是可在本機使用的模型工具，提供桌面程式和引擎。[v0.2.30](https://github.com/Niko1221/Strata/releases/tag/v0.2.30)於 12 月 12 日發布，更新 Qwen4-35B-A3B 的 Compact、Balanced 模型檔；公告當時說 Mac 維持 0.2.29。已有舊檔的話，不妨保留它，從[模型表](https://github.com/Niko1221/Strata/blob/v0.2.30/docs/MODELS.md)選可放進自己機器的候選，再拿同一條合成工單比較首字時間和工具結果。磁碟下載量不是推論時的記憶體占用。接開發代理的驗收方式可看[既有 Strata 實作分析](/blog/strata-responses-api-local-coding-agent-acceptance/)。程式庫採 [MIT](https://github.com/Niko1221/Strata/blob/main/LICENSE)，模型另查各自條款。

## 9. koala73/worldmonitor

累積 94,170 星，本週新增 2,340 星。

[World Monitor](https://github.com/koala73/worldmonitor)把新聞及地理資料帶到同一張地圖，適合需要找原始線索、整理事件時間線的人。[官方入門文件](https://www.worldmonitor.app/docs/getting-started)說明使用入口；12 月 7 日 [v2.11.11](https://github.com/koala73/worldmonitor/releases/tag/v2.11.11)記載地圖、圖例與彈窗的修正。用兩則來自不同來源的同一事件，檢查座標是哪裡、時間代表發生還是報導、匯總後能否回查原文。即時介面本身無法證明每一筆都是即時更新。程式庫採 [AGPL-3.0](https://github.com/koala73/worldmonitor/blob/main/LICENSE)，不替第三方圖資或新聞取得重用權。

## 10. stablyai/orca

累積 179,730 星，本週新增 19,830 星。

[Orca](https://github.com/stablyai/orca)是管理多個開發代理與工作區的工具，這週由[上期第六](/blog/github-weekly-2026-12-07/#6-stablyaiorca)來到第十。12 月 13 日的 [v1.4.309](https://github.com/stablyai/orca/releases/tag/v1.4.309)說，macOS 能辨識新版 agy 的登入，使用 Gemini API key 或 gcloud 時會顯示計費來源。值得用一個唯讀任務比對終端機與 Orca 是否採用預期帳號及計費路徑；新登入看得見，不代表保留的舊工作階段也會切過去。站內的 [agy 與 Orca MCP 驗收](/blog/agy-orca-http-mcp-upgrade/)說明為何新啟動和重新連線要分開測。程式庫採 [MIT](https://github.com/stablyai/orca/blob/main/LICENSE)。

## 從一個可重複的任務開始

想在 Mac 跑本機模型，我會先拿同一個小模型、同一份輸入，比對冷啟動、首字時間及一輪工具呼叫。換引擎時只改引擎；換量化時維持同一引擎。若正在做工單或客服介面，我會從 OpenUI 開始。用一個含空結果的唯讀畫面，和固定元件版比較。模型能產生畫面之後，才知道它有沒有省下原本要維護的版面。
