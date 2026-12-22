---
title: "Oxid 和 OpenTofu 的計畫 JSON 怎麼比？"
description: 用未知值、敏感欄位及 provider 位址三組案例驗證部署審批，再決定是否試遷移。
publishDate: 2026-12-22T10:01:27+08:00
draft: false
featured: false
tags: [基礎設施, DevOps]
cover: ../../assets/covers/oxid-opentofu-plan-json.webp
coverAlt: 放大鏡下並排的兩張基礎設施計畫圖
---

團隊若會用計畫 JSON 決定能不能部署，換一個基礎設施工具不能只看終端機有沒有印出同樣的增刪改數量。假設新建立的資源 ID 要等執行後才知道，但審批器在讀取時把它當成空值，原本要求人工確認的變更就可能走錯分支。

## 先比審批結果，再比印出來的字

[Oxid v0.9.1 發行說明](https://github.com/ops0-ai/oxid/releases/tag/v0.9.1) 於 12 月 21 日 21:23 UTC 發布，列出 provider 位址大小寫、巢狀區塊內敏感欄位標記，以及模板仍含未知部分時的處理修正。該版也會拒絕以忽略 role_arn 的方式匯入 S3 狀態。發行說明提到 0.10 的相容計畫，不能因此推論 0.9.1 已能全面替換 OpenTofu。

[OpenTofu JSON 格式文件](https://opentofu.org/docs/internals/json-format/#change-representation) 把 after、after_unknown 與 after_sensitive 分開描述。審批器不能拿一份 after 就同時判斷值是否為空、是否已知，以及能不能展示。這些屬性有巢狀路徑，不宜只在頂層做一次清理。

## 用三份隔離計畫跑同一套政策

- **未知和空值：** 準備一份由新資源產生值的模板，再準備明確為 null 的設定。審批規則如果依賴該值，前者應按未知值掛起或送審，不得直接沿用空值分支。
- **巢狀敏感欄位：** 用假資料標成敏感，檢查巢狀位置是否正確遮蔽，包含 PR 留言、驗收報表及錯誤訊息，不只看 CLI 畫面。不要把標記當成原始計畫檔已安全刪除資料。
- **provider 位址：** 先固定版本與預期的同一 provider，對照審批器是否把不同輸出的位址判成同一個。只在格式契約明確的地方正規化，不要一股腦把資源名稱、值或路徑全轉成小寫。

把同一組輸入各產生一份計畫，固定相同審批器版本，再記下每項規則的決策差異。必要時另加 replace 動作，確認審批器把刪除後建立當作需要審查，而不是忽略在「有建立」裡。這些是驗收設計，未實跑 Oxid 或 OpenTofu。

先只做隔離環境的計畫比對，不搬正式 state、不執行 apply。若審批結果一致，下一輪才分別驗各 provider、模組與遠端狀態流程；一份漂亮的 JSON 只能證明那一份輸出可以讀。
