---
title: "GitHub Secret Scanning 的 Anthropic OAuth 憑證保護"
description: "GitHub 新增 Anthropic、Baseten 等六種憑證偵測，並擴充 push protection 的預設阻擋範圍。整理 Agent 提交程式碼時的偵測、阻擋與憑證撤銷流程。"
publishDate: 2026-12-27T10:00:13+08:00
draft: false
featured: false
tags: [資安, AI Agent Workflow, Git, GitHub Actions]
series: AI Agent 工程化與工作流實戰
seriesOrder: 141
cover: ../../assets/covers/github-secret-scanning-anthropic-oauth.webp
coverAlt: "原始碼提交卡片經過檢查槽，珊瑚色的鑰匙形憑證被分隔到旁邊的托盤。"
---

[GitHub 於 2026 年 12 月 26 日更新 Secret Scanning](https://blog.github.com/changelog/2026-12-26-secret-scanning-adds-anthropic-and-baseten-detectors/)，新增六種供應商憑證的偵測格式，其中三種 Anthropic OAuth 憑證也加入 push protection 的預設阻擋範圍。

AI 開發工具常需要使用 OAuth 或 API 金鑰呼叫外部服務。當 Agent 可以修改 repository、執行指令及提交程式碼時，憑證可能隨除錯設定或暫存文件一起進入 commit。這次更新提供了一個可以加進現有工作流的防護，但要分清每種憑證會觸發哪一種處理。

## 這次新增六種偵測格式

依公告，新增的類型有：

- Anthropic：OAuth access token、refresh token 與 client secret。
- Baseten：API key。
- LogicMonitor：SCIM token。
- Stone Pagamentos：Transactional PRD API key。

公告另外說明，三種 Anthropic OAuth 憑證在已啟用 push protection 的情況下，會成為預設阻擋的類型。Baseten 的 API key 若出現在公開 repository，GitHub 會透過合作夥伴機制通知 Baseten，使供應商可以撤銷或輪替金鑰。其他新增類型不能僅憑這次公告就認定已納入預設阻擋。

這些變更在公開 repository 免費提供；組織擁有的私有或內部 repository 則須符合 GitHub Secret Protection 的適用條件。個人私有庫也不應直接比照組織方案，詳見 [Secret Scanning 的適用範圍](https://docs.github.com/en/code-security/concepts/secret-security/secret-scanning)。

## 告警與阻擋的處理時機不同

Secret Scanning 會掃描 Git 歷史與受支援的內容，新增格式後也會定期重新掃描。這適合查找已進入 repository 的憑證。Push protection 則會在受支援的 push 操作中攔截可辨識的秘密，使提交者可以在資料進入遠端前移除它。

假設 Agent 正在修改一個模型串接服務，產生的設定範例中意外含有實際 OAuth refresh token。若伺服器已啟用且涵蓋該憑證的 push protection，提交有機會在遠端被拒絕。但憑證仍可能存在本機 commit、暫存檔、工具 trace 或其他輸出。若憑證已經外洩，還需要由發行方撤銷，並檢查是否有其他位置留存。

同樣需要區分的是 [Actions 日誌的密鑰掃描](/blog/github-actions-log-secret-scanning/)。它有自己的授權、設定與掃描時機，不能把原始碼 push 的阻擋結果當成工作流日誌已檢查的證明。

## Agent 的提交邊界

我會保留三個獨立的處理環節：

1. Agent 只從限定用途的環境變數或受控 secret store 取得憑證。測試與文件使用不具存取能力的假值。
2. 提交前檢查目標檔案與差異，並使用團隊已核可的秘密掃描機制。GitHub 的 [Push Protection 文件](https://docs.github.com/en/code-security/concepts/secret-security/push-protection) 說明了支援的提交方式與偵測類別，應按實際使用的 CLI、GitHub API 或 MCP 操作確認。
3. 如果 push 因秘密掃描被拒絕，工作流停在原提交，將不含憑證內容的告警識別、檔案位置及負責人交給維運。待確認已清除敏感資訊、處置可能外洩的憑證後，再重新檢查提交。

**Agent 不應為了完成任務自行走 bypass 路徑。** 如果團隊允許受控例外，核准應由獨立的人員作出，並保留理由與對應 commit。否則自動重試很容易把負責攔截問題的機制變成一道可自行跳過的檢查。

## 驗收要與正式憑證分離

測試可以先選一個隔離 repository，記錄方案、push protection 啟用狀態、提交方法及預期告警類型。對每種新增格式分開確認 [官方支援清單](https://docs.github.com/en/code-security/reference/secret-security/supported-secret-scanning-patterns)，因為告警、阻擋及供應商通知的支援範圍並不相同。

有效的測試材料應為供應商明確提供且無存取能力的測試憑證，或經安全人員確認已失效又符合偵測格式的樣本。如果沒有符合條件的測試材料，就把陽性偵測列為待驗。不要為了驗收而建立一個帶真實有效金鑰的公開 commit。

正常提交應可通過；確實落在阻擋範圍的安全測試樣本應被拒絕，並且 Agent 不會自行繞過。若模擬事故處理，確認告警能找到責任人、輪替程序及更新應用程式的途徑。這個演練不應在真實憑證上進行。

各項設定及驗收方式來自 GitHub 文件與上述公告，尚未在實際租戶執行 OAuth 偵測測試。對已有 Agent 自動推送程式碼的團隊，今天可以先選一個 repository，把這六種格式的支援與啟用情形逐項記下，再驗一次遇到阻擋時真正會停止的流程。
