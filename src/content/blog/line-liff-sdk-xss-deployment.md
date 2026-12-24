---
title: "LINE LIFF SDK 的 XSS 漏洞與版本更新"
description: "CVE-2026-112148 已於 12 月 23 日納入 GitHub Advisory Database。整理 CDN、npm 及自行託管 SDK 的更新方式與瀏覽器驗收。"
publishDate: 2026-12-24T10:06:32+08:00
draft: false
featured: false
tags: [資安, 前端開發, API 整合]
cover: ../../assets/covers/line-liff-sdk-xss-deployment.webp
coverAlt: "手機與桌面瀏覽器旁的新舊 JavaScript 元件和快取區域，以及代表安全更新的盾牌。"
---

台灣不少 LINE 官方帳號會透過 LIFF 或 LINE MINI App 提供會員、查詢訂單、預約等網頁功能。12 月 23 日，[GitHub Advisory Database 收錄 CVE-2026-112148](https://github.com/advisories/GHSA-wppr-qmp4-w627)。這是一次新收錄，並不是 12 月才推出修補。LINE Developers 早在 9 月 30 日發布 LIFF 2.31.1，10 月 20 日公開漏洞說明。

對開發者而言，這個案例有一個實際的維護問題。LIFF SDK 可以從 LINE CDN 載入，也可以含在自己的前端 bundle 裡；使用者實際載入的版本未必等於 repository 的版本。

## 漏洞影響的是什麼

[LY Corporation 官方公告](https://line.github.io/security-advisory-blog/CVE-2026-112148/) 列出 LIFF SDK 2.20.0 至 2.31.0 受影響，2.31.1 起修補，CVSS 4.0 為 5.1。這是一項 DOM-based XSS，條件是使用者在外部瀏覽器開啟特定網址，在該 LIFF 應用的網域下可能執行非預期的 JavaScript。

當應用將登入資訊或敏感資料放在可被 JavaScript 讀取的位置，風險就包含資料被讀取。若應用允許登入中的使用者進行某些操作，也可能在其身分下發出非預期請求。實際結果取決於應用程式本身的資料儲存及後端權限，不能由此認定所有 LIFF 使用者的權杖都已外洩。官方公告未宣稱已遭實際利用。

HttpOnly Cookie 是降低直接讀取 Cookie 風險的一種措施，但在同來源網頁中執行的程式仍可能帶著瀏覽器的登入狀態送出請求。因此，修補 SDK 和後端授權都要維持。

## 依 SDK 整合方式決定更新流程

依 [LINE Developers v2.31.1 版本說明](https://developers.line.biz/en/docs/liff/release-notes/#liff-v2-31-1) 與官方漏洞公告：

- 使用 CDN edge 路徑的網頁由 LINE 提供更新版，仍要驗證正式頁面確實載入已修補版本。
- 使用固定版本 CDN 路徑者，需要修改網址，換成不早於 2.31.1 的版本。
- 使用 npm 的專案需要更新依賴及 lockfile、重新建置並部署前端。
- 自行託管 SDK 的專案則需更換伺服器上的對應檔案，同時清理或更新應用自行管理的舊快取。

舉例來說，一個 Vue 專案透過 npm 更新了依賴，但 CDN 還提供上週建置的 HTML；即使 CI 測試成功，瀏覽器仍可能下載舊 bundle。相反地，只檢查 npm 安裝結果也無法涵蓋 HTML 內另外使用固定 CDN 版本的網頁。

## 在正式網址驗收

[LINE Developers 的 11 月公告列表](https://developers.line.biz/en/news/tags/liff/1/) 記載，舊版 SDK 的固定 CDN 路徑限制已於 11 月 25 日實施，生效時間可能受使用者環境及快取影響。[12 月 17 日原廠回顧](https://developers.line.biz/en/tips/2026/12/17/2026-feature-roundup/) 也確認限制已生效。12 月 23 日的 GHSA 收錄既不是新修補，也不是限制實施的起點。

建議在發布紀錄中留下前端建置版本、SDK 整合方式、測試網址及瀏覽器驗收結果。用測試帳號與不含私人資料的環境完成以下檢查：

1. 從 LINE 開啟 LIFF 網頁，再用外部瀏覽器開啟相同應用。確認兩條正常登入流程及導回路徑。
2. 在瀏覽器開發工具確認實際下載的 JavaScript 檔案。若 SDK 已包入 bundle，可依建置清單、lockfile 與實際回傳的 bundle 雜湊對照來源。若應用方便提供非敏感的版本診斷資訊，亦可記錄 SDK 版本。
3. 以原本開啟過舊版的測試瀏覽器重訪，不先手動清空全部快取；若服務有 Service Worker 或 Cache Storage，確認更新流程將使用者帶到安全版。以全新瀏覽器當第二組測試。
4. 以兩個不同的測試會員查詢各自的訂單，確認 API 仍會依伺服器驗證的身分執行授權，而非相信瀏覽器傳來的會員 ID。

這些項目是部署與權限回歸建議；官方尚保留漏洞技術細節，本文沒有公開攻擊網址，也沒有對任何線上 LIFF 應用執行漏洞測試。若已懷疑發生事件，請依應用的日誌和受影響資料採取應變措施，不要只靠升級版本判斷是否安全。

對日常維護來說，先從所有 LIFF 入口列出 SDK 載入來源與實際版本，是比單獨跑套件更新更有效的盤點方法。
