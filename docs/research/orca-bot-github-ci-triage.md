# Orca Bot 的 CI 排查：來源與驗收

- 官方來源（2026-12 查核）：[Bot 快速入門](https://orca.dev/docs/bots)、[案例](https://orca.dev/docs/bots/use-cases)、[連接器](https://orca.dev/docs/bots/connectors)、[安全模型](https://orca.dev/docs/bots/security)。涵蓋建立、主機、CI failures 範本、Slack 調查、發版摘要及強制限制與模型規則的差異。人工請求斷線暫存的說明不外推到排程補跑。
- [GitHub REST workflow runs](https://docs.github.com/en/rest/actions/workflow-runs#get-a-workflow-run)、[GitHub CLI run view](https://cli.github.com/manual/gh_run_view)。公開正向對照為 [run 46559854410](https://github.com/CarlLee1983/carlstack/actions/runs/46559854410)，main push 成功，head `2287760a47549056926b6608a32a77e6104173d4`。
- 以 Orca、官方 Bot 文件、案例路徑、組織及 repo 在文章、研究與佇列查重。既有 Orca 篇處理 worktree 與 agent 編排；本文是 Bot 接 GitHub 事件的導入與驗收，新增雙向連結。沿用 AI Agent 工程化與工作流實戰，當時最大序號 121，本篇 122；不調整既有順序。
- GitHub 例只核對實際公開 run。任務提示、去重鍵、三筆試點與權限部署為建議，沒有 Orca 帳號實跑、無 Slack/Linear 安裝或 webhook 觸發。沒有把 worktree 或提示詞當成安全沙盒。
- 封面方向：啞面版畫與水粉質感、斜向近景，深青色桌上訊號檢驗器加紙條和審查盤。既有 Orca 篇是黑曜石上並行發光軌道，圖意與構圖不沿用。
- 原創封面 WebP 1280 × 720（90,564 bytes）；全幅與 320 × 240 居中裁切已目視，三色燈、紙條與審查盤可辨。
