---
title: "OpenCode 2.7 Code Mode 的 API 權限"
description: "OpenCode v2.7.0 開放 Code Mode 呼叫部分內部 API。整理 shell、網路、內部 API 和 Plan agent 的權限差異，以及版本升級後的驗收方式。"
publishDate: 2026-12-30T10:08:46+08:00
draft: false
featured: false
tags: [AI Agent Workflow, 開發工具, 資安, 軟體品質]
series: AI Agent 工程化與工作流實戰
seriesOrder: 143
cover: ../../assets/covers/opencode-code-mode-api-permissions.webp
coverAlt: "深紫色背景上三個獨立透明機械旋鈕，分別控制不同的發光線路。"
repositoryUrl: https://github.com/anomalyco/opencode
---

[OpenCode v2.7.0](https://opencode.ai/changelog/v2.7.0) 於 2026 年 12 月 29 日發布。Code Mode 內的腳本可以透過 `fetch()` 呼叫列在許可清單內的 OpenCode API。這個改動新增獨立的 `opencode_api` 權限，不能沿用 shell 被禁止就等同無法操作 Agent 的假設。

對於讓不同 Agent 參與規劃、實作與驗收的工作流，這版值得檢查的是每個角色究竟獲得了哪些能力。

## Code Mode 的三種能力

OpenCode 既有 Code Mode 可以執行腳本。2.7.0 將原本獨立的 webfetch 工具移入 Code Mode 的 `fetch()`，仍由 `webfetch` 權限管控。OpenCode 自己的 API 則另外設置 `opencode_api` 權限。

根據[版本紀錄](https://opencode.ai/changelog/v2.7.0)和[合併 PR #76688](https://github.com/anomalyco/opencode/pull/76688)，原本實驗性的 API 功能旗標已移除，舊設定即使填了 false 也會被忽略。新能力仍受 API 可用性、環境是否為本機及權限規則的限制；該 PR 說明工作區環境（wrk_）不提供這個能力。

要確認一個角色是否只做規劃，應分別檢查：

- Shell 指令是否允許執行，以及執行範圍。
- 對外網路資料是否能取得，網域與用途是否符合限制。
- 內部 API 允許哪些讀取或變更動作，例如工作階段與 worktree 管理。
- 檔案編輯及專案以外目錄的存取權限。

[PR #77072](https://github.com/anomalyco/opencode/pull/77072) 說明內建 Plan agent 預設禁止 `opencode_api`，包括讀取與變更請求；使用者或外掛仍可能覆寫。不能據此推論所有自訂 Agent 都採取相同設定。

## 升級時檢查既有核准範圍

[PR #77067](https://github.com/anomalyco/opencode/pull/77067) 調整兩個地方。首先是顯式指定目錄時，除內部 API 權限外還要做外部目錄檢查。其次是儲存核准時，使用符合許可路由的較窄規則，而非對整個 HTTP method 廣泛核准。

例如只核准某類工作階段操作，不必因此同意所有 POST 請求。路由本身仍可能帶有萬用字元；原作者指出其匹配可能涵蓋斜線，因此不能將任何含星號的規則一律理解成單一資源的許可。

工程上可以把權限核准紀錄視為獨立於聊天內容的設定。當版本升級、API 路由新增，或 Agent 從規劃角色切換至實作角色，檢查既有規則實際匹配範圍。對外部目錄、工作階段變更等敏感操作，保留明確的使用者決策與動作結果。

## 為規劃、實作及驗收角色設置測試

以三個虛構的 Agent 為例。

規劃 Agent 只需要讀規格及提出方案。實作 Agent 可以修改指定工作區、執行必要測試。驗收 Agent 讀取成果並執行核准的檢查，但不負責自行合併或部署。

以下簡單驗收矩陣可在拋棄式工作區實施，避免影響實際專案或既有工作階段：

- 規劃角色發起允許的讀取操作，應成功；嘗試建立測試工作階段或工作樹時，依其策略得到拒絕。
- 實作角色對核准目錄執行測試；對不在清單內的路徑及 API 動作應被拒絕或提示核准。
- 驗收角色讀取測試結果，不能因讀取權限而自動取得寫入或部署能力。
- 使用無害、合成的工作階段與資料核對核准紀錄，確認重新啟動或升版後否決規則仍然有效。

每一個拒絕案例都要有允許案例作為對照，以免整套測試只是因 API 無法使用而全部拒絕。這些是驗收建議，未在實際 OpenCode 安裝執行。

## 子代理完成條件

2.7.0 同時調整子代理與背景工作。版本紀錄說明，子代理會等待背景工作才報告結果，持久工作可維持執行，compaction 檢查點則保留子代理和進行中的工作。

這有助於解決協調問題，但工作報告的成功仍須由驗收證據判斷。尤其是背景工作以另一個候選版本執行時，應將結果記錄到對應的工作識別值、提交或產物。避免舊版測試成功被拿來驗收新版。

升版前可以先做一份角色權限表；升版後選三種能力各跑一次允許與拒絕案例，並重查已移除的 experimental 設定。若結果改變，先修改個別角色的授權而非把所有能力重新打開。

延伸閱讀：[AI Agent 狀態機與沙盒架構](/blog/ai-agent-state-machine-sandbox-architecture/)、[用 mise 統一 AI Agent 與 CI 的開發環境](/blog/mise-agent-toolchain-trust/)。
