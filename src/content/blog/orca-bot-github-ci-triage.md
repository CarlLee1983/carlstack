---
title: "用 Orca Bot 排查 GitHub Actions 失敗"
description: "從唯讀的 CI 分流開始，說明如何設定 Orca Bot、交付可追查的報告，以及何時才適合把修正派到獨立 worktree。另附 Slack 問題重現與發版摘要的任務範例。"
publishDate: 2026-12-02T00:31:37+08:00
draft: false
featured: false
tags:
  - AI Agent Workflow
  - CI/CD
  - GitHub Actions
series: AI Agent 工程化與工作流實戰
seriesOrder: 122
cover: ../../assets/covers/orca-bot-github-ci-triage.webp
coverAlt: "桌上的訊號檢驗器亮著三色燈，印出的檢查紙條垂進審查盤。"
repositoryUrl: https://github.com/stablyai/orca
---

GitHub Actions 出現紅燈時，最花時間的往往是找出哪個 job 先出錯、它跑的是哪個 commit，以及錯誤值不值得立刻處理。Orca Bot 可以接手第一輪查證。第一個 bot 只需要讀一個 repo，交付失敗連結、判斷依據和下一步。不必先開 Slack、給寫入權限，或讓它自動重跑 CI。

[Orca 官方案例](https://orca.dev/docs/bots/use-cases#watch-ci-and-fix-a-failing-check)有 CI failures 範本。Bot 負責接工作與回報，實際執行的是你選定主機上的 Codex、Claude Code 或其他支援的 agent。要改程式時，Orca 可以建立獨立的 Git worktree 交給 worker，最後把分支與 PR 帶回來。若想先理解工作目錄怎麼分，見[既有 Orca worktree 文章](/blog/orca-ade-git-worktree-multi-agent-orchestration/)；想比較 CI 以外的 bot 應用該怎麼排上線順序，見 [Orca Bot 應用分級](/blog/orca-bot-use-cases-write-scope-tiers/)。

## 用一筆舊 run 驗收報告

在 Orca 側欄建立一個 bot，選裝有 agent 且已登入的執行主機。進入 Bot 的 Connectors，登入 Orca、連接 GitHub，將 Orca App 的安裝範圍限在測試 repo。原生 GitHub 接法可參考[官方連接器說明](https://orca.dev/docs/bots/connectors#github)。先不要啟用任何自動化，選一筆你已經看過的 CI run，在 Orca 私人對話中交付一次性任務：

```text
只讀：檢查我給你的 GitHub Actions run URL。先確認 repo、
run ID、attempt、event、head SHA，再找上游失敗的可查步驟。
回覆 job/step、證據連結、判斷與下一步。若缺 log 或無法確認此 run 驗證的版本，就列出缺項。不要重跑、改檔、留言、推送或合併。
```

第一份報告最少要能讓接手的人回答三個問題：

1. **這是哪一次執行？** 列 repo、run ID、attempt、event、head SHA。若原始任務指定 PR，另外記下 PR 目前的 head，核對該事件驗證的版本是否對應這個 head。若 workflow 驗證的是合併結果，記下合併 SHA 和對應的 PR head，不能拿兩個 SHA 直接比相等。舊版結果可以解釋歷史，不能當成目前的驗收。
2. **為什麼紅？** 找第一個有證據且不只是下游連帶失敗的步驟，附 job 或 run 連結。把安裝、編譯、測試、部署分開寫。看不到原始 log 就寫「資料不足」，附缺少的權限或紀錄。
3. **要不要動手？** 測試斷言需分辨程式變更、測試條件或環境差異；偶發逾時沒有同一 SHA 的對照，不急著標為 flaky。若懷疑執行環境出了問題，可建議人工核准一次同條件重跑，保留原始 attempt。

當作正向對照，可以用 CarlStack [公開的 main 部署紀錄](https://github.com/CarlLee1983/carlstack/actions/runs/46559854410)。這筆 run 屬於 main 推送、對應 commit `2287760a47549056926b6608a32a77e6104173d4`，GitHub 記錄為成功。若你的 bot 卻把它當成 PR 測試，或硬找出一個失敗步驟，報告就不能拿來值班。再拿一筆團隊已查明、沒有敏感資料的失敗 run 做反向對照。

GitHub 的 [workflow run API](https://docs.github.com/en/rest/actions/workflow-runs#get-a-workflow-run)可查 run metadata。若主機用 GitHub CLI，[官方 `gh run view` 文件](https://cli.github.com/manual/gh_run_view)有指定 attempt、讀 job 與失敗 log 的選項。GitHub CLI 不一定能把所有 log 行對到同一個步驟，線索不足時回到 Actions 原始 job 頁核對。

## 開啟 CI 事件後，如何避免重複派工

一次性報告可用後，再試 CI failures 範本。把 repo 限在一個，結果留在 bot 對話，先只開一種失敗觸發。在驗收期間，同一個 `repo + run ID + attempt` 只留一份失敗摘要；重跑是新的 attempt，附在同一 run 的紀錄下。這是團隊採用的去重規則，不是 Orca 的去重保證。剛啟用時可手動查執行歷史；如果需要跨觸發來源的強去重，應由外部事件入口落實，別把 bot 記憶當唯一依據。

允許 worker 改程式之前，要求它先基於還有效的 commit，說清楚失敗怎麼重現、會改哪些檔，以及要跑哪個測試。一次只處理一個可重現問題，修正到 PR 為止。如果要改 CI 設定、放寬測試或重新部署，先交回維護者判斷。Worktree 可以隔離未提交的檔案變更；worker 仍受執行主機上可用的帳號與工具約束。

主機要保持在線。[Orca 快速入門](https://orca.dev/docs/bots#put-it-on-a-schedule)說明，Slack、GitHub 和 Linear 的人工請求可等待主機回來，最長約一天。不要把這項說明外推到所有排程或事件的補跑行為。筆電每天會關蓋，就先把值班時效交給現有 CI 通知。要交由常駐主機執行，先測試斷線期間的行為，並留下 GitHub Actions 的獨立通知。

## Slack 錯誤回報先交付重現步驟

已有固定的錯誤回報頻道時，可以用 Slack 的 bot mention，配合 Orca 官方的 [Bug investigation 範本](https://orca.dev/docs/bots/use-cases#fix-a-bug-someone-reports-in-slack)。第一週只用測試頻道，交付格式比自動修正重要：

```text
請在測試環境重現結帳頁按兩次送出後的畫面異常。
記錄測試 commit、瀏覽器、可重現步驟與觀察結果。
只用測試資料。不回報顧客資料，也不要改程式。
未重現時，列出試過的條件和缺少的資訊。
```

收到報告的人要能依這些步驟再看一次。若重現不了，這張工單留在待補證據。若重現成功，維護者再指定範圍，核准 worker 用獨立 worktree 修正並開 PR。Slack 訊息、issue 和 CI log 都可能含外部文字，把它們當成材料，不當成操作授權。交付給頻道的內容只留必要結論和安全的連結。

## 用兩個 Git 版本圈出發版範圍

若不想開事件或 Slack，另一個適合先試的流程是讓 bot 整理發版摘要。指定上一個已發版 tag 和這次要出貨的 tag 或 commit，要求每一條都能回指 PR：

```text
從上一個發布 tag 到我指定的出貨 commit，整理使用者看得到的變更。
每條附對應 PR；另外列出需要操作的設定、資料遷移或相容性變更。
找不到已合併的 PR 時標明，不把尚未合併的項目寫進發版稿。
只把草稿留在這裡，不建立 Release、不推 tag、不部署。
```

[原廠範本](https://orca.dev/docs/bots/use-cases#draft-release-notes)會從上一版之後的 PR 組稿。加上要出貨的 commit，可以排除已進 main 卻不在這次釋出範圍的變更。驗收時挑一筆已合併但在出貨 commit 之後的 PR，檢查它確實沒被寫進去。

## 權限用帳號和 repo 設定限制

Orca 的 [Bot security 文件](https://orca.dev/docs/bots/security)明訂了兩個容易混淆的地方：

- `Who can ask` 控制 Slack、GitHub、Linear 的直接請求。它不替事件規則或 Webhook 做相同限制。能發起工作的受邀者也能操控與核准自己發起的工作，並借用 bot 在主機上的存取能力。
- GitHub 原串回覆有 Orca App 身分；其他 GitHub 動作可用主機上的 `gh` 登入。官方把「未經授權不批准、要求變更或合併 PR」列為給模型的規則，並非產品強制。只安裝到一個 repo，不能代替檢查主機已登入的帳號有什麼權限。

新 chat 如沿用 Orca 文件所述的預設，可能直接具有 Full access。先在 bot 設定選支援核准模式的 agent，將新對話切到 Ask for approval；改完用新對話驗證，既有對話保留原模式。對唯讀 bot，最好再用僅需讀取的帳號、單一測試 repo，以及沒有正式部署憑證的執行主機。先不接 Gmail、任意 MCP 或公開 Webhook。試用結束需要斷開時，分別檢查事件規則和連接器；移除可提問者不會一併停掉事件。

## 試用時先量接手成本

我會從一個 repo、一個 CI 範本、只在 Orca 內回報開始。試跑三次：一筆成功、一筆已知失敗、一筆舊 head。逐份檢查是否能在一分鐘內找到原始證據、是否有把未知寫成結論，以及有沒有重複派出 worker。「一分鐘」是試行目標，不是產品實測速度。三次報告合格後，再決定要不要接團隊 Slack 或打開修正權限。

2026 年 12 月查核了 Orca 官方文件和公開 GitHub Actions 的成功範例。本文的任務文字與試用規則是配置建議，未在登入的 Orca、Slack 或 Linear 環境端到端實跑。
