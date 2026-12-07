---
title: "GitHub 週榜前十：Lean 形式化證明、Orca 與 OpenUI"
description: "2026 年 12 月 7 日 GitHub Trending 週榜。Anthropic 的 Lean 專案排第一，Orca 新增多儲存庫檢視，OpenUI 則把模型輸出的介面限制在應用程式提供的元件內。"
publishDate: 2026-12-07T09:05:56+08:00
draft: false
featured: false
tags: [開源專案, AI Agent Workflow, 技術選型]
series: GitHub 熱門專案週報
seriesOrder: 6
cover: ../../assets/github-weekly-2026-12-07.webp
coverAlt: "深藍色雙欄週榜，左欄從 formal-math 到 autoclip，右欄從 orca 到 diagram-design，十個專案各附名次及約略累積星數。"
---

本週排第一的是 Anthropic 的 Lean 形式化證明專案，累積 2,131 星。排第六的 Orca 累積 160,232 星，本週新增 15,240 星。這兩欄都不能拿來重排這份榜單。

如果手上有多個相關的儲存庫，我會先看 Orca 的新版原始碼控制檢視。如果要做的是讓模型產生表單或圖表，讀 OpenUI 的元件定義會更直接。想了解如何核對 AI 輔助寫出的數學證明，則可以從第一名的定理陳述和驗證設定開始讀。

## 榜單怎麼讀

2026 年 12 月 7 日 09:03:03（台灣時間）讀取 [GitHub Trending 官方週榜](https://github.com/trending?since=weekly)。保留 This week 的原始順序，不限程式語言及 Spoken Language。表上的週增是 GitHub 頁面當時顯示的數字，頁面未提供精確起訖。以下為文件與發行說明查核，沒有安裝或實測這十個專案。版本日期以 UTC 計。

## 1. anthropics/formal-math

累積 2,131 星，本週新增 949 星。

[formal-math](https://github.com/anthropics/formal-math)收錄用 Lean 4 寫成的數學證明。每個子目錄都有自己的編譯工具版本和依賴。適合想學形式化驗證的人從 [3SUM／APSP 的專案說明](https://github.com/anthropics/formal-math/tree/main/3sum-apsp)入手：五項主要陳述集中在一份短檔，與證明及建置設定分開。先核對定理的模型與前提，再看建置和比對器檢查什麼。Lean 通過不能代替閱讀者確認「被證明的陳述就是原本想問的問題」。

根目錄為 [Apache-2.0](https://github.com/anthropics/formal-math/blob/main/LICENSE)，[GitHub Releases](https://github.com/anthropics/formal-math/releases)當時未列發行項。

## 2. VoltAgent/awesome-design-md

累積 135,797 星，本週新增 5,939 星。

[awesome-design-md](https://github.com/VoltAgent/awesome-design-md)收集從網站歸納而來的 `DESIGN.md`，把字級、間距、色彩和元件習慣寫成代理可讀的規範。想讓幾張內部工具頁長得一致，可以從[索引](https://getdesign.md/)挑一份參考，把規則改成自己的色票和元件，再用同一份規範產生兩頁，比對欄位錯誤、鍵盤焦點和窄版有沒有一起照顧到。檔案的 [MIT 授權](https://github.com/VoltAgent/awesome-design-md/blob/main/LICENSE)不等於參考品牌的商標、字型和圖片也能搬走。[GitHub Releases](https://github.com/VoltAgent/awesome-design-md/releases)當時未列發行項。

## 3. p-e-w/heretic

累積 46,043 星，本週新增 2,057 星。

[Heretic](https://github.com/p-e-w/heretic)是變更語言模型輸出行為的研究工具。GitHub 儲存庫已於 11 月 28 日封存，榜上仍保留原名次。如果同一個模型名稱指向不同權重，基準就會失去可比性。先把原模型、修改版與各自授權分開登記，評估時同時保留一般任務品質和安全行為的結果；不要只看單項分數。

查得 [v2.1.0](https://github.com/p-e-w/heretic/releases/tag/v2.1.0)於 11 月 8 日發布；工具採 [AGPL-3.0 或更新版本](https://github.com/p-e-w/heretic#license)，不代表第三方模型也採同一授權。

## 4. mvanhorn/last30days-skill

累積 81,456 星，本週新增 4,233 星。

[Last30Days](https://github.com/mvanhorn/last30days-skill)延續[上期第六名](/blog/github-weekly-2026-11-30/#6-mvanhornlast30days-skill)。12 月 2 日 [v4.9.0](https://github.com/mvanhorn/last30days-skill/releases/tag/v4.9.0)修正 GitHub 來源對時間窗的處理，也修了讀取 HTTP 日期格式 `Retry-After` 的問題。拿一批已知發文日期的資料來核對，看上個月的熱門舊文會不會混進這週。沒查到的平台也要在結果中標清楚。社群貼文適合發現題目，發布前仍要回公告或原文確認。[執行規格](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/SKILL.md)另說明來源受設定影響，專案採 [MIT](https://github.com/mvanhorn/last30days-skill/blob/main/LICENSE)。

## 5. zhouxiaoka/autoclip

累積 22,653 星，本週新增 4,162 星。

[AutoClip](https://github.com/zhouxiaoka/autoclip)把訪談、教學或實況的長影片切成短片。12 月 6 日 [v1.6.9](https://github.com/zhouxiaoka/autoclip/releases/tag/v1.6.9)將本機轉錄和部分畫面處理隔離到背景程序，也在輸出前檢查磁碟空間。這比單看剪片品質更值得做一次驗收：拿一段自有的長訪談，分開記錄轉錄失敗與渲染失敗各自要重做多少。雖然[官方文件](https://autoclip.tv/en/)主打本機優先，是否將資料送出仍取決於所選模型、轉錄與發布服務。程式採 [MIT](https://github.com/zhouxiaoka/autoclip/blob/main/LICENSE)，不替影片或配樂取得使用權。

## 6. stablyai/orca

累積 160,232 星，本週新增 15,240 星。

[Orca](https://github.com/stablyai/orca)是用來管理多個開發代理和工作區的桌面工作台。[v1.4.292](https://github.com/stablyai/orca/releases/tag/v1.4.292)加入多儲存庫的原始碼控制檢視及合併的 PR／CI 指示；同日 [v1.4.293](https://github.com/stablyai/orca/releases/tag/v1.4.293)接著改善大型儲存庫移除 worktree 的速度。若以一個目錄管理兩個服務，可用一個綠燈 PR 和一個紅燈 PR 確認彙總畫面仍能帶你回到正確的儲存庫、分支與檢查結果。彙總介面不能代替原來的分支保護或審核。

想從實際用法開始，可看站內既有的 [Orca Bot 如何整理 GitHub CI 失敗](/blog/orca-bot-github-ci-triage/)；本期重點是版本新增的檢視。專案採 [MIT](https://github.com/stablyai/orca/blob/main/LICENSE)。

## 7. thesysdev/openui

累積 19,313 星，本週新增 3,232 星。

[OpenUI](https://github.com/thesysdev/openui)讓模型用 OpenUI Lang 描述介面，由前端把串流內容對應到應用程式提供的元件。README 列出 React、Vue、Svelte 和 Angular 的整合。12 月 4 日 [React 套件 1.2.1](https://github.com/thesysdev/openui/releases/tag/%40openuidev%2Freact-lang%401.2.1)調整相依版本。做工單助理時，可以先只開放摘要卡片和唯讀明細表，檢查回應在半途斷線時圖表不會消失或誤顯成完整結果。要真的修改工單，仍應走應用原本的權限與驗證；元件能顯示按鈕不代表模型有權寫入。[原始碼與比較資料](https://github.com/thesysdev/openui/tree/main/benchmarks)可供評估，專案採 [MIT](https://github.com/thesysdev/openui/blob/main/LICENSE)。

## 8. elementalsouls/Claude-BugHunter

累積 35,913 星，本週新增 7,983 星。

[Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)把資安研究流程與報告規範整理成 Claude Code 技能組。GitHub 列出的 [v2.1](https://github.com/elementalsouls/Claude-BugHunter/releases/tag/v2.1)是 6 月 5 日發行，提到工具自身的 CI 檢查；上榜不表示近期推出新版。對防禦團隊，值得對照的是報告能否標明影響範圍、證據及不確定性。可先用內部已修復的誤報和真實缺陷比較報告品質，不開自動外部測試，也不把歷史報告的條件當成目前產品的狀態。程式碼採 [MIT](https://github.com/elementalsouls/Claude-BugHunter/blob/main/LICENSE)，內容採 [CC BY 4.0](https://github.com/elementalsouls/Claude-BugHunter/blob/main/LICENSE-CONTENT)。

## 9. kunkundi/crossdesk

累積 12,065 星，本週新增 2,822 星。

[CrossDesk](https://github.com/kunkundi/crossdesk)提供跨平台遠端桌面及瀏覽器控制端。12 月 1 日的 [1.7.8 發行說明](https://github.com/kunkundi/crossdesk/releases/tag/v1.7.8-20261201)把目標、解碼與顯示幀率分開呈現。這三個數字比只看可選的 144 FPS 有用。拿兩台自己的測試機，對照有線和 Wi-Fi 下的顯示幀率與拖曳視窗的反應。可選幀率不是每台裝置都能達到的結果。部署前也要按[使用手冊](https://github.com/kunkundi/crossdesk/blob/dev/docs/USER_GUIDE_EN.md)確認控制權限與可信裝置設定。專案採 [GPL-3.0-only](https://github.com/kunkundi/crossdesk/blob/dev/LICENSE)。

## 10. cathrynlavery/diagram-design

累積 79,912 星，本週新增 4,658 星。

[Diagram Design](https://github.com/cathrynlavery/diagram-design)讓開發代理把架構、時序等圖存成含 SVG 的獨立 HTML。適合要把同一份設計圖給工程師審閱和離線開啟的團隊。試作時挑一張舊的時序圖，比對重新繪製後有沒有漏掉錯誤分支；再把輸出縮到 320 px，確認中文字、箭頭和長標籤都讀得清楚。[變更紀錄](https://github.com/cathrynlavery/diagram-design/blob/main/CHANGELOG.md)列出 2.6，也把離線系統字型選項列在未發布段落；[GitHub Releases](https://github.com/cathrynlavery/diagram-design/releases)未列發行項。專案採 [MIT](https://github.com/cathrynlavery/diagram-design/blob/main/LICENSE)，[隱私說明](https://github.com/cathrynlavery/diagram-design/blob/main/PRIVACY.md)另外描述品牌設定與外部資源行為。

## 本週可以先試哪個

如果工作同時跨兩個儲存庫，就拿已結案的 PR 試 Orca 的合併檢視，看看能不能少切幾次畫面，仍找得回原始 CI 結果。若正在做一個讓模型顯示表單的功能，先給 OpenUI 兩個唯讀元件，用同一份資料與普通固定版面比較。只要生成結果仍常要人回頭核對欄位，固定頁面就有保留的理由。
