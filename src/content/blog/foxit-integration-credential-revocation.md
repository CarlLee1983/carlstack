---
title: "Foxit 資安事件與第三方整合憑證撤銷"
description: "Foxit 確認 eSign 文件遭未授權下載、部分 API 憑證被使用。整理電子簽署、Entra ID 同步、SAML SSO 與使用者登入 Token 各自的處置方式。"
publishDate: 2027-01-02T10:04:51+08:00
draft: false
featured: false
tags: [資安, API 整合, 事件應變]
cover: ../../assets/covers/foxit-integration-credential-revocation.webp
coverAlt: "一組分離的電子連接器與另一組已接合的接頭，表示不同系統憑證應分別撤銷和重新接通。"
---

電子簽署平台可能同時接受應用程式透過 API 建立合約、從身分管理服務同步員工，以及讓員工使用公司 SSO 登入。這三項功能所使用的憑證不一定相同，安全事件發生時也需要分開確認。

Foxit [官方事件狀態頁](https://status.foxit.com/history/inci_EjaXR3OZucx42A) 於 2027 年 1 月 1 日 20:00 UTC（台灣 1 月 2 日 04:00）更新事件調查結果。除管理控制台的整合憑證外，電子簽署及帳號服務也出現在公告中。

## 原廠目前確認的範圍

2026 年 12 月 31 日，Foxit 公布有人未授權存取 Admin Console 部分客戶整合設定及憑證，包含 SAML SSO 和部分目錄同步用的 Microsoft Entra ID client secret。公司也觀察到 Entra ID 應用程式的未授權登入。12 月 30 日 16:00 PT 已部署緊急修補。

1 月 1 日的更新提供更多資訊：

- Foxit eSign 已確認有帳號遭未授權存取、文件下載和部分 API 憑證被不當使用。其他 API Key 的暴露範圍仍在調查。
- Admin Console 也可能涉及 Microsoft、Google、Okta 等更多整合。Microsoft 目錄同步仍須暫停，其他整合的指引將另行公布。
- Foxit Account 的部分電子郵件及登入 Token 遭未授權存取。官方正在處理 Token 失效及暴露範圍，並提醒重設密碼不足以終止既有 Session。

截至此篇查閱時，官方尚未公布完整受影響客戶數和漏洞成因，仍在調查、驗證修補與通知客戶。公告下次預定更新時間是 1 月 2 日 19:00 UTC。此處依已確認資訊提出防禦性工程建議，不假定事故已結束。

## 分清楚每種憑證的核發方

以企業內部一套請款單為例，財務系統利用簽署服務送出合約文件，身分管理系統提供員工名單，使用者則透過 SSO 登入簽署平台。

簽署 API 的憑證應在 API 核發端更替。Foxit 要求組織更新 eSign API credentials 和 access tokens。在整合改用新憑證後，應確認舊值失效。同時檢查可能受影響期間的文件存取及下載紀錄，依資料性質決定是否需要另行調查或通知。

Entra ID 目錄同步使用的 client secret 不同。Foxit 在 12 月 31 日要求撤銷全部目錄同步用 client secret，包括舊的及替換的，即使未看到可疑活動也要處置。應等 Foxit 確認安全後才建立新憑證並恢復同步。此時希望維持服務不中斷的通常輪替流程不適用，先採用官方的暫停措施。

SAML SSO 需和組織的身分提供者管理員一起檢查憑證、設定及登入紀錄。SAML 設定包含公開的中繼資料和不同用途的憑證，應由管理員逐項確認實際受影響的材料。Google 和 Okta 等整合要依後續專屬公告處理。

Foxit Account 登入 Token 則涉及既有使用者工作階段。即使密碼已被更改，如果應用程式仍接受原來的 Session，既有存取可能持續。[Microsoft Entra 的撤銷使用者存取說明](https://learn.microsoft.com/en-us/entra/identity/users/users-revoke-access) 也區分權杖、身分提供者 Session 及應用程式自身控制的 Session，並指出從發起撤銷到實際停止存取可能有延遲。這是一般身分管理機制，Foxit 實際撤銷行為以其公告為準。

## 整合停用與恢復的驗收

對自行管理的企業系統，可為每種連線保留整合 ID、核發方、下游服務、憑證識別值、權限範圍、負責人及撤銷方式。稽核紀錄不要寫入憑證原值。依 [Microsoft Entra 登入紀錄文件](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-ins)，登入紀錄會區分互動式登入、非互動式登入、service principal 與 managed identity 等類別。服務帳號活動不能只看使用者登入報表。

當某個整合須暫停時，記錄受影響業務、暫停時間、已核實撤銷的憑證及仍須調查的 Token。未被執行的背景同步工作另外留存，避免恢復時一次覆蓋人工修正的資料。

用測試租戶與無真實文件的模擬流程設計以下驗收：

- 已撤銷的舊 API 憑證在核發端及實際資源端均不能繼續存取；合法新憑證只在原廠允許恢復時啟用。
- 目錄同步暫停期間，任何排程、手動重試或重新啟動都不得重新發送同步。
- 已終止的應用程式 Session 不能繼續讀取文件，並考量存取 Token 的到期或資源端撤銷延遲。
- 一項整合復原後，確認其他整合仍保持正確狀態，且稽核紀錄能辨識獨立的服務身分與結果。

此處沒有對 Foxit 或企業身分系統執行測試。事件中若仍有未釐清的登入或文件下載，已更新憑證也只是完成控制措施之一。先保全可供調查的紀錄，再依各服務的公告確認下一步。

延伸閱讀：[Exalate Cloud 事件與跨平台同步](/blog/exalate-cloud-breach-salesforce-atlassian-token-revocation/)。
