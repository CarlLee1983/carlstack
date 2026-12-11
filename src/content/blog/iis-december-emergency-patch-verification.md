---
title: "IIS 12 月 10 日緊急更新怎麼驗收？"
description: "微軟 12 月 10 日緊急修補已遭利用的 CVE-2026-105519。按 Windows 版本核對更新，分開記錄主機修補與入侵排查。"
publishDate: 2026-12-11T10:03:01+08:00
draft: false
featured: false
tags: [資安, 漏洞修補, IIS, 維運]
cover: ../../assets/covers/iis-december-emergency-patch-verification.webp
coverAlt: "檢查站桌上的夾板夾著兩張維護單，分別蓋著橘色與藍灰色印記。"
---

如果週二已在 IIS 主機裝過 .NET Framework 更新，週四的工單還是得重新核對。[微軟 12 月 10 日的緊急公告](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519)處理的是 CVE-2026-105519，和 [12 月 8 日的 NemesIIS](/blog/unauthenticated-vulnerability-patch-priority/) 是兩個漏洞。微軟將新漏洞列為 Critical，並確認有實際利用。公告指出影響依應用程式配置而異，從存取受保護功能到可能遠端執行程式碼。維運檢查依官方公告整理，未在 IIS 環境演練。

## 按主機版本核對更新

從實際接收流量的 IIS 主機開始。版本清單至少要能分辨 Windows 版本、一般更新或 Hotpatch 通道，以及該機使用的 .NET Framework。以一般通道的 [Windows Server 2025 更新 KB5143580](https://support.microsoft.com/en-us/servicing/os/windows-server/2026/12/kb5143580-windows-server-2025-security-update)與 [Windows Server 2022 更新 KB5143584](https://support.microsoft.com/en-us/servicing/os/windows-server/2026/12/kb5143584-windows-server-2022-security-update)為例，兩個版本的更新紀錄不同。Server 2022 的 KB5143584 已包含 12 月 8 日的 Windows 累積更新，但和處理 NemesIIS 的 .NET Framework 累積更新是兩個套件。完整適用範圍以 [Microsoft Security Update Guide](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105519)為準。若更新已被後續套件取代，記下依據，別因為找不到舊 KB 號碼就判定未修補。

想像兩台 IIS 在同一個負載平衡器後面。第一台已完成微軟要求的重啟，第二台更新仍在等待重啟。用正式網址登入成功，只證明這次請求得到正確結果。工單應分別留下兩台的套件／組建、必要重啟結果，以及用一般測試帳號核對正常登入和授權的紀錄。**還有一台未完成的受影響節點在接流量，就不把整組主機標為已修補。**

短時間內無法更新時，可先縮小暴露範圍。微軟也列出既已使用 Azure Front Door 的暫時 WAF 防護；這可以作為維護窗口前的措施，但主機的修補狀態仍須另查。

## 修補工單與入侵調查分開結案

更新成功只能回答漏洞目前是否已修。在需要調查的環境，第二份紀錄要回答更新前有沒有發現異常，以及哪些帳號、應用程式或主機可能牽涉其中。微軟特別提醒，懷疑傳統 ASP.NET 主機遭入侵時，要調查 machine key 是否外流，按支援方式輪替已外流的金鑰並處理受影響主機。先和應用程式負責人排好驗收，因為輪替可能影響登入與以舊金鑰保護的資料。

交班時把每台主機的「已確認套件與重啟」和「入侵排查待辦」放成兩欄。值班的人就能看出哪些能恢復接流量，哪些還要留證據或等待事件處理判斷。
