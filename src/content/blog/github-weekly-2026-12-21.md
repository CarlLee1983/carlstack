---
title: "GitHub 週榜前十：Codex 外掛、Argus 與 Cinetic"
description: 12 月 21 日 GitHub Trending 全語言週榜，整理前十名的累積星數、本週新增星數，以及值得先試的一件事。
publishDate: 2026-12-21T09:05:48+08:00
draft: false
featured: false
tags: [開源專案, AI Agent Workflow, 技術選型]
series: GitHub 熱門專案週報
seriesOrder: 8
cover: ../../assets/github-weekly-2026-12-21.webp
coverAlt: "GitHub 週榜雙欄封面，左欄列第 1 至 5 名，右欄列第 6 至 10 名，每項附約略累積星數。"
---

如果你已經在用 Codex 或 Claude Code，這週可以先挑一個反覆做的任務，看看它適合包成外掛、寫成操作指引，還是只需要更好地整理測試輸出。三件事看起來相近，解決的問題不同。這份榜單也有不靠 AI 的選項：Argus 是 Windows 工作管理員的替代工具，LibreDesk 則是可以自己維運的客服收件匣。

資料擷取於 **2026 年 12 月 21 日 09:03（台灣時間，UTC+8）**，按 [GitHub Trending 的全語言週榜](https://github.com/trending?since=weekly) 原順序列出，未套用口語篩選。累積星數與本週新增均採同一頁快照；它們不是排名的重排依據。以下為公開資料查核，未安裝或執行專案。

## 1. Decepticon

**累積 21,125 顆星｜本週新增 9,491 顆星**

上週第 6、本週第 1。專案自述定位為自主化紅隊工具。此處保留原排名與星數，不展開安裝或操作。若是防守團隊在評估代理工具，一個可用的驗收點是：用合成事件確認告警能否交代時間、資產、行為與處置結果，而非以星數代替風險評估。

## 2. OpenAI Plugins

**累積 12,441 顆星｜本週新增 3,746 顆星**

[官方儲存庫](https://github.com/openai/plugins)示範如何用 `.codex-plugin/plugin.json` 描述外掛，同時把技能、MCP 或 hooks 等組件收在一個交付單位。也可以對照一般登入與 API Key 登入各自的 marketplace 清單；範例存在不代表每個帳號都可安裝。適合已經有穩定工作流程、想讓團隊共用的人。先用一個不連外的技能驗證安裝和更新，之後再盤點外掛可讀的資料與可執行的動作。未見 [GitHub Release](https://github.com/openai/plugins/releases)，也未見全庫單一授權，重用前需查個別檔案。

## 3. Claude Code Best Practice

**累積 74,445 顆星｜本週新增 4,495 顆星**

這是[社群手冊](https://github.com/shanraisshan/claude-code-best-practice)，不是 Anthropic 官方設定。最值得看的是[編排範例](https://github.com/shanraisshan/claude-code-best-practice/blob/main/orchestration-workflow/orchestration-workflow.md)：技能寫操作步驟，子代理拆分任務，使用者從命令啟動。設計團隊工作流時，可先取一個可覆核的流程，讓產出與驗收各有自己的指令，不必把範例的 hooks、MCP 和權限整套搬進正式專案。[MIT 授權](https://github.com/shanraisshan/claude-code-best-practice/blob/main/LICENSE)，未見 [GitHub Release](https://github.com/shanraisshan/claude-code-best-practice/releases)。

## 4. Hentai-Park

**累積 21,186 顆星｜本週新增 10,070 顆星**

[專案](https://github.com/twobirdsfly/Hentai-Park)是跨平台成人內容聚合用戶端，採 AGPL-3.0。這裡只看跨平台應用的工程問題，不評介內容。[v0.15.6](https://github.com/twobirdsfly/Hentai-Park/releases/tag/v0.15.6) 修正了 Windows 結束時卡住、版本檢查誤報，以及部分請求失敗時原始錯誤被遮蔽。若你正在做多來源用戶端，可用自家假資料參考這三項驗收：來源中斷仍顯示原因、關閉程式能結束背景工作、版本格式不符時能提供可辨識的錯誤。程式授權不代表取得第三方內容的使用權。

## 5. Argus

**累積 29,175 顆星｜本週新增 11,319 顆星**

[Argus 繁中說明](https://github.com/Ray-lea/Argus/blob/main/readme/README.zh-TW.md)介紹以 Rust 和 Windows 原生 API 讀取程序資訊、用 GPUI Kit 畫介面，支援 Windows 10 與 11 的 x64 和 ARM64。適合想排查程序或檔案占用的 Windows 使用者。[v0.9.1](https://github.com/Ray-lea/Argus/releases/tag/v0.9.1) 修正偏好同時儲存時的檔案殘留，也調整特定工作列的顯示位置。這個修改比效能數字更容易在自己的機器檢驗：同時變更兩項偏好，重開後看設定檔是否仍可讀。維護者的[效能比較](https://github.com/Ray-lea/Argus/blob/main/docs/start/comparison.md)不等於你的電腦也會得出相同數字。授權為 AGPL-3.0-or-later。

## 6. Cinetic

**累積 6,889 顆星｜本週新增 4,287 顆星**

[Cinetic](https://github.com/Leonxlnx/cinetic)把影片腳本、分鏡、動畫、音訊和輸出交給程式碼與代理協作。[v3.0.0](https://github.com/Leonxlnx/cinetic/releases/tag/v3.0.0) 新增 Cinetic Studio 技能，可交付影片與可編輯專案；已有 React／Remotion 專案可繼續使用 v2 工具組。適合經常要更新產品短片的人。先做 15 秒範例，改掉其中一段，再檢查重複輸出、字幕尺寸與音量是否一致。程式採 [MIT](https://github.com/Leonxlnx/cinetic/blob/main/LICENSE)，音樂或示範素材要另核對條款。

## 7. Context Mode

**累積 43,237 顆星｜本週新增 4,725 顆星**

[Context Mode](https://github.com/mksglu/context-mode)可讓代理把長篇工具輸出保存在執行環境，再透過 SQLite FTS5 查回相關段落。[上週第 4](/blog/github-weekly-2026-12-14/)、本週第 7。[v2.2.22](https://github.com/mksglu/context-mode/releases/tag/v2.2.22) 調整保留資料的清理與宿主回退。README 宣稱的 99.4% 是特定測試中工具輸出位元組縮減的中位數，不是 token、花費或時間省下 99.4%。本機版也不要與走伺服器的 Gateway 混為一談。適合 agent 經常要讀長測試紀錄的團隊：挑一份已知有錯的報告，確認縮短後還能找回第一個失敗案例。採 [Elastic License 2.0](https://github.com/mksglu/context-mode/blob/main/LICENSE)，不是 MIT。

## 8. LibreDesk

**累積 5,601 顆星｜本週新增 1,662 顆星**

[LibreDesk](https://github.com/abhinavxd/libredesk)把客服信件、網站聊天與 WhatsApp 集中在同一介面，可自行託管，採 AGPL-3.0。Go 交付單一執行檔，但[官方 Compose](https://github.com/abhinavxd/libredesk/blob/main/docker-compose.yml)仍有 PostgreSQL 和 Redis，備份與恢復也要一起算進維護成本。[2.11.0-rc.2](https://github.com/abhinavxd/libredesk/releases/tag/v2.11.0-rc.2) 含雙因素驗證，但仍是預發布版。小團隊可以用測試信箱走一次進件、分派、回信和資料還原，再決定是否搬正式客服資料。

## 9. Gemini Skills

**累積 7,442 顆星｜本週新增 2,090 顆星**

[Gemini Skills](https://github.com/google-gemini/gemini-skills)是 Apache-2.0 的代理工作指引，適合要串 Gemini SDK、Live API 或相關工具的團隊。[Google 的代理開發文件](https://aistudio.google.com/docs/coding-agents.md)把技能和 Docs MCP 分開：技能提供流程，模型名稱、參數與限制仍須查最新文件。未見 [GitHub Release](https://github.com/google-gemini/gemini-skills/releases)。先挑一個 SDK 任務，驗證輸出使用現行模型名稱、正確處理錯誤，以及憑證沒有進入 Git。

## 10. Magnitude

**累積 23,400 顆星｜本週新增 4,510 顆星**

[Magnitude](https://github.com/magnitudedev/magnitude)是可使用 GPU、RAM 和 SSD 的本機推論引擎，採 Apache-2.0。上週第 1、本週第 10；基本架構見 [Magnitude 本機推論分析](/blog/magnitude-local-agent-inference-engine/)。12 月 20 日 [CLI 0.3.44](https://github.com/magnitudedev/magnitude/releases/tag/%40magnitudedev%2Fcli%400.3.44) 修正部分 macOS 16 GB 記憶體壓力下的誤拒絕，持續不足仍可能在等待後回傳可重試的 503。適合想用現有 Mac 或 PC 做本機推論的人。比較前後版本時，用同一模型及提示測首字延遲、記憶體壓力和兩個並行請求；這次修的是判斷條件，不能當作所有模型都跑得更快。

## 這週先試什麼？

已經在做 Codex 工作流，可以先從 **OpenAI Plugins** 包裝一個小技能，例如把測試失敗整理成「失敗名稱、原始路徑、下一步重現方式」。把同一份測試報告交給 **Context Mode**，再檢查失敗證據能否找回。前者驗證流程能不能交給同事，後者驗證長輸出能否讀得更省；兩者都不用先把整個專案換掉。

上期：[GitHub 週榜前十：Magnitude、LangBot 與 OpenUI](/blog/github-weekly-2026-12-14/)。
