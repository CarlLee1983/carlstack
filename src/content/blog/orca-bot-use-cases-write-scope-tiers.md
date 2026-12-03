---
title: "挑 Orca Bot 應用要看它會寫到哪裡，而不是它會做什麼"
description: "盤點 Orca Bots 官方 8 個用例、24 個範本與社群範本，依寫入範圍分成四級、依觸發來源再分四類，附可直接填寫的 bot-adoption.yaml、四要素任務寫法與退級停止規則。"
publishDate: 2026-12-02T14:20:00+08:00
updatedDate: 2026-12-03T08:10:58+08:00
draft: false
featured: false
tags:
  - AI Agent Workflow
  - 開源專案
  - 技術選型
series: AI Agent 工程化與工作流實戰
seriesOrder: 125
cover: ../../assets/covers/orca-bot-use-cases-write-scope-tiers.webp
coverAlt: "牆上的黃銅鑰匙櫃分成四排掛鉤，只有最下排掛著鑰匙，上面三排空著，暗示權限由低往高逐級開放。"
repositoryUrl: https://github.com/stablyai/orca
---

Stably AI 在 2026 年 11 月 19 日的 [Orca v1.4.265](https://orca.dev/changelog/1-4-265) 推出 Orca Bots（Beta）。到 12 月 2 日為止，[官方用例文件](https://orca.dev/docs/bots/use-cases)走查了 8 種工作，產品內附 24 個範本；社群站 [ZenoLab](https://zenolab.app/orca-bots/) 另整理了 90 個範本，涵蓋業務、行銷到個人生活。清單一長，挑選時很容易從「它會做什麼」下手：站會摘要聽起來無害，修 bug 聽起來很有用。

我的判斷是，挑應用時要先問兩件事：這個應用會用誰的身分、寫到哪裡？誰能讓它開始跑？功能只是第三個問題。本文把官方與社群應用按這兩條軸重新排過，最後給一份上線順序與退級規則。想深入 CI 分流，見[用 Orca Bot 排查 GitHub Actions 失敗](/blog/orca-bot-github-ci-triage/)；想了解 worker 的隔離方式，見 [Orca 如何用 Git Worktree 隔離多個 Coding Agent](/blog/orca-ade-git-worktree-multi-agent-orchestration/)。

## Bot 不是新帳號，是你在那台電腦上的分身

[Orca Bots 快速入門](https://orca.dev/docs/bots)把一個 bot 定義成名字、用途、記憶與 automations 的組合，存放在一台電腦的資料夾裡。它用那台電腦上已登入的 Claude Code、Codex 或其他支援的 agent 執行，用量算在那個方案上。要改程式時，bot 會把工作交給 worker：worker 是在新 git worktree 裡跑的 agent session，成果以分支與 PR 回到 bot。可選的 agent 在兩天內擴充過兩次：[changelog](https://orca.dev/changelog) 記錄 11 月 21 日的 v1.4.268 加入 Cursor、GitHub Copilot 與 Hermes，同日的 v1.4.269 再加入 Kiro、Kimi Code、Gemini CLI、Goose 等。

身分才是分級的依據。依 [Bot security 文件](https://orca.dev/docs/bots/security)，bot 在 Slack 以自己的 app 發言；在 GitHub 與 Linear 回覆原串時用 Orca app，其他留言、審查、推送與開單都以你的身分進行；Google 開啟後可以讀寄你的信、改你的行事曆與文件。所以同一個「整理 issue」的應用，只回報到 bot 對話和以你的身分關掉重複 issue，風險差了好幾級。

## 依寫入範圍把應用分成四級

以下分級是我依官方用例與範本說明歸納的，不是 Orca 的產品分類。每個應用列在它預設行為的那一級；你在對話中放寬權限，它就往上一級移。

### L0：只讀，回報到 bot 對話

- 代表應用：Daily standup notes、Project briefing、Release readiness、Unreviewed agent work、On-call handoff、Meeting prep（會前 15 分鐘彙整相關 issue、PR 與文件）、Backlog cleanup、Security check、Feedback digest、Support triage、Replies you owe、Email digest（官方註明不會寄信）。
- 觸發：多數是排程，例如 Security check 在週一 9 點與 PR merge 時跑，Support triage 平日 9 點到 17 點每兩小時跑一次，來源見[官方範本清單](https://orca.dev/docs/bots/use-cases#more-templates)。
- 驗收重點：結論能不能回指原始 issue、PR 或訊息。只有當執行環境確實限制寫入時，才能把風險限在錯誤回報，而不是誤改外部系統。

### L1：寫回原串或只產出草稿

- 代表應用：Pull request review（列出風險變更與缺少的測試，[在你說可以之前不在 GitHub 留言](https://orca.dev/docs/bots/use-cases#review-a-pull-request-when-youre-asked)）、Release notes（草稿留在對話，要求後才開 PR 寫入 changelog）、Spec drafting、Incident notes、Bug report intake（你核准後才建 Linear issue）、GitHub issue triage（只提議 label 與重複項）。
- 身分：原串回覆用 Orca app；你核准後的留言用你的身分。
- 驗收重點：代理能產生草稿，但不能自行送出正式留言。若要求維護者核准，就由維護者或其控制的流程送出。

### L2：以你的身分改外部系統狀態

- 代表應用：Linear 新 issue 分流（官方沒有範本，要在對話中描述，bot 會[以你的身分做你允許的變更](https://orca.dev/docs/bots/use-cases#triage-new-linear-issues)）、Workspace cleanup（只刪你挑的 workspace）、寄出 Gmail、建立行事曆事件。
- 身分：全部是你。Orca 在能判斷請求者不是你時，會在 Linear 留言、Gmail 草稿等處加上 `asked by <name> via <bot>`，但這是事後追溯，不是阻擋。
- 驗收重點：每一筆變更能不能在 bot 對話中找到一行對應紀錄，而且要能撤回。

### L3：改程式碼，worker 在 worktree 交 PR

- 代表應用：Bug investigation（先重現並寫下步驟，問過你才寫修正）、CI failures 的修正、Docs upkeep（每週三 10 點列出與程式不符的文件頁，你挑頁後由 worker 改）、Dependency updates（週一 9 點列出過期與有漏洞的套件，同意後每組開一張 PR）。
- 身分：worker 用執行電腦上的 git 登入推送，PR 由你審。
- 驗收重點：worktree 只隔離未提交的檔案，不隔離主機上的帳號。主機的 `gh` 能寫哪些 repo，worker 就能碰到哪些 repo。

## 觸發來源是第二條軸

同一個 L0 應用，由你手動觸發和由外部 webhook 觸發，風險並不一樣。依[連接器文件](https://orca.dev/docs/bots/connectors)與安全文件，觸發來源可以分成四類，信任度由高到低：

1. 你自己：bot 對話與排程。排程支援 hourly、daily、weekdays、weekly、cron 與 RRULE，範本自帶的排程預設關閉，而且只在 bot 的電腦醒著時跑。
2. Who can ask 名單內的人：在 Slack、GitHub、Linear 點名 bot。Orca Cloud 會在請求送到你電腦前先比對名單，但名單內的人用的是你的權限，也能核准自己發起的工作。
3. 事件規則：GitHub 可在新 issue 與 PR、推送、留言與審查、review request、label、CI 成敗、merge conflict、merge、部署、安全警示與 workflow run 完成時觸發；Linear 可在指派、提及、新 issue 與移動 issue 時觸發。事件規則不受 Who can ask 限制，你和 bot 都在的地方，任何人的動作都可能啟動它。
4. 外部內容：Webhook、Gmail 新信與行事曆事件。官方原話是把 webhook URL 當成密碼，持有者都能啟動 automation，要更嚴格就加 signing secret。Gmail 與行事曆規則在你的電腦上約每分鐘檢查一次。

兩條軸交叉後，我會守一條規則：外部內容觸發的 automation 只配 L0 或 L1，第 3、4 類觸發要接 L2 以上，要由維護者控制的流程確認後才寫入，不能只靠 bot 的核准模式。理由是 [security 文件](https://orca.dev/docs/bots/security#content-from-other-people)也承認，信件、issue、訊息與 webhook 內文都可能試圖操縱 bot，「當成資訊而非指令」只是給模型的規則。

## 用一份 YAML 先替每個 bot 定級

Orca 沒有這個檔案格式，以下是我建議放在團隊 repo 的盤點清單，讓定級在開 automation 之前就寫下來，也方便審查：

```yaml
# docs/bots/bot-adoption.yaml（團隊自訂格式，Orca 不會讀取）
bots:
  - name: standup
    template: Daily standup notes
    tier: L0 # 只讀，回報到 bot 對話
    triggers: [schedule] # 你自己
    report_to: bot-chat
    permission_mode: Ask for approval
    connectors: [github, linear]
    stop_rule: 連續兩天把未合併的 PR 寫成已完成就暫停

  - name: review-buddy
    template: Pull request review
    tier: L1 # 草稿在對話，核准後才留言
    triggers: [github:review_requested]
    repos: [acme/web] # bot 只能讀取；維護者手動送出
    needs_you: [任何 GitHub 留言, approve, request changes, merge]
    permission_mode: Ask for approval
    stop_rule: 未經核准出現在 GitHub 的留言一律視為事故

  - name: scout
    template: Bug investigation
    tier: L3 # worker 在 worktree 開 PR
    triggers: [slack:mention] # Who can ask 只留自己
    needs_you: [開始修正前, 開 PR 前]
    permission_mode: Ask for approval
    host_accounts: gh 只登入對 acme/web 有寫入權的帳號
    stop_rule: 修正碰到 CI 設定或測試門檻時交回維護者
```

填寫時有三個欄位最容易被跳過。`permission_mode` 必須明寫，因為官方文件說新 bot 對話沿用你的聊天權限設定，而 Orca 預設是 Full access。`triggers` 要分清楚 mention 與事件規則，後者不受 Who can ask 約束。`host_accounts` 寫的是主機上真正登入的帳號，不是 Orca app 安裝範圍。

## 第一個任務照官方四要素寫

官方建議第一個請求寫清楚四件事：什麼時候跑、做哪一件事、回報到哪裡、哪些事要先問你。官方範例是「acme/web 有新 PR 時，檢查每個修正是否有測試，在 #eng 告訴我哪些沒有，不要在 GitHub 留言」。把它套到 Laravel 後端專案的相依套件巡檢，可以這樣寫：

```text
每週一早上 9 點（When），檢查 acme/api 的 composer.lock 與 package-lock.json，
列出有已知漏洞或落後一個主版本以上的套件，最急的排前面（What）。
結果只留在這個 bot 對話（Where）。
不要開分支、不要開 PR；要升級哪一組由我指定後才派 worker（Needs you）。
```

這段任務刻意停在 L0。等連續幾週的清單都能對上 `composer audit` 或 `npm audit` 的結果，再評估升到 L3。先確認執行帳號只對指定 repo 有寫入權，再把最後一句改成「我同意後每組開一張 PR」。單改任務文字不會變更帳號權限。

## 沒叫它時也在消耗額度

快速入門文件列出兩件 bot 會自己做的事，都算在你的 agent 方案：

- Look around：預設平日 8 點到 20 點每 4 小時一次，讀 Slack、Linear、GitHub 與專案中等你處理的事，在 Suggestions 列出下一步。這次執行由 Orca 強制唯讀。
- Memory upkeep：有新對話的那天，凌晨 3 點後整理記憶，可以檢視變更並用 Undo 還原 `MEMORY.md`。這次執行沒有工具可用。

額度緊時，先在 bot 設定把 Look around 調低頻率，或把 Memory upkeep 改成每週一次。可靠度方面，bot 只在主機醒著時工作；來自 Slack、GitHub、Linear 的請求最多在 Orca Cloud 等一天，Mac 闔上蓋子仍會睡眠。Orca Cloud 也會保留 webhook 內文最多 7 天供查看。v1.4.274 讓對話能在用量上限、帳號切換或重啟後接續，v1.4.280 在 bot 因用量上限暫停時顯示固定提示，兩者都記在 [changelog](https://orca.dev/changelog)。這些改進讓中斷後能接續工作，但主機斷線時 bot 一樣停擺。

## 分清 Orca 強制的與只告訴模型的

[Security 文件](https://orca.dev/docs/bots/security#what-orca-enforces-and-what-the-bot-is-told)把限制分成兩組，定級時只能把第一組當成保證：

- Orca 強制：Who can ask 名單比對、Look around 唯讀、記憶整理沒有工具、匯入時略過金鑰與登入檔（官方說是盡力而為）、建立新 bot 要你按下按鈕、記錄非本人請求的 `asked by` 行。
- 只告訴模型：只在你要求時 approve、request changes 或 merge PR；寄信改成草稿；把外部內容當資訊；不索取 token；匯入的 automation 保持暫停。

Orca 會把 **Ask for approval** 模式交給代理，由代理決定哪些動作要詢問；如果它詢問，發出請求的人也能核准。官方不保證每則 GitHub 留言都會先經過核准，更不保證只有儲存庫維護者能核准。若團隊要求維護者審過才留言，讓 bot 只在對話產生草稿，移除可送出留言的 GitHub 工具與憑證，再由維護者送出。公開 repo 還要留意：沒有維護權限的帳號，也可能照樣留言。設定後要用測試 repo 驗證寫入確實被拒絕，不能只看 bot 的回覆。

## 社群範本與匯入一律當外部內容審

ZenoLab 的 90 個範本分成 Engineering、Sales、Marketing、Design、Product、Operations、Recruiting & People 與 Personal 八類，頁面註明範本改寫自公開的 Grok Bot Marketplace，與 xAI 或 Orca 皆無關係。用法是把設定訊息貼進新 bot 的第一個對話，bot 提出計畫、你核准後，它會自己寫入 soul、abilities 與 automations，automations 預設暫停。

官方的[匯入功能](https://orca.dev/docs/bots/import)則能把其他 bot app 的人設轉成 soul、使用者資訊轉成 memory、排程轉成 automations，同樣以暫停狀態進來，並略過金鑰、登入與 session 檔。舊 bot 的原話會存成記憶中的筆記，而不是指令。不論來源是範本還是匯入，第一次開 automation 之前，我都會做三件事：

1. 讀一次 bot 資料夾裡的 soul 與 `MEMORY.md`，刪掉任何看起來像指令或帳號資訊的段落。
2. 依上一節的 YAML 定級；範本自帶的排程不因為是範本就預設可信。
3. 確認舊 bot 已停用，避免同一份工作被兩個 bot 各跑一次，官方文件也提醒這一點。

## 上線順序與退級規則

我會照這個順序開：第一週只開一個 L0 排程 bot，觸發來源只有自己；第二週在一個測試 repo 加一個 L1 的 PR review，先由維護者手動送出留言；第三週才讓 L3 的 Bug investigation 在 Ask for approval 下接自己的 Slack mention。事件規則與 webhook 放最後，並且只接 L0 或 L1。

**退級規則：任何一份報告把未知寫成結論，或 bot 在沒有你核准的情況下寫入外部系統，就把該 bot 降一級，並暫停引發問題的 automation。** 降級不用刪 bot。先暫停 automation；涉及未核准的寫入時，同時收回對應的寫入權限，確認 bot 已無法再寫入。保留記憶與對話紀錄供查核。

本文於 2026 年 12 月 2 日查核 Orca 官方文件、changelog 與 ZenoLab 範本頁。分級、YAML 格式與上線順序是我的配置建議，沒有在登入的 Orca、Slack 或 Linear 環境中端到端實跑。12 月 3 日補查官方安全文件，修正核准模式的說明。下一步：打開 Orca 側欄的 Bots，替每個現有 bot 填上 `tier` 與 `triggers`，凡是事件規則或外部內容觸發、又落在 L2 以上的組合，先暫停它的 automation。
