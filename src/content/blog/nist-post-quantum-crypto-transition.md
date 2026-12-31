---
title: "NIST 後量子密碼遷移時程與系統盤點"
description: "NIST 於 2026 年 12 月 30 日更新密碼演算法遷移時程。整理 P-256、Ed25519、RSA 與 PQC 的使用期限、例外，以及 TLS、SSH、JWT 和長期簽章的遷移方式。"
publishDate: 2026-12-31T10:07:56+08:00
draft: false
featured: false
tags: [資安, API 整合, 系統設計, TLS]
series: 現代網路協定與 API 平台架構
seriesOrder: 43
cover: ../../assets/covers/nist-post-quantum-crypto-transition.webp
coverAlt: "米色紙面上排列的繪圖圓規、幾何曲線與晶格結構。"
---

NIST 在 2026 年 12 月 30 日發布[密碼演算法遷移時程更新](https://csrc.nist.gov/projects/crypto-transitions)。這份時程提前了部分公鑰演算法的淘汰日期。對維護 API、SSH 自動部署及憑證的團隊來說，最先受到新時程影響的可能是 P-256 和 Ed25519。

NIST 說明新的狀態與日期取代 SP 800-131A 及 NIST IR 8547 先前的遷移指引。這些日期是 NIST 的核准政策和遷移規劃，並不代表所有網際網路協定、台灣組織或開源工具同時停止支援。實際義務需依組織適用的規範、契約和產品支援狀況決定。

## 2027 年底前後的差異

依據[完整演算法時程表](https://csrc.nist.gov/projects/crypto-transitions/timelines)，在 NIST 核准範圍內：

- 現在：包含 P-256、Ed25519 在內的小於 384 位元橢圓曲線已列為 deprecated，NIST 建議開始遷移。有限域 DH、MQV 要依 domain parameters 區分狀態，FIPS 186 類型參數的相關使用已不允許。
- 2027 年 12 月 31 日後：上述小曲線單獨用於產生新簽章或建立新金鑰，將不在核准範圍內。既有簽章驗證、既有資料的金鑰重新計算有 legacy use 條件。
- 2028 年 12 月 31 日後：時程概述將 RSA 和 P-384 等其他傳統公鑰演算法逐步列為 deprecated。
- 2032 年 12 月 31 日後：預定普遍不再核准受量子攻擊威脅的公鑰演算法。個別演算法及用途請以完整時程表的列與註解為準。

表內也保留具條件的組合方式。例如已不允許獨立用於簽發時，指定的傳統演算法仍可作為 dual signature 的一部分，只要另一組成演算法獲准簽發。某些傳統 key establishment 也可作為獲准 hybrid 方案的一部分。不能把所有自行組合的演算法都視為符合標準。

換成較長的橢圓曲線或 RSA 金鑰，有時能提供短期相容性，這些仍是傳統公鑰密碼系統。要完成 PQC 遷移，應依產品支援情況導入 NIST 標準化的 ML-KEM（FIPS 203，金鑰封裝）、ML-DSA（FIPS 204，數位簽章）或 SLH-DSA（FIPS 205，數位簽章）。ML-KEM 不能拿來簽 JWT。

## 沿著系統的用途盤點

先以一套虛構的訂單服務為例。它透過 HTTPS 接收 API 請求；CI 以 SSH 存取主機；身分服務透過 JWT 簽發短效 token；出貨文件含有長期驗證的電子簽章。

上述四項即使使用相同金鑰類型，也要分別遷移：

- HTTPS：區分連線的金鑰建立、伺服器憑證簽章和用戶端憑證。採用 PQC 金鑰建立後，憑證簽章未必已切換。
- SSH：區分 host key、使用者金鑰與連線使用的 key exchange。部署工作要與實際 ssh client 和 server 共同驗證支援。
- JWT：若發行方目前簽發 `ES256`，按照時程表，它對應 ECDSA P-256。變更簽發方式前需檢查所有 verifier、JWKS 更新及 token 有效期限，僅使用雙方已支援並經核准的演算法。
- 文件簽章：保留舊公鑰、簽章時間、可信驗證依據及驗證軟體，讓依法或依契約須保留的歷史文件還能接受驗證。不要把 legacy use 一律視為能繼續產生新簽章。

盤點的最小欄位包含系統、用途、演算法及參數、控制端、所有交易對手、資料或簽章須保存多久、現有支援的替代協定，以及何時能停用舊演算法。這是一份工作紀錄，不必另外做平台才能開始。

## 遷移驗收

假設身分服務的 access token 有效期為 15 分鐘，而公開金鑰可能被下游服務快取。這是示範用設定，與任何現有站台無關。若日後已有雙方支援且符合要求的替代演算法，導入順序可以是：

1. 發布新公鑰，保留舊驗證能力。
2. 讓每個測試環境的 verifier 能辨識新金鑰、驗證簽章並拒絕未知或不允許的演算法。
3. 切換測試環境的簽發方式，驗證新舊合法 token 在各自有效條件下的行為。不得接受過期或錯誤 audience 的 token。
4. 確認所有舊 token 的有效期限和金鑰快取更新均有依據，再按照政策決定停止舊 token 簽發與移除舊驗證金鑰的時間。

若相依的 API gateway 或 client 還無合適支援，先安排產品升級及互通測試，而非自行把 PQC 公鑰演算法塞入 JWT header 或更改協定格式。

PQC 可能改變憑證、簽章與握手資料大小。測試時建議同樣用戶端及請求量，比較連線成功率、握手 p95 耗時、資料量、憑證鏈大小和跨舊版用戶端相容性。未對特定產品執行遷移或效能測試，以上是建議驗收項目。

## 下一步

先找出目前對外 TLS、CI 的 SSH 金鑰及 JWT 簽發端使用的演算法，再確認誰能升級每個系統。依需要保密的資料年限與簽章保存期限排優先順序。2027 年底前的工作是建立這份清單及取得能互通的替代方案，而不是直接刪除所有舊金鑰。

延伸閱讀：[TLS 握手與信任鏈](/blog/tls-certificate-verification-debugging/)、[OAuth 2.0 與 OIDC 授權架構](/blog/oauth2-openid-connect-oidc-architecture/)。

來源：[NIST 12/30 更新紀錄](https://csrc.nist.gov/Projects/crypto-transitions/news)、[Cryptographic Algorithm Transitions](https://csrc.nist.gov/projects/crypto-transitions)、[完整時程與適用註解](https://csrc.nist.gov/projects/crypto-transitions/timelines)。
