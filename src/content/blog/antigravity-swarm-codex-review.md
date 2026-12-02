---
title: "用 Antigravity Swarm 分工、Codex 複審"
description: "分開 Antigravity 的模型交接、Swarm 分工與本機 Codex 複審。用固定的 Git 提交和驗收條件，讓第二位審查者交得出可核對的結果。"
publishDate: 2026-12-02T10:35:17+08:00
draft: false
featured: false
tags: [AI 工程化, AI Agent Workflow, 程式碼審查]
series: AI Agent 工程化與工作流實戰
seriesOrder: 123
repositoryUrl: https://github.com/google-antigravity/antigravity-cli
cover: ../../assets/covers/antigravity-swarm-codex-review.webp
coverAlt: "木框夾著一張紙，藍色放大鏡與紅筆從兩側指向同一頁。"
---

[edisonZ 在 11 月 30 日的貼文](https://x.com/ai_edisonz/status/2127305248041754920)分享了三個用法：日常任務交給 Orchestrator 分配模型，可拆開的大任務用 Swarm 並行，再把檢查交給另一個工具。貼文可從 X 的公開嵌入讀到，另附的[長文](https://x.com/i/article/2127294941781274624)未能開啟。下面的任務、提示與命令是依官方文件整理的做法，不是原作者的設定檔。

## 哪些工作適合拆給 Swarm

[Google 的模型文件](https://antigravity.google/docs/models#orchestrator)描述的 Orchestrator，是同一段對話裡的規劃與實作交接。規劃模型可以選 Gemini 4 Neon，執行端可用 Hydrogen 等支援選項。既有的[模型分工文章](/blog/gemini-hydrogen-orchestrator/)整理了怎麼設計交接，以及怎麼量額度。貼文說這樣省額度，但單次結果不能推成每個帳號都適用的比例。

[Swarm](https://antigravity.google/docs/swarm/)則會開出具名的工作者，透過同一塊留言板協調。Google 目前將它列為預覽，並提醒每位工作者都會消耗額度。它適合各自有清楚輸出的工作；只改一個函式，不必先開一隊代理。

例如要修改訂單的運費門檻，需求已明定「在折扣後、運費前，以整數小計判斷滿額」。可以讓一個工作者改後端計算與單元測試，另一個只查結帳畫面是否使用相同欄位。如果畫面也要寫，先分好可寫路徑與測試檔；需要同步修改 API 契約，就把契約交回同一人決定，再分頭做。想估並行成本時，可先用兩個工作者跑一輪，對照[自訂代理額度的測法](/blog/antigravity-custom-agent-quota/)記錄額度與人工重做時間。

## 複審只交付需求與固定提交

Swarm 工作完成後，先把要審的變更提交到試作分支。第二位審查者只拿需求、基準提交與待審提交，不拿第一輪的通過結論。這樣可以避免新對話一開始就沿用上一輪的判斷。若要用另一套工具複審，可先從自己的終端機啟動本機 Codex；官方 Swarm 文件描述的是 Antigravity 內部協作，未把下列命令列為內建的 Codex 接手功能。

從願意交給審查服務處理的測試 repo 開始。以下命令假設基準和待審提交都已存在於本機，並且從該 Git repo 執行。先建立一份分離的工作樹，確保審查的檔案不會隨原分支更新：

```bash
BASE=$(git rev-parse --verify 'HEAD^1^{commit}')
REVIEW=$(git rev-parse --verify 'HEAD^{commit}')
REVIEW_DIR=$(mktemp -d)
git worktree add --detach "$REVIEW_DIR/checkout" "$REVIEW"
git -C "$REVIEW_DIR/checkout" rev-parse HEAD
git -C "$REVIEW_DIR/checkout" diff --stat "$BASE" "$REVIEW"
```

這裡的 `HEAD^1` 只適用「本次修改正好是一個新提交」的試作。若要審整個 PR，應改成維護者確認的基準 SHA，先確認待審 diff 符合範圍。最後兩行分別印出實際 checkout 的版本和變更檔案，審查開始前就能發現版本拿錯。

開新會話呼叫本機 Codex CLI：

```bash
codex exec --cd "$REVIEW_DIR/checkout" \
  --sandbox read-only --ephemeral \
  --output-last-message "$REVIEW_DIR/review.md" \
  "只審查 $BASE 到 $REVIEW 的差異，不修改檔案。需求：\
折扣後、運費前的小計達 1000 元免運；999 不免、1000 與 1001 免運。\
每項發現列檔案、行號、預期和實際結果、建議的回歸測試。\
先回報你看到的 HEAD；若缺依賴或沒跑到測試，直接列未驗證。"
```

[Codex CLI 參考](https://learn.chatgpt.com/docs/developer-commands?surface=cli)可核對命令和旗標。`--sandbox read-only` 限制模型產生的 shell 命令；輸出檔是 CLI 本身寫到工作樹外。`--ephemeral` 不保留本機會話檔案，不代表模型服務不會收到工作內容。報告另存後，可從原 repo 執行 `git worktree remove "$REVIEW_DIR/checkout"` 清理工作樹，報告檔仍留在外層。審查裡如果需要跑會寫快取的測試，由維護者在允許寫入的隔離環境另跑。範例的 Git 工作樹與版本核對已實跑；Codex 旗標用本機說明核對，沒有實跑 Antigravity 呼叫 Codex 或測量額度。

## 用測試決定複審是否有用

測試時可以故意讓規則寫得不一致。後端用 `>= 1000`，畫面卻用 `> 1000`。先寫好小計 999、1000、1001 的驗收例，不把答案和第一位審查者的結論放進複審提示。若複審指出 1000 元時畫面和後端不一致，報告應能指到變更位置，維護者也能重跑案例。只寫「沒有問題」或聲稱測試通過但沒有輸出，都不算通過驗收。

**待審提交若已變更，就重跑審查。** 先挑一個具備邊界案例的小 PR 試做，記下複審補抓的問題和人工確認時間。結果能穩定重現，再考慮把這一步接回 Antigravity、由子代理在適當權限下發起。

要比較多代理配置是否真的改善結果，可用[多代理系統怎麼評測](/blog/multi-agent-evaluation/)的同題比較方式。
