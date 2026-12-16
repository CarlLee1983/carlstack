---
title: "GitHub PR 如何附上畫面驗收紀錄"
description: "GitHub 開放 PR Artifacts 預覽。將桌面與手機的驗收畫面對到受測 commit，避免改版後拿舊截圖當作通過證據。"
publishDate: 2026-12-16T10:02:59+08:00
draft: false
featured: false
tags: [GitHub, 測試, CI/CD]
cover: ../../assets/covers/github-pr-artifacts.webp
coverAlt: "數張不同版面的店面照片疊在紙面上，前景用銅釘固定其中一張。"
---

有人在 PR 裡貼了手機版截圖。兩小時後，另一筆 commit 改了字級和按鈕位置，但截圖還在。同事點開 PR 時，光看那張圖沒辦法判斷自己是不是在審目前這一版。

GitHub 在 [12 月 15 日開放 PR Artifacts 公開預覽](https://blog.github.com/changelog/2026-12-15-pull-request-artifacts-public-preview/)。PR 多了一個 Artifacts 分頁，可放 Markdown 或自包含 HTML，也能附上圖片、影片。報告可綁定一筆 commit，讓審查者知道畫面是哪個版本產生的。功能適用於 GitHub.com；依[操作文件](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/adding-artifacts-to-a-pull-request)，先到帳號的 Feature preview 啟用 Pull Request Artifacts。

## 第一份報告只驗一條流程

以結帳頁改版為例，先挑「手機開啟購物車、改數量、進確認頁」。用假訂單固定商品、金額與配送方式，再在桌面及手機視窗各跑一輪。報告至少留下受測 commit、瀏覽器與視窗大小、走過的操作，以及沒驗到的範圍。截圖應保留能判斷結果的區域，例如金額與送出按鈕是否一起留在可操作範圍內。

如果工具測的是 GitHub Actions 建立的合併結果，就記下該次實際 checkout 的 SHA，另列 PR head，避免把兩者當作同一筆。一次成功的手機模擬結果，也不能代替實機上觸控、鍵盤彈出或瀏覽器工具列變動的檢查。

## 更新 PR 後怎麼看

用兩筆連續 commit 試一次。先讓第一筆產出報告，再送一筆讓窄版畫面故意換行的修改。第二筆尚未產出結果前，舊報告即使能開，也只描述上一版。審查時先比對 SHA；如果畫面只是放在同一個報告名稱下，還要確認報告正文也更新了。新報告產出後再核對畫面與測試資料。

GitHub 提供 REST API、CLI 擴充及 MCP 發布方式。團隊已用 Actions 產出測試附件時，可以保留原本的完整日誌，把審查需要的幾張圖與限制整理到 PR。避免把真實訂單、私密網址或含憑證的紀錄放進報告。只要一份 Markdown 能說清楚，就不必先做互動頁。

這裡是根據官方功能設計的流程，未在專案 PR 實跑。可先用一個有窄版改動的 PR 驗證：沒看過實作的人，能否只憑 SHA、兩張圖和一段操作說明，判斷這次改動是否符合預期。
