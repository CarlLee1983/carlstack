---
title: Cloudflare Access 的主機名稱目標
description: Cloudflare Access 可以按主機名稱連到內部 SSH 服務。適合常換 IP 的主機，也要另外核對舊 IP 路由是否仍能連入。
publishDate: 2026-12-19T10:01:51+08:00
draft: false
featured: false
tags: [Cloudflare, 資安, 系統設計]
series: 現代網路協定與 API 平台架構
seriesOrder: 40
cover: ../../assets/covers/cloudflare-access-hostname-targets.webp
coverAlt: 紙雕剖面中，一道白色入口和下層走廊分別通往同一間機房
---

內部維運機換了 IP，值班的人不應該改一次登入指令，管理者也不想跟著調整一次 Access 目標。但如果同一台機器還在舊的私網路由內，大家改用名稱登入，並不表示原本的 IP 路徑也跟著關掉。

Cloudflare 在 2026 年 12 月 18 日讓 [Access for Infrastructure 支援主機名稱目標（beta）](https://developers.cloudflare.com/changelog/post/2026-12-18-hostname-targets/)。這次更新適合常重建的維運機，也讓原本混在一起的兩件事變得更容易看清楚：按什麼條件允許登入，以及流量沿哪條路到達機器。

## 同一個欄位，兩種意思

舊的 IP 目標也有 hostname 欄位，但它只是讓應用程式選取目標的標籤，不拿來解析 DNS；使用者仍連 IP，流量經過涵蓋該位址的 CIDR 路由。新的主機名稱目標則把名稱當成使用者實際連線的地址，而且同一 Cloudflare 帳戶下的主機名稱目標不得重複。

重建一台測試維運機時，只要相同名稱能解析到新位置、路由也到得了，Access 不必跟著更改目標。這不代表兩台用途不同的機器可以共用一套權限。名稱應對應同一個維運用途；若一個名稱後面混了測試機和正式機，應先分清目標再安排規則，而不是指望 IP 變更時平台替你判斷是哪一台。

## 目標決定規則，路由負責送流量

官方的[基礎設施應用設定指南](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/non-http/infrastructure-apps/)把兩者分開。應用程式透過名稱或標籤選取目標，並指定相應的協定、埠與 Access 政策；主機名稱路由則把流量送進 Cloudflare Tunnel 或 Mesh。若已有涵蓋這個名稱的路由，可以沿用；如果只需先試一台，精確名稱路由比一次涵蓋一批子網域更容易核對範圍。透過 API 建立目標本身不會順帶建立路由。

管理介面看到新目標，只證明目標設定存在。若支援輪值的工程師登入時找不到主機，先核對名稱解析及路由，再看政策有沒有匹配；別一律把連不上歸因於使用者權限。

## 遷移先留下四筆連線結果

不要只用管理員的帳號測一次。先用一台非正式環境主機，對照下面四個結果：

1. 有權限的測試帳號走名稱登入，能到預定主機。
2. 沒有權限的測試帳號走同一名稱，被拒絕。
3. 維運人員核對這台主機是否仍有直接 IP、其他名稱或既有私網路徑，逐條對照原有控制；不該存在的連入路徑須另行收斂。
4. 在測試環境更換後端位址後，以相同名稱重做允許和拒絕驗收，查看 Access 紀錄與目標主機紀錄是否一致。

第三筆特別重要：Cloudflare 明確說明主機名稱目標只管按該名稱建立的連線。直連 IP 的路徑若也是業務需要，例如舊維運工具暫時還沒遷移，就保留獨立的政策與退役安排，不把兩條路當成同一條。SSH 主機金鑰也照既有程序核對，不能把名稱不變理解成主機身分已自動驗證。

## 哪些機器先換

先挑重建頻繁、能在測試環境演練換 IP 的 SSH 主機。少變更、靠固定 IP 維運的舊系統，可以繼續用 IP 目標，等到名稱解析和替代路徑都有明確的維護責任再遷。以上是遷移驗收建議，未在 Cloudflare 帳戶實際建立 Tunnel 或測試連線。

- [Cloudflare 12 月 18 日更新：以主機名稱連線](https://developers.cloudflare.com/changelog/post/2026-12-18-hostname-targets/)
- [Cloudflare：新增基礎設施應用](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/non-http/infrastructure-apps/)
