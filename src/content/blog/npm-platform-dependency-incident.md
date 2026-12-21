---
title: "Linux CI 沒裝到的 npm 套件，怎麼查 Windows 打包機？"
description: 從兩則 npm 惡意套件公告出發，分開查鎖定檔、實際安裝證據和主機接觸過的憑證。
publishDate: 2026-12-21T10:02:28+08:00
draft: false
featured: false
tags: [軟體供應鏈, 資安, CI/CD]
cover: ../../assets/covers/npm-platform-dependency-incident.webp
coverAlt: 兩個工作檯之間放著一份相依清單，右邊的零件單獨隔離在盤中
---

Linux 的 CI 沒有裝到一個套件，不代表 Windows 打包機也沒裝到。遇到套件安全公告，先查哪個版本進過建置，再查那台主機當時能接觸哪些憑證。

## 12 月 20 日的兩則公告

GitHub Advisory Database 將 [@corca-org/ceal-win32-x64 的 1.1.3](https://github.com/advisories/GHSA-mpc4-9vg3-j48w) 列為惡意，沒有修正版。公告建議把安裝或執行過的主機視為可能失陷，並從另一台乾淨電腦輪替該主機能存取的憑證。移除套件不是復原完成的證據。

同日公告也將 [@alexa-ai/cli 的 99.0.0 與 99.0.1](https://github.com/advisories/GHSA-4fpv-pphj-4c89) 列為惡意，沒有修正版。紀錄顯示安裝流程會連外；這不足以推斷 Amazon 遭入侵，也不能把兩則公告當成同一件事。

## 用發行版本回查，而不是只看今天的 node_modules

先找出交付物的 commit 與對應的 CI run。依 Windows、Linux 和 macOS 各列一筆：套件名及解析版本、平台與架構、runner 或打包主機、當時能讀取的憑證。先讀那次提交的鎖定檔和做好的 SBOM，再查 CI 安裝紀錄與產物；不用為了查證去重裝可疑版本。

[npm 的鎖定檔文件](https://docs.npmjs.com/cli/v11/configuring-npm/package-lock-json/) 區分套件位置、精確版本和可選相依。[套件描述文件](https://docs.npmjs.com/cli/v11/configuring-npm/package-json/) 也有作業系統和架構條件。鎖定檔命中表示這個版本曾在解析資料中出現，**不單獨證明某台主機實際安裝過**。反過來，Linux runner 沒安裝也不能替 Windows runner 背書。若只剩鎖定檔而沒有歷史安裝證據，就寫「待確認」，不要填「未受影響」。

## 隔離、輪替，再決定能不能發行

命中 Corca 公告條件時，先把受影響的 runner 或工作站隔離，暫停從該環境產生簽署或發布結果。在乾淨環境檢查它實際可讀的套件發布權杖、雲端憑證和簽署權限，撤銷或輪替暴露項，保存稽核紀錄並重建。不要直接刪掉唯一一份紀錄，也不要只更新套件就重開發布。

之後可在測試環境拿兩份已保存的依賴清單做驗收。一份只有 Linux 安裝結果，另一份含 Windows 專用依賴。兩份都必須能回查到對應發行版本，且掃描結果能區分「鎖定檔命中」「確認安裝」「沒有足夠證據」。這是盤點方法，不是對任何實際主機的鑑識結果。
