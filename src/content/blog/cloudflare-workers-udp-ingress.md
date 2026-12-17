---
title: Cloudflare Workers 如何接收 UDP 封包
description: 拆解 Spectrum、Worker 與 Durable Object 的分工，說明何時適合放進多人遊戲，以及為什麼瀏覽器版不必跟著換協定。
publishDate: 2026-12-17T10:01:14+08:00
tags: [Cloudflare, Workers, 系統設計]
draft: false
featured: false
series: 現代網路協定與 API 平台架構
seriesOrder: 39
cover: "../../assets/covers/cloudflare-workers-udp-ingress.webp"
coverAlt: 發光封包穿過中央閘道，分流至不同的房間模組。
---

一款多人遊戲要同步角色位置，也要處理加入房間、結算與發獎。前者漏掉一筆舊座標，下筆通常能蓋過去；後者漏掉一筆，就可能讓玩家拿不到獎勵。選協定前，先把這兩類訊息分開。

Cloudflare 在 2026 年 12 月 16 日[開放 Workers 入站 UDP 公測](https://developers.cloudflare.com/changelog/post/2026-12-16-inbound-udp/)。如果客戶端能直接送 UDP，現在可以由 Spectrum 將封包交給 Worker，不用先架一台常駐的 UDP 伺服器。這不是讓網頁 JavaScript 直接打 UDP，也沒有替遊戲補上掉包重送。

## Worker 收封包，房間保存狀態

Spectrum 以來源 IP 和來源連接埠把封包分成流，同一條流交給一次 `connect()`。Worker 從可讀串流每次取得一個完整 datagram；要回覆時，再把封包寫回原本的 socket。這裡的流是服務端用來整理封包的邊界，不是玩家身分。裝置從 Wi-Fi 切到行動網路時，來源可能改變，不能靠這組位址找回帳號。

房間是另一個邊界。Worker 應先確認格式和房間成員資格，再把可接受的訊息經 RPC 交給該房間的 Durable Object。RPC 傳的是資料，不是 UDP socket；由 Worker 把回覆送回客戶端。一個房間不必分散在多個 Worker 實例的記憶體中，但分房並不會讓單一熱門房間自動變快。

公告示例用第一個位元組辨識房間，它是路由示範，不是登入或房間授權。正式設計要有短效的房間憑證，而且不能讓陌生封包直接建立任意房間。

## 先挑一種丟了也沒關係的訊息

假設原生版有四人房，每位玩家每秒給伺服器 20 筆位置更新。單房約 80 個入站封包／秒，100 個活躍房約 8,000 個／秒。這只算入站，沒算廣播、重連及回覆；若一封包對一次 RPC，就是同量級的房間呼叫。這是教學試算，不是平台實測或配額。

第一版可替位置加入序號，晚到的舊狀態直接丟棄。入房、結算等不可漏掉的操作保留既有 HTTPS 或 WebSocket 流程；試跑時特別確認斷線重連不會重複結算。若只有瀏覽器版，先用 WebSocket 做出同一套房間邏輯。等量到舊位置堵住新位置、而且原生客戶端確實需要另一條路，再比較 UDP。

## 試跑只回答一個問題

用兩個測試房，讓其中一房產生較大的更新量。記錄每房的封包率、可辨識的序號缺口、從送出到收到回覆的延遲、RPC 呼叫數；另外測掉包、亂序及切網重連，確認房間狀態與結算沒有一起壞掉。本文沒有啟用付費網域或執行壓測。

開跑前先查網域方案：公告所列 Pro／Business 網域各可用一個 Worker-origin UDP 與一個 TCP 應用，各限單一連接埠；Enterprise 需 Spectrum Enterprise 加購。Worker 相容日期在 2026-12-16 以前時，公告指定加入 `udp_ingress`。先拿一條位置訊息和現有方案比，別為了試收封包先改整個遊戲協定。

需要比較傳輸語意時，可接著讀本站的 [TCP、UDP 與 QUIC](/blog/tcp-vs-udp-vs-quic-transport-protocols/)。
