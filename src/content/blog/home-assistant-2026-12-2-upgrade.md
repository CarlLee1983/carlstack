---
title: "Home Assistant 2026.12.2 升級後要檢查什麼？"
description: "Home Assistant 換掉 orjson，舊版的 Link 遠端存取也暫停。用 Core、Supervisor 和內外網三項檢查確認升級有沒有做完。"
publishDate: 2026-12-13T10:07:48+08:00
draft: false
featured: false
tags:
  - 資訊安全
  - 事件應變
cover: ../../assets/covers/home-assistant-2026-12-2-upgrade.webp
coverAlt: "帶有亮起狀態燈的家用控制主機，旁邊是一個分離的雲形物件。"
---

家裡的開關照常動作，用手機從外面卻連不回去。這次遇到這種情況，先看 Home Assistant Core 版本。Home Assistant 在 12 月 11 日的[安全公告](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/)說，Nabu Casa 預防性暫停 2026.12.1 或更舊版本的 Home Assistant Link 遠端存取，更新到 2026.12.2 後可恢復。官方當時未發現任何 Home Assistant 實例遭利用的證據。

## Core 更新和遠端存取是兩件事

12 月 10 日，研究團隊揭露了 Python JSON 函式庫 orjson 的問題。[Core 2026.12.2 的發行紀錄](https://github.com/home-assistant/core/releases/tag/2026.12.2)列出了一項依賴變更：以含修補的 meteorjson 取代 orjson。Link 的停用只限 Nabu Casa 提供的遠端路徑。自己架設的反向代理、VPN 或其他連線方式是否關閉，要另查自己的設定；不能拿 Link 顯示離線當成整台主機已隔離。

Home Assistant OS 若看不到更新，官方指示是在「設定」打開右上角選單，選「檢查更新」。公告說這也會自動安裝 Supervisor 2026.12.2。使用 Container 則依自己的部署流程更新到 2026.12.2，並確認重新建立的容器確實在跑新版。部署檔寫上新標籤，舊容器還沒換掉，是兩種狀態。

## 升級後從兩個位置試

在本地網路進入系統資訊，核對 Core 版本；OS 安裝也核對 Supervisor。選一個沒有安全風險、可以隨時恢復的動作，例如切換測試燈，再看裝置回報的狀態與自動化紀錄。這能區分「介面載得出來」和「控制指令確實到裝置」。

使用 Link 的話，再用手機關閉 Wi-Fi，從行動網路登入。測試前保留一條你已驗證的本地管理路徑。如果本地可用而外網失敗，先查 Link 狀態與帳號，不要為了趕快通就開新連入規則。公告有提供人在外地時暫時恢復連線的途徑，我會把它留給要立刻升級、又沒有其他既有管理路徑的情形。

## 其他服務要各自核對

同一份公告也列出 Supervisor、Music Assistant 和 ESPHome 的更新。家裡若同時使用多個專案，記下每個執行中的版本與更新方式。Core 已好不代表其他程序一起換了依賴，也別把 Core 的版本號套到別的專案。

這是依官方公告整理的升級驗收，沒有在實體裝置上實跑。今晚只能先做一件事時，先把執行中的 Core 版本核對清楚；用 Link 的人在升級後再補一次行動網路登入。
