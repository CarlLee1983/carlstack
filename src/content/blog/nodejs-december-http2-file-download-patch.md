---
title: "Node.js 12 月安全更新：哪些 HTTP/2 服務要先修？"
description: "Node.js 修補 HTTP/2 檔案回應崩潰風險。用下載路徑辨認優先更新的服務，並核對容器與實際接流量程序。"
publishDate: 2026-12-10T10:02:43+08:00
draft: false
featured: false
tags: [Node.js, 資安, 漏洞修補, 維運]
cover: ../../assets/covers/nodejs-december-http2-file-download-patch.webp
coverAlt: "藍色文件推車載著一張紙，停在紅色檔案走廊的門口。"
---

同一個網站上，「下載發票」和「下載報表」可能走不同路線。一條是 Node.js 開出下載網址，檔案由物件儲存服務直接送出；另一條是後端讀取檔案，把內容放進 HTTP/2 回應送出去。這次盤點先從後者找，兩個按鈕看起來相同，可是讀檔和回應由不同程序負責。

## 先查誰負責把檔案送出去

[Node.js 12 月 9 日安全公告](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases)列出 CVE-2026-143941，嚴重度為高。受影響的程式路徑是原生 HTTP/2 伺服器以 `stream.respondWithFD()` 回應檔案；遠端使用者無須先通過應用程式驗證，就可能讓使用該路徑的程序崩潰。官方未在這份公告確認實際利用。修補版本是 [22.24.0](https://nodejs.org/en/blog/release/v22.24.0)、[24.24.0](https://nodejs.org/en/blog/release/v24.24.0) 和 [26.15.0](https://nodejs.org/en/blog/release/v26.15.0)。

比對一條下載的路由設定、代理上游協定和程式碼。瀏覽器工具顯示 `h2` 只說明瀏覽器到第一個接點用 HTTP/2。如果 CDN 終止 HTTP/2，代理到 Node 用 HTTP/1.1，而且 Node 沒開另外的 HTTP/2 入口，這條路不會走到該原生 API。反過來，若 Node 負責 HTTP/2 且會從檔案描述符送出下載內容，這條就該排在前面。[Node HTTP/2 API 文件](https://nodejs.org/docs/latest-v24.x/api/http2.html#http2streamrespondwithfdfd-headers-options)可用來核對 API 用途。只在自己的程式碼找不到方法名稱時，再檢查負責靜態檔案的框架或轉接套件。

## 先升同一大版，再驗下載路徑

原本跑 24.x 的服務可先升到 24.24.0 或同一版本線更新的修補版，讓這次變更只處理安全更新。交付單記錄新版映像 digest、實際程序回報的 Node 版本，以及裝載該映像的部署目標。CI 主機的 Node 版本、容器基底映像的標籤，都不能代替生產程序的版本。

先讓一小部分流量跑新版。用正常測試帳號確認下載回應、檔案雜湊與既有授權結果；若產品支援部分下載，也核對它原本承諾的回應。觀察部署前後的下載錯誤率、程序重啟數與延遲。如果新、舊兩批同時接請求，逐批記結果。**舊版副本還在接流量，就不把該服務記成已修補。** 若新版的正常下載檢查失敗，停止擴大流量並留存失敗證據；不要把回切到受影響版當作修補完成。

這批公告還包括其他 HTTP、TLS 及執行階段問題。排除這一條下載路徑，只能調整處理順序，不能把服務從整批更新清單移除。這裡提供的是部署驗收方法，沒有重現漏洞，也沒有替任何線上服務做升級測試。下一步可選一個真正在送檔的端點，把「負責送檔的程序、版本與正常下載驗收」三欄補進部署單。
