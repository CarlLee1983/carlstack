---
title: "pgx 5.14 的 TLS 驗證與 SQL 查詢漏洞"
description: "pgx 5.14.0 與 5.14.1 分別修正 TLS 主機身分驗證及 simple protocol 的 SQL 注入問題，整理 Go 服務的受影響條件、設定盤點與升級驗收。"
publishDate: 2026-12-27T10:00:13+08:00
draft: false
featured: false
tags: [資安, Go, PostgreSQL, 資料庫, 漏洞修補]
cover: ../../assets/covers/pgx-5-14-tls-query-security.webp
coverAlt: "藍色資料庫連接應用程式終端、憑證文件與查詢卡片。"
---

Go 的 PostgreSQL 驅動 pgx 在 12 月 25 日與 26 日接連發布安全公告。[5.14.1 的變更紀錄](https://github.com/jackc/pgx/blob/v5.14.1/CHANGELOG.md) 說明了兩次更新的修補內容。前一次涉及 TLS 連線的伺服器身分驗證，後一次涉及特定模式下的 SQL 參數處理。

如果服務使用 pgxpool，或透過 ORM 間接使用 pgx，這次值得盤點的不只是 PostgreSQL 伺服器的版本。這兩個問題都出在應用程式端的驅動程式；更新資料庫本身無法替換已經編譯進 Go 服務的 pgx。

## TLS：verify-ca 還需要確認信任來源

[維護者於 12 月 25 日公布的 GHSA-w722-7wvf-5whx](https://github.com/jackc/pgx/security/advisories/GHSA-w722-7wvf-5whx) 列為高風險，影響 pgx v5.0.0 至 v5.13.0，已於 5.14.0 修補。問題在於使用 `sslmode=verify-ca`，同時沒有設定根憑證檔案的連線。

原先的 pgx 會改用系統信任的 CA 驗證憑證鏈，但沒有比對資料庫的主機名稱。這使得位於網路傳輸路徑上的對手可能冒充資料庫，威脅認證資訊及查詢內容。維護者在 5.13.0 重現過問題，並未測試 pgx v4。12 月 26 日公開的 [CVE-2026-160082](https://www.cve.org/CVERecord?id=CVE-2026-160082) 由 VulnCheck 評為 CVSS 4.0 9.1、CVSS 3.1 7.4（[CVE 原始 JSON](https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/160xxx/CVE-2026-160082.json)）。目前未見實際遭利用的證據。

[PostgreSQL 19 的 libpq TLS 說明](https://www.postgresql.org/docs/19/libpq-ssl.html) 有兩個常用設定：

- `verify-ca`：確認憑證鏈能追溯至受信任的 CA。
- `verify-full`：在憑證鏈驗證之外，也比對連線使用的主機名稱。

假設一個訂單 API 使用供應商提供的 PostgreSQL 服務，原本設定 `verify-ca`，部署容器時卻漏掉供應商根憑證。對這種服務，僅檢查資料庫連線是否成功，會漏掉信任來源改變的情況。我的建議是採用 `verify-full` 和供應商指定的 CA、正確的資料庫主機名稱，並把憑證檔案納入容器啟動檢查。若改用 private DNS alias 或在端點前加上代理，須先確認憑證與實際連線名稱是否相容。

## SQL：simple protocol 與 extended protocol

[第二份公告 GHSA-m6r9-8553-h4xj](https://github.com/jackc/pgx/security/advisories/GHSA-m6r9-8553-h4xj) 於 12 月 26 日發布，維護者評為 Moderate（CVSS 3.1 6.5），修補版本為 5.14.1。

PostgreSQL 的 extended protocol 可以將 SQL 與參數分開傳送。pgx 的非預設 simple protocol 則在客戶端處理參數，組成送給資料庫的查詢字串。這次問題與 PostgreSQL 特殊字串的跨行延續規則有關，驅動程式的參數處理器對字串邊界的判讀與資料庫不同。

受影響的應用需同時使用 simple protocol、含相關字串語法的 SQL，且有外部可控制的參數。官方預設的 extended protocol 路徑不受這個漏洞影響。公告提供了重現結果，未公布實際攻擊事件。

檢查時可從 [pgx 的 QueryExecMode 文件](https://pkg.go.dev/github.com/jackc/pgx/v5@v5.14.1#QueryExecMode) 找到 `QueryExecModeSimpleProtocol` 及其他模式，連同連線池初始化、環境設定與單次查詢的模式覆寫一起盤點。如果原本為相容特定代理而採用 simple protocol，先在測試環境確認升級後仍能正常運作。更換查詢模式可能改變代理相容性及參數型別處理，不能未經測試就直接修改正式服務。

## 升級不只看 go.mod

這次至少應升至 pgx 5.14.1，或經確認包含兩項修補的後續版本。我會要求發布紀錄包含每個實際執行的服務、背景 worker 及排程工作。

- 依賴清單：確認直接及傳遞依賴的 pgx v5 版本，並查看正式執行檔的 Go build information 或建置產物的 SBOM。
- TLS 設定：確認實際執行環境的有效連線模式、根憑證來源及主機名稱，不把含密碼的完整 DSN 貼進工單。
- 查詢模式：盤點全域預設與個別查詢覆寫；若需保留 simple protocol，記錄採用原因。
- 整合測試：在隔離資料庫驗證正常憑證可建立連線、無效憑證與不相符的主機名稱會被拒絕。再用一般無敏感資料的查詢測試字串參數、交易、連線池重連與代理相容性。

TLS 或 SQL 驗收失敗時，暫停上線，修正憑證或相容性設定。不要為了讓健康檢查重新通過而停用主機名稱驗證，或者改用字串拼接組 SQL。

若已知舊設定曾長期暴露在不可信網路路徑中，應由維運與資安人員評估相關憑證的輪替及歷史連線紀錄。現在可先挑一個有資料庫連線的 Go worker，對照上述四項建立可供日後重複使用的發布紀錄。這裡沒有實際重現漏洞或執行 PostgreSQL 整合測試；現場結果仍須由服務的測試環境確認。
