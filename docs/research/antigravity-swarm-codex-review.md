# 用 Antigravity Swarm 分工、Codex 複審：來源與驗收

- 2026-12-02 Asia/Taipei 查核。原始貼文 https://x.com/ai_edisonz/status/2127305248041754920 由 X 公開 oEmbed 回傳完整短貼本文及作者、2026-11-30。附文短連結解析到 https://x.com/i/article/2127294941781274624 ，該頁直接存取和雲端瀏覽器均未能取到正文。沒有引用其配置或宣稱已讀全文。
- Google [Models](https://antigravity.google/docs/models#orchestrator)、[Swarm](https://antigravity.google/docs/swarm/)、[Dynamic Workflows](https://antigravity.google/docs/dynamic-workflows) 支持同對話模型交接、具名工作者、共享板、預覽與 quota 說明。不把人工開另一個 Codex 會話當成內建橋接，也不把唯讀提示當成權限邊界。
- [Codex CLI 參考](https://learn.chatgpt.com/docs/developer-commands?surface=cli)及本機 `codex-cli 0.172.0-alpha.2` `codex exec --help` 核對 `--cd`、`--sandbox read-only`、`--ephemeral`、`--output-last-message`。沒有連模型執行，也沒有驗證 Antigravity 對 Codex 的自動交接。
- 依 URL、短連結、貼文及附文穩定 ID、作者與主題查正文、研究及佇列。既有 #116 是 Orchestrator，#121 是自訂代理額度。本篇核心是固定提交與獨立的第二次審查，和兩篇互連，不重寫日期。

- 獨立 Git fixture 從正文抽取指令，在父分支再新增一個 commit 後，分離工作樹仍停留原 Review SHA；Git diff stat 只有 checkout.mjs。以 Node 執行 999、1000、1001 三值，只有 1000 發生假設的 UI 與後端差異。

- 原創木刻風封面 1280 × 720 WebP（236,934 bytes），全幅及 320 × 240 卡片裁切皆目視。
