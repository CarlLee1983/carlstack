---
title: "Roc 0.1.0 的應用程式與平台"
description: "用一條訂單運費規則試跑 Roc 0.1.0，說明應用程式怎麼借用平台做 I/O，以及導入既有服務前該驗證什麼。"
publishDate: 2026-12-01T10:14:04+08:00
draft: false
featured: false
tags: [開源專案, 技術選型, 開發工具]
repositoryUrl: https://github.com/roc-lang/roc
cover: ../../assets/covers/roc-01-platform-application.webp
coverAlt: "黑色光學台上固定著琥珀色稜鏡，白光從左側射入，橙色光束從右側射出。"
---

Roc 在 11 月 30 日發布[第一個編號版本 0.1.0](https://github.com/roc-lang/roc/releases/tag/0.1.0)。依[專案作者的發布文](https://rtfeldman.com/roc-0.1.0)，這版使用重寫過的編譯器，可以產生原生執行檔，也支援 WebAssembly。這些是編譯器提供的目標。某套平台能否產生指定目標的執行檔，還要看平台有沒有對應的 host。

## 平台提供應用程式可做的 I/O

依 [Roc 語言參考](https://www.roc-lang.org/docs/main/langref/platforms/)，每個應用程式選用一個平台。平台有 Roc API，也有用其他語言實作的 host，負責程式進入點、記憶體管理及 I/O。Roc 標準函式庫本身不提供 I/O。應用程式需要讀檔、發網路請求或寫入資料時，用的是選定平台提供的操作。

這會改變挑函式庫的順序。假設要把一條運費規則接到既有訂單服務，寫計算公式前不必決定資料從哪來。要把同一套規則做成 HTTP 服務時，就得查目標平台是否提供符合需求的 HTTP、日誌、逾時處理與部署支援。平台實作仍在信任範圍內，例如 host 會如何處理檔案路徑，不會因應用程式用了純函式就自動受到隔離。

## 用四個案例檢查運費規則

假設一般配送未滿 NT$1,000 收 NT$80，達門檻免運；偏遠配送固定收 NT$150。規則函式只收到訂單小計和偏遠配送標記，不查資料庫，也不需要時鐘。以下另加一個命令列入口，印出其中一組結果。

```text
deliveryFee : U64, Bool -> U64
deliveryFee = |subtotal, remote| {
    if remote { 150 }
    else if subtotal >= 1000 { 0 }
    else { 80 }
}

expect deliveryFee(999, False) == 80
expect deliveryFee(1000, False) == 0
expect deliveryFee(999, True) == 150
expect deliveryFee(1000, True) == 150

main! = |_args| {
    echo!(U64.to_str(deliveryFee(1000, False)))
    Ok({})
}
```

把內容存成 `main.roc`。在 Linux x86-64 使用官方發行的 Roc 0.1.0，`roc check main.roc` 無錯誤，`roc test main.roc` 通過四例，`roc main.roc` 印出 `0`。這次只執行命令列範例，沒有測試自訂 host、HTTP、WebAssembly 或效能。

四個案例故意都在門檻附近。最後一筆測的是偏遠費用優先於免運門檻。滿一千元時，偏遠配送仍要收費。將來要接進服務，同一組案例可以放在另一側再驗一次，確定平台傳入的單位仍是整數新台幣元，沒有把分當成元。

## 既有服務可以先保留原本的 I/O

若訂單服務已經使用 TypeScript，我會先在現有環境把計費函式從資料讀取抽出來，用同一份測試資料做對照。這條路沒有跨語言部署成本，也能驗證規則與 I/O 的拆分是否有用。若團隊有一段規則需要跨多個 host 共用，再評估 Roc 原型；是否能共用，要以目標平台的介面、編譯組合和整合測試為準。

小規模試作可用同一批輸入比對現有程式與 Roc 的結果。若要把試作接到服務，用平台端測試確認不合法的金額會被拒絕，不能把解析錯誤轉成零元免運。同時驗證缺少設定時的結果，以及不相容時能否回到現有實作。作者發布文的效能對照來自特定社群專案。要為自己的服務做選型，得另外量同一組輸入、同一硬體和相同最佳化設定下的延遲、記憶體及建置時間。
