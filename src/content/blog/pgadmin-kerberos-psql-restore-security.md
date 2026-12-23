---
title: "pgAdmin 4 的 Kerberos 登入與備份還原漏洞"
description: "從 pgAdmin 9.20 的兩項修補，整理伺服器模式下的驗證條件、psql 版本限制與備份還原權限，並列出升級後的驗收項目。"
publishDate: 2026-12-23T10:03:23+08:00
draft: false
featured: false
tags: [資安, 資料庫, 開發工具]
cover: ../../assets/covers/pgadmin-kerberos-psql-restore-security.webp
coverAlt: "紙雕風格的資料庫備份資料夾、檢查閘門與鑰匙象徵還原作業的權限驗證。"
---

12 月 22 日，[TWCERT/CC 發布 pgAdmin 4 資安警訊](https://www.twcert.org.tw/tw/cp-169-11614-7a6bf-1.html)，提醒管理者處理 CVE-2026-145783 與 CVE-2026-145791。這兩項修補已納入 12 月 10 日推出的 [pgAdmin 4 9.20](https://www.pgadmin.org/docs/pgadmin4/latest/release_notes_9_20.html)。警訊發布日期與修補版本發布日期相隔 12 天，並非 22 日才有修補程式。

在公司內架一套 pgAdmin，讓工程師用瀏覽器管理 PostgreSQL，有一個容易忽略的地方。每位使用者登入的是 pgAdmin，而備份還原工具可能由 pgAdmin 伺服器的作業系統帳號執行。管理網站的帳號權限與執行還原作業的作業系統權限是兩個不同的層次。

## 哪些安裝方式需要修補

依 pgAdmin 專案的漏洞說明，兩項漏洞都有特定前提。

- [CVE-2026-145783](https://github.com/pgadmin-org/pgadmin4/issues/10950)，CVSS 3.1 為 9.1。受影響版本為 4.30 至 9.19，使用 Server Mode 且啟用 Kerberos，伺服器安裝 GSSAPI。原本的登入判斷有可能在未驗證票證的情況下接受登入。9.19 之前任意已知帳號包含管理者都可能受影響；9.19 的影響限於經 Kerberos 建立的帳號。
- [CVE-2026-145791](https://github.com/pgadmin-org/pgadmin4/issues/10958)，CVSS 3.1 為 8.8。pgAdmin 9.11 至 9.19 的 Server Mode 使用尚未修補的 psql 執行純文字格式還原，具有還原權限的使用者可能取得 pgAdmin 服務的作業系統帳號執行能力。若實際使用的 psql 已修補，這項漏洞的條件便不成立。

兩項問題的專案說明均排除 Desktop Mode 的對應情境。現有公告未指出野外實際利用。管理者可依部署模式、驗證來源與還原功能盤點，而不必把這兩項漏洞直接套用到所有 PostgreSQL 伺服器。

## 備份檔案交給哪個 psql 執行

純文字 SQL 備份由 psql 解讀，其中可以包含 psql 自身的控制指令。pgAdmin 9.11 開始使用限制模式來降低還原作業執行外部指令的風險，但部分舊版 psql 仍有 PostgreSQL CVE-2026-18408。資料庫伺服器本身的維護紀錄可參考 [PostgreSQL 11 月安全更新](/blog/postgresql-november-update/)，但兩者須分開盤點。依 [pgAdmin 修補紀錄](https://github.com/pgadmin-org/pgadmin4/issues/10958)，受影響的工具版本包括：

- 13 及以前各版（包含 13.23）。
- 14 未滿 14.24、15 未滿 15.19、16 未滿 16.15、17 未滿 17.11、18 未滿 18.6，以及開發中的 19 版。

pgAdmin 9.20 在 Server Mode 還原純文字檔案前會檢查 psql 版本，拒絕不合格或無法辨識的工具。其容器映像也移除 PostgreSQL 13 的工具。曾為 PostgreSQL 13 儲存專用 Binary Path 的部署要一併清查，避免升級後仍指向已不存在的執行檔。

假設資料庫伺服器是 PostgreSQL 16.15，pgAdmin 容器中實際執行還原的卻是 16.14 版 psql。兩個版本分開管理，查詢 SQL 伺服器版本無法證明還原工具已更新。應由管理者核對實際選用的 client binary、映像識別與版本，並在隔離測試環境用無敏感資料的備份做一次還原。

## 還原服務的權限設計

讓開發者查詢測試資料庫，與允許他把任意來源的 SQL 備份交由共用伺服器處理，風險不同。若日常用途集中在查詢、查看 schema 與索引，保留這些權限就夠了。還原作業可交由專門的維運角色，在獨立環境使用受控的備份來源及最小權限執行帳號。

這類設計會增加一次權限核准與作業分流，但還原程序發生異常時，影響範圍較容易限定。管理服務的作業系統帳號也不應持有其他專案的密鑰、共用部署權限或不必要的主機目錄。

## 升級後的驗收

在獨立測試環境依序檢查：

1. pgAdmin 已更新至 9.20 或官方後續修補版；記錄實際映像或套件版本。
2. 若啟用 Kerberos，合法票證可以正常登入；缺少有效票證的請求一律拒絕，非管理者不能取得管理權限。
3. 確認還原作業設定的 psql 實際版本。已知不相容的舊工具應在開始還原前被拒絕，並提供清楚訊息。
4. 使用已核准的測試備份及修補後的工具執行正常還原，查對還原後的資料筆數與預期內容。普通查詢帳號應無法發起管理者的還原工作。

以上是驗收方案，沒有實際安裝 pgAdmin 或重現漏洞。現場若使用共用 pgAdmin，今天可先確認 Server Mode、Kerberos、psql 路徑及具有還原權限的帳號，再安排升級和正常還原測試。把登入驗證與還原權限納入日後的管理工具更新流程。
