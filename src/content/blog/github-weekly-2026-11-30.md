---
title: "GitHub 週榜前十：代理工作台、程式碼審查與自動化"
description: "2026 年 11 月 30 日 GitHub Trending 週榜前十。Plannotator 續居第一，n8n 的桌面代理 Nod 排第四；另看 Open Code Review 的 PR 快照和 AG-UI 的框架整合。"
publishDate: 2026-11-30T09:05:32+08:00
draft: false
featured: false
tags: [開源專案, AI Agent Workflow, 技術選型]
series: GitHub 熱門專案週報
seriesOrder: 5
cover: ../../assets/github-weekly-2026-11-30.webp
coverAlt: "米白底酒紅字週榜海報。左欄列 Plannotator、Stitch Skills、Modern Web Guidance、Nod、Open Code Review；右欄列 Last30Days、Chrome DevTools MCP、Trading Skills、AG-UI、Astryx。每項附名次與約略累積星數。"
---

Plannotator、Stitch Skills 和 Modern Web Guidance 仍排前三。[上期週報](/blog/github-weekly-2026-11-23/)列過它們，這次多了第四名 Nod。它把瀏覽器操作和使用者審核放在同一個桌面程式。另一個可直接拿現有 PR 試的改動，是第五名 Open Code Review 能固定審查的版本，避免審到一半分支更新，後面的人找不到同一份差異。

## 榜單與統計口徑

[GitHub Trending 官方週榜](https://github.com/trending?since=weekly)於 2026 年 11 月 30 日 09:01:15（Asia/Taipei）讀取。選擇 This week，全程式語言、不限 Spoken Language，保留 GitHub 排列。頁面沒有列出精確統計起訖。累積與本週新增星數都抄自當次榜單；封面只列約略累積星數。以下版本日期用 UTC，依公開資料整理，沒有安裝或實測這十個專案。

## 1. backnotprop/plannotator

累積 15,697 星，本週新增 1,370 星。

[Plannotator](https://github.com/backnotprop/plannotator)讓人用瀏覽器註解代理的計畫與程式差異。[上期](/blog/github-weekly-2026-11-23/#1-backnotpropplannotator)談的是命令卡。11 月 29 日的 [v0.29.8](https://github.com/backnotprop/plannotator/releases/tag/v0.29.8)新增單次工作階段停用 Inbox，以及從已存回覆恢復結束的 OpenCode 工作階段。若團隊常中斷等人回覆，可以用一個測試 repo 核對恢復後是否回到原任務、原分支。連結其他電腦前，另核對分享範圍和使用者權限。

來源：[README](https://github.com/backnotprop/plannotator/blob/main/README.md)、[MIT](https://github.com/backnotprop/plannotator/blob/main/LICENSE-MIT)／[Apache-2.0](https://github.com/backnotprop/plannotator/blob/main/LICENSE-APACHE)。

## 2. google-labs-code/stitch-skills

累積 14,306 星，本週新增 2,387 星。

[Stitch Skills](https://github.com/google-labs-code/stitch-skills)把設計稿、元件生成和素材上傳拆成不同技能，適合在設計與前端之間交接。公開 [v1.0](https://github.com/google-labs-code/stitch-skills/releases/tag/v1.0)仍是 5 月 18 日的版本；主線則在 11 月 29 日合入[驗證 props 型別別名的修正](https://github.com/google-labs-code/stitch-skills/pull/120)，兩者要分開看。如果現有 React 專案習慣替共享 props 宣告型別別名，可以拿不含客戶資料的元件來比對生成前後的 TypeScript 驗證；使用 Stitch MCP 要先配置連線。

來源：[README](https://github.com/google-labs-code/stitch-skills/blob/main/README.md)、[Apache-2.0](https://github.com/google-labs-code/stitch-skills/blob/main/LICENSE)、[上期設計交接案例](/blog/github-weekly-2026-11-23/#2-google-labs-codestitch-skills)。

## 3. GoogleChrome/modern-web-guidance-src

累積 11,773 星，本週新增 1,662 星。

[Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance-src)讓寫程式的代理查 Web API 用法和支援範圍。11 月 27 日[主線改動](https://github.com/GoogleChrome/modern-web-guidance-src/pull/3723)替內建 AI 指南補了實際瀏覽器驗證章節；[audit-data 發布項](https://github.com/GoogleChrome/modern-web-guidance-src/releases/tag/audit-data)是資料快照。做瀏覽器端功能時，可以挑一個翻譯功能，在團隊最低支援版本測功能不存在時的回退。只看到 API 或指南，仍不足以證明這台裝置能實際執行。

來源：[README](https://github.com/GoogleChrome/modern-web-guidance-src/blob/main/README.md)、[Apache-2.0 程式授權](https://github.com/GoogleChrome/modern-web-guidance-src/blob/main/LICENSE)；指南採 README 所列 CC BY 4.0。[上期的相容性例子](/blog/github-weekly-2026-11-23/#3-googlechromemodern-web-guidance-src)。

## 4. n8n-io/nod

累積 5,253 星，本週新增 2,065 星。

[Nod](https://github.com/n8n-io/nod)是 n8n 的個人桌面代理。它在電腦上執行，可以使用自選模型；文件展示把草稿送交確認後才對外送出的流程。11 月 27 日 [v0.10.3](https://github.com/n8n-io/nod/releases/tag/nod-v0.10.3)修正 Windows 上 0.10.1、0.10.2 的聊天資料庫問題。想評估它的人，可以用測試帳號寫一封草稿，點拒絕後到寄件備份核對沒有送出；同時檢查模型與連接服務會收到哪些資料。桌面程式在自己電腦執行，不等於模型推論一定離線。

來源：[README](https://github.com/n8n-io/nod/blob/main/README.md)、[官方文件](https://nod.n8n.io/docs/)、[Apache-2.0](https://github.com/n8n-io/nod/blob/main/LICENSE)。

## 5. alibaba/open-code-review

累積 57,239 星，本週新增 1,958 星。

[Open Code Review](https://github.com/alibaba/open-code-review)把變更交給模型做行級審查。[上期](/blog/github-weekly-2026-11-23/#4-alibabaopen-code-review)比較原生與委派模式。11 月 26 日 [v1.14.4](https://github.com/alibaba/open-code-review/releases/tag/v1.14.4)加入從固定快照審查 GitHub PR。團隊可以在審查期間更新測試分支，驗證同一份報告的 SHA、行號和 diff 還能對起來。先以已有人工審查的小 PR 評估漏報與誤報，模型建議不直接卡合併。

來源：[README](https://github.com/alibaba/open-code-review/blob/main/README.md)、[Apache-2.0](https://github.com/alibaba/open-code-review/blob/main/LICENSE)。

## 6. mvanhorn/last30days-skill

累積 77,483 星，本週新增 4,898 星。

[Last30Days](https://github.com/mvanhorn/last30days-skill)替研究代理蒐集最近的公開討論並整理來源。11 月 28 日 [v4.8.1](https://github.com/mvanhorn/last30days-skill/releases/tag/v4.8.1)修正掘金來源遇到異常計數和時間戳時的處理，並補齊 README 的掘金及 V2EX 資料來源說明。它適合找起點；試跑時記下實際取到哪些來源、哪些需要憑證，再點進原文核對日期。某平台抓不到時，摘要無法回答該平台有沒有人討論。

來源：[README](https://github.com/mvanhorn/last30days-skill/blob/main/README.md)、[MIT](https://github.com/mvanhorn/last30days-skill/blob/main/LICENSE)、[上期的來源驗證做法](/blog/github-weekly-2026-11-23/#5-mvanhornlast30days-skill)。

## 7. ChromeDevTools/chrome-devtools-mcp

累積 59,830 星，本週新增 1,061 星。

[Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp)供代理讀取瀏覽器請求、畫面和診斷資訊。11 月 24 日 [v1.14.0](https://github.com/ChromeDevTools/chrome-devtools-mcp/releases/tag/chrome-devtools-mcp-v1.14.0)加入 service worker 的網路請求與 console 資訊。前端團隊若遇到新版部署後還看到舊頁面，可在隔離測試站比較第一次載入和重新整理，對照 service worker 與網路面板。測試瀏覽器別共用存有私人登入的設定檔。

來源：[README](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/README.md)、[Apache-2.0](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/LICENSE)、[上期的瀏覽器驗收例子](/blog/github-weekly-2026-11-23/#6-chromedevtoolschrome-devtools-mcp)。

## 8. tradermonty/claude-trading-skills

累積 9,059 星，本週新增 1,220 星。

[Trading Skills](https://github.com/tradermonty/claude-trading-skills)將市場報告、資料收集與交易紀錄拆成可讀取的工作流程。[Releases](https://github.com/tradermonty/claude-trading-skills/releases)沒有可核對的發行版。[CHANGELOG](https://github.com/tradermonty/claude-trading-skills/blob/main/CHANGELOG.md)的未發布項目記錄了提早收盤日的成交量比較修正；這能當作資料品質案例，不能當已發布的更新或投資成效。若想研究流程，可用固定歷史資料重現提早收盤，用假資料測報告是否把缺值標出，不接券商下單。

來源：[README](https://github.com/tradermonty/claude-trading-skills/blob/main/README.md)、[MIT](https://github.com/tradermonty/claude-trading-skills/blob/main/LICENSE)、[上期介紹](/blog/github-weekly-2026-11-23/#7-tradermontyclaude-trading-skills)。

## 9. ag-ui-protocol/ag-ui

累積 22,167 星，本週新增 1,035 星。

[AG-UI](https://github.com/ag-ui-protocol/ag-ui)定義代理給前端的訊息、工具呼叫和狀態事件。11 月 27 日[發行紀錄](https://github.com/ag-ui-protocol/ag-ui/releases/tag/release%2F2026-11-27)新增 Mastra 的 CopilotKit 2.x 接入點，沿用同一份路由實作。適合有多種代理後端、想減少前端接線差異的團隊。可以先用假事件測一次串流中斷，確認畫面不多顯示一筆工具結果；事件格式相容不能替應用程式決定重連後的去重和授權。

來源：[README](https://github.com/ag-ui-protocol/ag-ui/blob/main/README.md)、[協定文件](https://docs.ag-ui.com/)、[MIT](https://github.com/ag-ui-protocol/ag-ui/blob/main/LICENSE)、[上期介紹](/blog/github-weekly-2026-11-23/#8-ag-ui-protocolag-ui)。

## 10. meta/astryx

累積 33,876 星，本週新增 1,803 星。

[Astryx](https://github.com/meta/astryx)是 React 19 以上的元件與樣式系統，目前仍標為 Beta。最新查到的 [v0.7.17](https://github.com/meta/astryx/releases/tag/v0.7.17)仍是 11 月 20 日的版本，沒有把重新上榜算成新發行。[上期](/blog/github-weekly-2026-11-23/#9-metaastryx)已列鍵盤遮擋修正。若要評估引進，拿已有表單在手機測輸入欄位和底部按鈕，在桌機用鍵盤走一次焦點順序。既有 Vue 專案則有框架遷移成本，不必為了評估元件先換框架。

來源：[README](https://github.com/meta/astryx/blob/main/README.md)、[MIT](https://github.com/meta/astryx/blob/main/LICENSE)。

這批工具裡，我會先試 Open Code Review 的固定快照。手邊已有 PR 就能對照輸出，不用遷移現有流程。若眼前卡在瀏覽器的快取或舊版畫面，再安排 Chrome DevTools MCP 的 service worker 驗證。
