---
title: "OpenRouter 的推論路由與資料保留"
description: "從 OpenRouter 與 Novita 的公告釐清零資料保留、供應商轉送與備援路由，補充 12 月的 Verified ZDR 稽核資格，並整理不使用真實客戶資料的驗收方式。"
publishDate: 2026-11-23T10:03:14+08:00
updatedDate: 2026-12-23T10:03:23+08:00
draft: false
featured: false
tags: [AI 工程化, API 整合, 資安]
series: AI Agent 工程化與工作流實戰
seriesOrder: 118
cover: ../../assets/openrouter-inference-data-retention.webp
coverAlt: "一封淺色信封滑入木製分流器，兩個出口通往紅色和藍色托盤。"
---

把私有程式碼交給模型前，後端通常知道模型名稱，卻不一定知道是哪個端點接手、端點後面還有沒有其他供應商。推論閘道可以替應用選路由及備援，但這也讓「資料可以送到哪裡」變成需要驗收的應用規則。

OpenRouter 於 11 月 22 日[公告](https://openrouter.ai/blog/announcements/data-processing-incidents-on-inference-providers/)，已將三家推論供應商移出平台、取消 125 個端點的零資料保留（Zero Data Retention，ZDR）資格，並通知可能受影響的客戶。125 個端點包含預防性移除，不代表每個端點都發生外洩；公告也指出研究未顯示 OpenRouter 本身遭入侵。

## 同一個模型名稱，請求可能走不同路徑

[Novita 的 11 月 22 日公告](https://novita.ai/blog/minimax-requests-privacy-notice/)確認，因路由設定問題，部分本應由 Novita 處理的 MiniMax 請求被轉送至 MiniMax 官方 API。公告指出，2026 年 5 月 28 日至 11 月 11 日使用 Novita 的 MiniMax 模型，請求內容可能被第三方存取或留存，範圍包含直接呼叫 Novita 與經 OpenRouter 轉接的請求。Novita 仍在核實留存與刪除情形，沒有說每筆請求都被保留。

[Together AI 的 11 月 21 日公告](https://www.together.ai/blog/security-event-prompt-leakage-for-requests-in-june-and-july-of-2026)則描述另一條路徑：部分 6、7 月的推論樣本儲存在私人 Hugging Face 儲存庫，存取憑證在公開程式庫曝光後，未獲授權的一方下載了樣本。這是 Together 自述的事件，不把它套到 Novita，也不推定所有供應商有相同原因。若要確認自己是否受影響，從帳戶通知、實際供應商與請求時間著手；有把有效憑證放入可能受影響請求的人，可依公告從乾淨環境撤銷或輪替，並核對憑證使用紀錄。

## 先核供應商、端點與資料保留例外

以虛構的客服摘要為例，產品希望模型整理退貨理由。公開 FAQ 可以使用較大的備援範圍；含客戶資訊的原文則只能到核准端點。應用先按資料用途分類，送出前能去掉的訂單號、地址或聯絡資訊就先移除。只在畫面寫著「已開 ZDR」並不能取代這道判斷。

[OpenRouter 路由文件](https://openrouter.ai/docs/guides/routing/provider-selection)列出供應商白名單 `provider.only`。若選的是供應商名稱而非特定端點，還要確認該名稱涵蓋哪些端點；只寫 `order` 是改變偏好，不能當作允許清單。受限路徑還要核對 [ZDR 文件](https://openrouter.ai/docs/guides/features/zdr) 的幾個邊界：

- `provider.zdr: true` 是推論路由條件。若帳戶或 guardrail 仍允許 Safety Retention，部分允許以防濫用為目的保留內容的端點也可能符合條件。若團隊不接受這個例外，要在對應設定明確排除。
- 文件說部分端點的記憶體提示快取仍可被歸為 ZDR。這跟供應商宣稱不做長期保留不是同一個問題；若契約連暫存都限制，需單獨確認。
- ZDR 條件不會自動套到外掛或自行啟用的工具。網頁搜尋、擷取或其他工具各有資料路徑。先把不需要的工具關掉，有需要再另核供應商和契約。

這些設定能限制閘道可選的路由，卻不能由請求方單獨證明供應商從未轉送或留存。對照端點名單、帳戶政策和供應商書面說明，才能知道應用實際拿到什麼承諾。

## 12 月 21 日更新：Verified ZDR 的驗證範圍

[OpenRouter 12 月 21 日公告](https://openrouter.ai/blog/announcements/verified-zdr/)推出 Verified ZDR，首日涵蓋 127 個模型。端點的資格有兩條路徑：通過每季獨立稽核，首家為 Modal；或通過 Stripe 的供應商資安評估，例如 Google Vertex、Amazon Bedrock 與 OpenAI。兩類資格都經 OpenRouter 持續測試，但第二類不應解讀為同樣接受了每季推論程式碼稽核。供應商頁會標示端點的資格依據；對接受稽核者還會列出日期與公開摘要。

獨立稽核涵蓋請求沿途的代理、負載平衡器、推論服務、日誌、快取、備份與雲端設定。這是在檢查資料是否意外留在某個元件，不只查供應商有沒有宣稱 ZDR。OpenRouter 也會送出合成的 [canary 測試資料](https://openrouter.ai/blog/announcements/provider-canary-testing/)，觀察是否出現非預期的保留或使用。未觀察到測試標記外洩仍無法證明所有請求均未留存；測試範圍和時間都有限。

應用端可開啟 Verified ZDR only，企業管理者也能在組織層級強制執行。Safety Retention 仍是獨立選項。有濫用防護保留例外的端點須經明確允許才可使用；若業務契約不接受例外，就一併限制該選項。僅使用原有 `provider.zdr: true` 不代表已開啟 Verified ZDR only，兩者應分開記錄。

[供應商透明度公告](https://openrouter.ai/blog/announcements/provider-security-transparency/)另提供資料中心與次處理者區域、滲透測試日期及資安稽核欄位。公告當日 105 家供應商只有 64 家至少填妥一項新安全欄位；空白表示未取得資訊。若資料有特定區域或委外條款，仍需對照契約與實際端點。供應商端的稽核不包含自己應用程式記錄的提示詞、追蹤資料或工具呼叫。

## 合規備援用完，就回覆暫時不可用

低風險的內容可以讓公開模型端點彼此備援；帶有受限資料的請求，我會選擇只有已核准端點能接手。有兩家已核准供應商時，可以留一個明確備援；只有一家合格時，該家出問題就暫停摘要、讓人工續辦，或等服務恢復後重試。若企業政策禁止供應商再委外，即使直接串接也要核對上游契約，不能把「不經閘道」當成合規充分條件。

驗收也要包含原路由失效。用無個資、無密鑰的固定假資料，在自己的整合測試替身製造合格端點可用、合格端點全數不可用、以及有一般端點可用但不合格三種狀態。第一種應成功，後兩種要保留人工處理或回覆暫不可用；尤其要斷言最後一種沒有把請求默默轉到一般模型。

若服務選擇 Verified ZDR only，再以相同替身測試「僅標準 ZDR 端點可用」的狀態，應拒絕該端點；這是應用整合驗收方案，尚未針對實際帳戶執行。

另外驗證 API 呼叫者不能透過自訂 JSON 覆寫受限路由，也不要把超時後的背景重試送到另一組預設端點。能確認時記下請求識別、應用的路由政策版本及平台回報的供應商資訊，不記提示詞全文。沒有實際路由證據時，標示未知，不拿原先設定的模型名稱代填。上述是建議驗收，未對真實 OpenRouter 帳戶送出請求，也未量測端點可用率。

下一步可以先把現有應用分成「可送公開內容」和「只送受限端點」兩組，挑一條實際會重試的路徑核對。測試通過的條件是所有合格端點都不回應時，資料仍不會送到未核准的端點。
