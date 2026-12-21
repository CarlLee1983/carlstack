---
title: "SQL Server 切庫後，舊查詢結果還能編輯嗎？"
description: 用 Datarig 的 SQL Server 切庫修正，設計同名資料表與舊查詢結果的寫入驗收。
publishDate: 2026-12-21T10:02:28+08:00
draft: false
featured: false
tags: [資料庫, SQL Server, 開發工具]
cover: ../../assets/covers/datarig-sql-server-database-switch.webp
coverAlt: 兩座資料庫儲存槽之間，一張資料列卡片停在切換器前
---

假設你在 SQL Server 測試庫查了 `dbo.orders`，結果表格還開著。這時執行 `USE` 切到另一座也有 `dbo.orders` 的資料庫，再從原本的結果表格修一筆訂單。假如介面還停在原庫，寫入卻送往連線目前所在的資料庫，就可能改到另一張同名表。[Microsoft 的 USE 文件](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/use-transact-sql?view=sql-server-ver17) 說明，SQL Server 執行這個語句會切換目前資料庫。介面顯示的連線名稱不能取代工作階段裡的資料庫身分。

## Datarig 修了什麼

12 月 20 日發布的 [Datarig v0.56.0](https://github.com/DokaDev/datarig/releases/tag/v0.56.0) 會在送出查詢前拒絕編輯器中的 `USE`。切換改由資料庫選單或 `:use` 處理，補全和結果識別跟著更新。公告描述的是舊行為可能造成的誤寫，不是已確認的客戶事故，也沒有說新版採用了下述的驗收設計。

## 舊結果可以保留，寫入前要重查

我會在查詢送出時記下連線識別、資料庫、schema、表名與切換世代，再把這組資料跟著結果保存。原庫結果需要留著對照時，可標明來源庫並設為唯讀。切換前送出的查詢即使晚回，也不能覆蓋新庫的結果或變成可編輯。

這個做法比每次清掉所有結果多保留了上下文，也多了一項狀態要維護。如果工具沒有跨庫對照的需求，切庫後直接清掉舊結果、清楚提示重查，比留下可點擊但不可靠的編輯入口簡單。無論哪一種，寫入前都要確認查詢結果與實際寫入的目標庫相符。[Microsoft 的 DB_NAME() 文件](https://learn.microsoft.com/en-us/sql/t-sql/functions/db-name-transact-sql?view=sql-server-ver17) 說明如何取得目前資料庫。要在實際寫入的同一工作階段檢查，不能拿另一條池化連線的結果代替，也不能只用庫名區分不同伺服器。

## 用兩個同名表驗收

在兩個測試庫建立 `dbo.orders`，放相同 ID、不同備註。從 A 查完切到 B，確認 A 的舊格子不能送出寫入；故意讓 A 的查詢晚回，看它會不會覆蓋 B 的新結果。最後從 B 重新查詢並改備註，再用獨立查詢確認只有 B 被改動。切換失敗也要測：介面不能先顯示已在 B，無法確認實際目標時先維持唯讀。

這是可加入資料庫工具的回歸場景，未在 Datarig 或 SQL Server 上實際執行。
