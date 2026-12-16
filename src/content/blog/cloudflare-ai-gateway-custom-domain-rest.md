---
title: "Cloudflare AI Gateway 自訂網域支援 REST API"
description: "同一套 API 改走自訂網域時，哪些路徑和標頭要調整，以及切換前要驗證哪些回應。"
publishDate: 2026-12-16T10:02:59+08:00
draft: false
featured: false
tags: [Cloudflare, API 整合, AI 工程化]
cover: ../../assets/covers/cloudflare-ai-gateway-custom-domain-rest.webp
coverAlt: "兩條發光的玻璃管通往同一個金屬接點，前方是一枚切換開關。"
---

[Cloudflare 在 12 月 15 日宣布](https://developers.cloudflare.com/changelog/post/2026-12-15-custom-domains-rest-api/)，AI Gateway 的自訂網域現在能直接接收 REST API。以前自訂網域可用供應商原生路徑與 OpenAI 相容的 `/compat` 路徑；這次新增 `/run`、`/v1/chat/completions`、`/v1/responses` 和 `/v1/messages`。已在用 `/compat` 的服務可以維持原狀，不用因為公告就換路徑。

## 哪些設定要改

假設後端原本透過 `api.cloudflare.com` 呼叫 REST Chat Completions。改用 `ai.example.com` 後，實際送出的路徑是 `POST /v1/chat/completions`。使用 OpenAI SDK 時，Cloudflare 的官方範例把 base URL 設為 `https://ai.example.com/v1`，由 SDK 補上資源路徑。不要把完整 `/chat/completions` 填成 base URL，再讓 SDK 接一次。

請求內容和模型名稱沿用原 REST API。自訂網域已對應帳號與 gateway，網址不再需要帳號 ID，也不用送 `cf-aig-gateway-id`。官方範例仍使用 AI Gateway token。如果另外加了 Cloudflare Access，還要用實際部署的服務身分驗證能否通過，不要單靠自己的瀏覽器登入結果判斷。

## 用三筆合成請求驗收

- **一般請求**：新舊端點送同一份不含個資的請求。比對 HTTP 結果、回應欄位、實際選用的模型及能否在正確的 gateway 找到紀錄。生成文字可能不同，不用逐字相等當門檻。
- **串流或工具呼叫**：挑正式服務確實使用的功能，確認客戶端能讀到最後一個事件；若會解析工具參數，也跟著驗一次。單筆非串流的 200 不能代表這條路徑正常。
- **沒有憑證或憑證錯誤**：用隔離環境的請求確認預期的拒絕行為；失敗應能從狀態與日誌分辨是網域、Access 還是 gateway 驗證。

切換時先改一個測試環境的 base URL，保留舊設定供回退。不要同時換模型或重試策略，否則用量、錯誤率變動時，很難判斷是哪個因素造成。這是依官方公告整理的遷移做法，未對正式 gateway 發出測試請求。若遷移也牽涉模型版本，可再參考[模型切換前如何保存基準](/blog/workers-ai-deepseek-1214/)。
