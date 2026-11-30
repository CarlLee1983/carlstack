---
title: "PHP 8.2 安全支援到期前的升級檢查"
description: "PHP 8.2 的上游安全支援將於 2026 年底結束。從套件來源、框架與外掛限制，到實際承接請求的程序，整理升級前需要確認的事。"
publishDate: 2026-11-30T10:04:05+08:00
draft: false
featured: false
tags: [資訊安全, 開源專案, 軟體品質]
cover: ../../assets/covers/php-82-end-of-support-upgrade.webp
coverAlt: "苔綠工作檯上有兩個陶瓷伺服器模組，一個暫由木片撐住，另一個已有替換底座。"
---

[PHP 上游](https://www.php.net/supported-versions.php)將於 2026 年 12 月 31 日結束 PHP 8.2 的安全支援。11 月底的 [WordPress 版本分析](https://adamgreenough.net/blog/wordpress-php-versions/)提出一個容易漏掉的問題：外掛標出的最低 PHP 版本，可以決定能不能更新，卻不代表外掛已在更新的 PHP 上驗證過。Laravel 或其他 PHP 專案也有類似的盤點工作，只是相容條件藏在框架、擴充或部署映像。

這是升級規劃，不是新漏洞通報。11 月發布的[安全更新](/blog/php-november-security-runtime-verification/)能處理當時已知問題，無法延長上游支援期限。

## 先查 8.2 由誰維護

同樣顯示 PHP 8.2，可能是上游映像、作業系統套件、受管主機，或公司自己編譯的版本。上游期限對第一種最直接。若使用另一家供應商的套件，應查它對應的產品版本、完整套件版號、安全公告與支援期限。有些發行版保留原始版本字串、另行回補修正，像 [Red Hat 的支援說明](https://access.redhat.com/security/updates/backporting)所描述的做法。這不代表每個標 8.2 的來源都能繼續取得更新。

盤點時用實際服務分組。Web 是哪個 FPM pool 或容器，排程和佇列用哪個 CLI 或長駐 worker，先分開記。要確認的不只是部署檔寫了什麼，也包含實際跑著的映像與服務。若過渡期間仍要留用 8.2，工單上應有供應商明確承諾的日期，以及換掉它的負責人。

## 安裝得起來，還要測得到實際行為

[WordPress](https://wordpress.org/about/requirements/)目前建議 PHP 8.3 以上。外掛用 `Requires PHP` 標最低版本；自 WordPress 5.8 起，WordPress 從[外掛主 PHP 檔的標頭](https://developer.wordpress.org/plugins/wordpress-org/how-your-readme-txt-works/)讀取這個限制。升級前仍應確認外掛供應商測過的組合。對 WooCommerce 之類會跑付款與 webhook 的站點，我會先在測試環境走一次付款沙盒、訂單更新及郵件排程，才安排切換。不能因首頁正常就判定外掛全部正常。

Composer 專案可在候選映像檢查實際 PHP 和擴充是否符合已裝套件的宣告。[Composer 的 check-platform-reqs](https://getcomposer.org/doc/03-cli.md#check-platform-reqs)會忽略 `config.platform` 的模擬值，檢查執行指令的環境。若 CI 用候選 PHP，部署後的 Web 和 worker 卻使用不同映像，就要各自核對；Composer 的結果也不會替應用測出行為差異。接著至少跑登入、寫入、排程和佇列重啟，視應用選一段最常用的業務流程。

## 選到下一個可維護的版本

PHP 8.3 的上游安全支援到 2027 年底，8.4 到 2028 年底。若目前框架有一條已驗證支援 8.4 的路徑，我會優先比較它與 8.3 的改動量，而不是把最低可升版本直接當終點。若舊外掛只驗到 8.3，也可以先把它當成有期限的過渡，再另開依賴升級工單。

可用少量流量先試一批新容器，核對錯誤率、背景工作與應用日誌，再逐步替換舊副本。回滾映像、資料格式是否向後相容，以及舊 worker 何時退出，都應在切換前寫清楚。此處為建議流程，沒有替任何實際站點做相容性測試，也沒有測量新版效能。
