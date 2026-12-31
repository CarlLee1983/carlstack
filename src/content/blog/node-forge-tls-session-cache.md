---
title: "node-forge TLS 憑證驗證與 Session Cache"
description: "node-forge 1.4.6 修補 TLS 跨主機 session cache 與同步回呼錯誤。說明適用條件、快取隔離、憑證失敗及重連的回歸驗收。"
publishDate: 2026-12-31T10:07:56+08:00
draft: false
featured: false
tags: [資安, TLS, Node.js, API 整合]
series: 現代網路協定與 API 平台架構
seriesOrder: 44
cover: ../../assets/covers/node-forge-tls-session-cache.webp
coverAlt: "深綠電路板上的兩個玻璃資料膠囊，各有獨立接點與隔板。"
repositoryUrl: https://github.com/digitalbazaar/forge
---

TLS session resumption 讓用戶端在重新連線時重用先前協商的 session 資訊，減少完整握手的成本。當應用程式使用 JavaScript 實作的 TLS 客戶端，這些 session 資訊可能由應用程式自己建立及保存。如果同一個快取跨多個遠端主機使用，函式庫必須確保它只選用適用於目前主機的舊 session。

node-forge 維護者 2026 年 12 月 27 日發布兩份相關安全公告，12 月 30 日更新 GitHub Advisory Database。兩項問題均影響 1.4.5 及以前版本，修補版本為 [1.4.6](https://github.com/digitalbazaar/forge/releases/tag/v1.4.6)。公告使用 CVSS 3.1 7.4 評為高風險，未確認實際遭利用。已核對官方公告與版本紀錄，未安裝或重現漏洞，也沒有對任何線上服務測試。

## 跨主機重用的條件

[CVE-2026-161284](https://github.com/digitalbazaar/forge/security/advisories/GHSA-wh4r-fjr5-fj52) 發生在透過 `forge.tls.createSessionCache()` 建立的同一個 cache 被用於不同主機連線時。該 TLS 客戶端原先沒有按連線的 virtual host 選用可復用的 session。

維護者指出，要造成公告描述的影響，攻擊者還需控制用戶端曾信任的某一主機，並且能攔截之後到另一主機的連線。此時原本針對第二個主機的憑證驗證可能被繞過，造成通訊資料暴露或被修改。

1.4.6 把 session resumption 限制在建立它時使用的 `virtualHost`，包含由呼叫端指定 session ID 的情況。官方提供的臨時做法是按主機分別配置 session cache，或不設定 session cache。

這項弱點針對 `forge.tls` 的特定用法，不能因為 Node.js 專案有 node-forge 相依套件，就推定內建的 `https` 或所有瀏覽器連線受到同一問題影響。也要查閱同版本其他安全公告，因為 node-forge 還包含 PKI 等不同功能。

## 發生憑證驗證錯誤時的回呼

另一份公告 [CVE-2026-161286](https://github.com/digitalbazaar/forge/security/advisories/GHSA-7v6x-962f-pq9p) 的條件不同。TLS 連線發現憑證不可信後，舊版先呼叫 `tlsDataReady` 傳送 fatal alert，稍後才將連線標為失敗。

若應用程式的 transport 在該回呼尚未結束時同步交回來自 peer 的資料，函式庫可能在失敗狀態尚未設定時繼續處理資料。若不可信的 session 被保存，之後的連線也可能錯誤地重用它。公告指出伺服器拒絕用戶端憑證時，舊版也有同樣的順序問題。

1.4.6 會在送出 fatal alert 前設定失敗狀態。無法立即升級的情況，官方建議避免在 `tlsDataReady` 回呼內直接呼叫 `process()`，例如改成稍後處理回傳資料。這項緩解針對回呼順序，跨主機 cache 的問題仍須分開處置。

## 串接多家金流時的快取規劃

假設後端服務透過兩家不同的金流商 API 傳送訂單。共享 TLS session cache 看似能節省記憶體和握手成本，但不同主機、憑證信任政策及服務帳號的連線有不同安全範圍。

應用程式可將 host、port 及連線使用的信任政策納入自己的連線與 cache 分組。當信任政策或用戶端憑證更新時，淘汰舊分組中的 cache，再以新政策建立連線。不需要為每次 API 請求都做完整握手；可以在相同信任配置的連線內使用經驗證的復用能力。

若應用程式沒有使用 node-forge 的自訂 TLS transport，通常先查真正使用的是哪個 client 和套件版本，並按其文件處理。不應看到 CVE 就修改所有 HTTP client 的設定。

關閉 session resumption 會帶來較多完整握手。是否值得長期保留這個限制，應觀察連線建立頻率、握手耗時、CPU 使用量和錯誤率；目前沒有實測資料可以估計改動效能。

## 驗收升級後的實際連線

完成套件更新後，先核對 lockfile、建置產物及最後實際執行的版本，例如 bundle 或容器中的 node-forge，不要只看 package.json 的宣告。

在自行控制的測試環境採用獨立的測試憑證及兩個正常的測試服務，驗收下列通常就該成立的安全性要求：

- 同一可信主機在符合設定時可以正常重連，應用資料完整。
- 不同可信主機各自建立適用於自己的 session，維持預期的身分驗證。
- 不受信任或名稱不符的測試憑證應被拒絕；失敗後不得傳送應用資料或讓下次連線沿用失敗狀態。
- 自訂同步 transport 與一般事件回呼 transport 分別驗收。
- 更新信任根、用戶端憑證等設定後，服務能依新的政策建立連線。

測試不需要攔截第三方流量，也不需要使用維護者的攻擊程式。檢查連線錯誤紀錄時，不應把 session secrets 或任何私鑰寫進日誌。

下一次檢查 API client 的 TLS 設定，可把 session cache 的生命週期、分組以及失敗後的處理方式加進驗收紀錄。對於同時連接多家供應商的服務，這比只跑一個成功的 HTTPS 請求更有用。

延伸閱讀：[TLS 握手與憑證信任鏈](/blog/tls-certificate-verification-debugging/)、[NIST 後量子密碼遷移時程與系統盤點](/blog/nist-post-quantum-crypto-transition/)。

來源：[GHSA-wh4r-fjr5-fj52](https://github.com/digitalbazaar/forge/security/advisories/GHSA-wh4r-fjr5-fj52)、[GHSA-7v6x-962f-pq9p](https://github.com/digitalbazaar/forge/security/advisories/GHSA-7v6x-962f-pq9p)、[v1.4.6](https://github.com/digitalbazaar/forge/releases/tag/v1.4.6)。
