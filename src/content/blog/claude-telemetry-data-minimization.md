---
title: "Claude 隱私事件與第三方遙測資料管理"
description: "從 Claude 分享標題、網頁位址與裝置資訊的兩份公告，說明網站如何限制第三方 SDK 取得的資料，並驗證遙測與使用者隱私設定。"
publishDate: 2027-01-02T10:04:51+08:00
draft: false
featured: false
tags: [AI 工程化, 資安, API 整合]
series: AI Agent 工程化與工作流實戰
seriesOrder: 145
cover: ../../assets/covers/claude-telemetry-data-minimization.webp
coverAlt: "深色背景中，對話框留在電腦畫面，單張標籤穿過狹窄開口，表示標題也可能被送往外部服務。"
---

一個 AI 對話的標題可能是「下週會議」，也可能直接包含客戶名稱、尚未公開的程式功能或使用者的問題。分析工具若自動取得網頁標題，即使沒有收到對話內文，也可能接觸到原本只應留在應用程式內的資料。

Anthropic 在 2026 年年底公布兩起涉及防詐機制的資料事件。其中一件和外部服務 Sift 收到的資料有關，另一件發生在 Claude Desktop 的裝置測試。兩份公告的產品範圍與處置方式不同。以下依 2027 年 1 月 2 日查閱到的官方說明整理，並討論一般應用程式的設計及驗收；未檢查真實 Claude 帳號或攔截其流量。

## Sift 收到了哪些資料

[Anthropic 的 Sift 公告](https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider) 說明，公司將對話、專案和產物的標題意外傳給防詐供應商。對話標題通常由模型產生，有時會直接引用使用者輸入的內容，也可以由使用者自行編輯。

官方說未傳送完整對話。頁面位址則是另一類資料：含預填 prompt 的連結可能夾帶 prompt；Claude Console 的位址可能有搜尋內容、用量篩選條件或分享 Playground 時附帶的部分文字。官方表示 API 請求與回應未共享。

標題共享涉及以下產品及期間：

- Claude 網頁與 Desktop（所有方案）：2024 年 6 月至 2026 年 12 月。
- Claude Code 網頁：2026 年 1 至 5 月；Desktop 中的 Claude Code：1 至 12 月。
- Claude Duet 網頁與 Desktop：2026 年 9 至 12 月。

官方另明列 Claude Code 終端 CLI、Claude API、Bedrock、Vertex AI、Foundry、第三方模式 Desktop 與 Government 不在這次標題共享範圍。曾授予行動 App 定位權限的使用者，在 2025 年 9 月至 2026 年 7 月推出的版本上，裝置位置也可能被收集。

Sift 向 Anthropic 表示未使用標題資料訓練模型。公開說明仍在調查及要求清除資料，沒有已完成刪除或獨立稽核的證明。官方目前建議行動 App 更新至 1.260709 以上，網頁重新整理、Desktop 重新啟動。

## Desktop 的裝置測試

[另一份官方公告](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) 說明，2026 年 12 月 15 至 27 日，少於一成使用 Claude Desktop 的 Free、Pro、Max 和 Ultra 帳號參與了裝置測試。資料依裝置而異，包含硬體、系統安全設定、VPN 或 Proxy 使用狀態等。公司表示測試沒有讀取聊天、文件及輸入文字，且不適用 Team、Enterprise、API 或終端 Claude Code。

測試已關閉，更新 App 可移除不再運作的程式碼。官方列出的版本依更新頻道不同：stable 是 20.3155.2，latest 是 20.9373.0 以上，staggered 是 19.39161.8 以上。Team 和 Enterprise 未參與這次測試，仍可能落在前一件標題共享的範圍。

## 網站和外部 SDK 的資料責任

以一套虛構的客服 Agent 為例，網站使用第三方防詐服務判斷請求是否異常。業務端需要知道登入時間、結果、工作階段識別值與風險訊號；客服案件標題及使用者提供的附件內容則無須傳給防詐服務。

我會把送往第三方的資料格式獨立起來。事件名稱使用預先定義的值，頁面資訊使用路由樣板，例如 `/tickets/:id`。必要的識別值另做用途及留存期限審查。只允許需要的欄位，不讓 SDK 直接取得完整頁面狀態、原始網址或任意 context 物件。

[OpenTelemetry 敏感資料指南](https://opentelemetry.io/docs/security/handling-sensitive-data/#data-minimization) 建議從收集範圍著手，並檢視 instrumentation 套件實際發出的資料。[URL 語意規範（仍為 Development 狀態）](https://opentelemetry.io/docs/specs/semconv/url/#sensitive-information) 也特別要求已知敏感 query 參數在收集前去除其值，且不得記錄 URL 中的帳號密碼。

透過自有 Collector 轉送的 trace，可以在出口加上 [redaction processor](https://opentelemetry.io/docs/security/config-best-practices/#scrub-sensitive-data)，刪除不在允許清單中的 attributes。但是瀏覽器直接送給外部供應商的請求可能完全不經過 Collector。採用 SDK 時應檢查兩條傳輸路徑，連同 log body、錯誤訊息及 resource attributes 一起處理。雜湊很容易猜出來的識別值也不代表匿名化。

## 驗證第三方收到的資料

建立沒有正式帳號及真實客戶資料的測試環境，讓供應商由本地測試接收端代替。模擬登入成功、登入失敗、切換頁面及重新載入，每個步驟保留接收紀錄。

在對話標題、網址的 query、客戶代號和巢狀 context 裡分別填入不同的合成字串，再驗證以下條件：

- 必要的防詐事件確實送出，事件名稱、結果和時間等預期欄位有值。
- 所有實際送往該接收端的 URL、標頭及 payload 均沒有這組測試字串。
- 若關閉非必要的分析功能，即使事件已排隊或準備重試，也依事先定義的退出政策處理，測試須涵蓋重開 App。
- 必要安全遙測與可選分析用途分開驗收，避免用一個開關承諾它並不控制的範圍。

這是建議的驗收設計，尚未對任何廠商服務執行。若使用者能自訂標題或從預填網址開啟畫面，把這兩個輸入加進每次 SDK 升版的回歸案例，比只測一般固定路由更容易找出不必要的資料傳輸。

延伸閱讀：[PostHog 事件後的 trace 金鑰檢查](/blog/posthog-trace-secret-redaction/)。該案例討論 prompt 及 trace 內容的金鑰，本次則著重頁面 metadata 與外部 SDK 的傳輸路徑。
