---
title: "SourceFS 的 Git 物件快取與按需 Checkout"
description: "拆解 SourceFS 如何用虛擬檔案與 commit 快取減少 Git packfile 工作，並比較大量 CI 與 Agent checkout 的量測方式及信任邊界。"
publishDate: 2026-12-29T10:04:22+08:00
draft: false
featured: false
tags: [Git, DevOps, CI/CD, AI Agent Workflow, 效能優化]
cover: ../../assets/covers/sourcefs-git-object-cache.webp
coverAlt: "暖色紙雕樹上有淡色檔案，樹根與分枝連接三個彩色資料夾。"
---

一個程式開發 Agent 往往只需修改少數目錄。若每次執行都建立全新的 Git 工作區，伺服器得反覆處理相似的物件請求，工作區也可能下載大量用不到的素材。CI 同時建置多個分支時，情況更明顯。

12 月 29 日台北時間上午，[Hacker News 的討論](https://news.ycombinator.com/item?id=51093845) 提及 SourceFS 的 [Git 擴充與快取設計文章](https://www.source.dev/journal/beyond-the-git-bottleneck)。原文未標明可核實的發布時間，以下依當次討論與原廠技術說明整理。

## Git checkout 的成本分布

Git 的 commit 指向 tree，每個 tree 記錄檔案名稱、模式及相應物件雜湊。blob 則保存檔案內容。一般 clone 會由伺服器選取並打包所需物件，客戶端接收 packfile 並整理工作區。大量短命工作區即使只差幾個檔案，也會重複涉及協商、壓縮、傳輸與解包。

現有 Git [partial clone 文件](https://git-scm.com/docs/partial-clone) 說明可延遲取得部分物件；shallow clone 則限制歷史深度。兩者解決的成本不同。以 `--filter=blob:none` 為例，若立即 checkout 全部檔案，仍可能需要抓取目前快照所需的 blob。

SourceFS 加入一層虛擬檔案系統。依原廠設計，第一次取得 commit、tree 與所需物件後，先以內容雜湊建立可重用的檔案快取。工作區顯示檔案及其屬性，但內容直到實際讀取時才下載到本機。另一個工作區讀到相同 blob，可以使用先前快取。

## 重建同一個 commit

Git 的原始 commit 物件包含 tree hash、parent、作者與訊息等。SourceFS 表示它會保留原始 commit，並使用快取的檔案 metadata 重建 tree，從底層一路計算到根節點。比對重建出的 root tree hash，便可檢查是否還原相同的檔案名稱、mode 及內容摘要。

如果使用者指定固定 commit，且其所需的資料已在快取，原廠設計可不再向 Git 伺服器索取 packfile。若指定分支或 tag，就仍需查詢其目前所指的 commit，避免使用過期版本。一般鏡像維護一個 Git repository；SourceFS 將物件內容與工作區建構分離。

內容摘要可檢查一致性，但它本身不會證明這個 commit 經過審核，也不表示任何租戶都能讀取該物件。快取服務仍需要繼承來源 repository 的權限、正確處理撤銷的存取，並確保使用者請求的是預期 commit。

## 如何比較實際效能

原廠以 Android Open Source Project checkout 為例，報告下載加速 26 倍、網路傳輸減少 99.9%，本機空間從 120 GB 降至 307 MB。這是廠商測量結果，並非所有 repository 或完整建置時間的保證。

假設有 50 個短命 CI Worker 同時檢查同一 commit。若多數 Worker 只讀少量 TypeScript 檔，按需取得內容應能減少網路傳輸；若每個工作都對整個 repository 執行 `rg`、索引器或全量編譯，快取命中率與第一批讀取成本會變得重要。實際讀取比例需要根據工作類型量測。

我會從同一 commit、同一台 Runner 規格的三組比較開始：

- 普通 shallow clone。
- Blobless partial clone 搭配現行 checkout 流程。
- SourceFS 或其他虛擬工作區原型，分別記錄冷快取與暖快取。

測量 checkout 完成、第一次讀取指定檔案、全庫搜尋、依賴安裝與建置各階段耗時，同時記錄網路傳輸、磁碟實際占用和失敗率。斷網或快取服務故障時，也應驗證工作區是否能辨識缺少資料並明確停止。別讓看起來已存在的占位檔，被誤認為可以離線使用的完整內容。

這裡的實驗只提供設計，未執行 SourceFS 或重現原廠效能結果。可先回顧[既有 Git clone 最佳化案例](/blog/pinterest-git-clone-optimization-commit-graph/)；對小型 repository，使用現有 shallow clone、現成 CI 快取或本機 worktree 可能就已足夠。

## 下一步

選一個 Assets 很大的 repository，先量測 checkout 和實際建置各花多少時間。如果主要等待成本出現在首次讀取檔案與安裝依賴，改良 Git 伺服器並不一定是最有效的投資。等同一工作負載的冷暖快取資料齊全，再決定是否導入額外的檔案系統服務。
