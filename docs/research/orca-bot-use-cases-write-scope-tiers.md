# Orca Bot 應用分級：來源與驗收

- 官方來源（2026-12-02 查核）：[Bot 快速入門](https://orca.dev/docs/bots)、[用例與 24 個範本](https://orca.dev/docs/bots/use-cases)、[連接器](https://orca.dev/docs/bots/connectors)、[安全模型](https://orca.dev/docs/bots/security)、[匯入](https://orca.dev/docs/bots/import)、[changelog](https://orca.dev/changelog)（v1.4.265 於 2026-11-19 推出 Bots Beta；v1.4.268／269 擴充 agent；v1.4.274／280 用量上限與接續）。
- 社群來源：[ZenoLab Orca Bots](https://zenolab.app/orca-bots/)，自述 90 個範本、改寫自 Grok Bot Marketplace、與 xAI 及 Orca 無關；頁面分類數相加為 91，文中只寫自述數字並註明非官方。
- 查重：以 Orca、Orca Bot、官方 docs 路徑查 `src/content/blog`、`docs/research`、`docs/article-queue.md`。既有兩篇為 worktree 編排（seriesOrder 20）與 CI 分流（122）；本文主張為「依寫入範圍與觸發來源分級挑選應用」，論點與讀者收穫不同，另開新篇並三篇互連。
- 系列：AI Agent 工程化與工作流實戰，當時最大序號 124，本篇 125。
- 分級（L0–L3）、觸發來源四分類、`bot-adoption.yaml` 與上線順序是作者配置建議，不是 Orca 產品分類；未在登入的 Orca、Slack、Linear 環境端到端實跑。
- 封面方向：水彩加細墨線、正面對稱構圖、磚紅牆與黃銅鑰匙櫃、晨間側光。鄰近封面為 CI 篇（啞面版畫、斜向近景、深青桌面）與 worktree 篇（黑曜石與發光軌道），隱喻、媒材、構圖、主色、光線皆不同。
- 封面以內建生圖工具原創，轉為 1600 × 900 WebP；全幅與 320 × 180 縮圖已目視，無可讀文字或 logo，四排掛鉤僅最下排有鑰匙可辨。

- 2026-12-03 勘誤：依 [Permissions](https://orca.dev/docs/bots/security#permissions) 與 [What Orca enforces, and what the bot is told](https://orca.dev/docs/bots/security#what-orca-enforces-and-what-the-bot-is-told)，代理決定何時詢問，發起請求的人可核准，模式不保證逐次核准。維護者手動送出與移除寫入能力是本文的導入建議，未實測 Orca 整合。
