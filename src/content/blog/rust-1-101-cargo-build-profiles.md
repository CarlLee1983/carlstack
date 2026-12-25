---
title: "Rust 1.101 的 Cargo 編譯設定"
description: "Rust 1.101 新增預設 build profile、trim-paths，並調整 Git 依賴的下載方式。說明這些改動對本機開發、CI、除錯與可重現建置的影響。"
publishDate: 2026-12-25T10:02:31+08:00
draft: false
featured: false
tags: [開發工具, 軟體品質]
cover: ../../assets/covers/rust-1-101-cargo-build-profiles.webp
coverAlt: "金屬工具盤、量測器具與工作圖，象徵編譯設定的選擇與建置結果的核對。"
---

[Rust 1.101.0](https://blog.rust-lang.org/2026/12/24/Rust-1.101.0/) 於 2026 年 12 月 24 日發布。除了新的標準函式庫 API，Cargo 有三項會影響日常建置的改動：可設定預設編譯 profile、可修整產物中的路徑，以及下載 Git 依賴時優先使用 Git 命令列工具。

對維護 CLI 或服務端程式的團隊來說，這些設定有助於讓開發、測試和發布使用明確的編譯條件。以下以官方公告與 Cargo 文件整理升級策略；未在 Rust 1.101 執行建置或比較效能，範例是待驗證的配置。

## 預設的編譯 profile

Cargo 的 profile 決定最佳化等級、除錯資訊等建置參數。以往開發者可能習慣直接執行 `cargo build`，CI 則明確傳入 `--release` 或特別定義的 profile。同一個 workspace 中，命令參數未指定一致時，很容易拿不同條件下的結果比較速度。

Rust 1.101 的發布公告介紹了 `build.profile`（目前 Cargo 設定文件標註從 1.100 起會採用此設定），可以指定大部分建置命令預設使用的 profile。另有 `install.profile`，獨立控制 `cargo install`。Rust 團隊也在探索減少開發用 profile 的編譯時間，官方建議需要完整除錯能力的團隊將預設設為 `debug`，以免未來 dev profile 的變化影響除錯。

例如一個需要頻繁使用 debugger 的專案，可以在 `.cargo/config.toml` 使用：

```toml
[build]
profile = "debug"
```

這不需要把發布版也改成 debug。CI 的正式建置仍可傳入明確的 `--release`，將測試及發布條件記錄在流程中。詳細設定見 [Cargo Configuration](https://doc.rust-lang.org/stable/cargo/reference/config.html#buildprofile)。

## trim-paths 與建置產物

本機或 CI 編譯時的絕對路徑可能存在於物件檔、執行檔或除錯資訊中。同一份原始碼被放在兩個不同的目錄，即使工具鏈相同，產物也可能因此出現差異。這些路徑有時還包括使用者名稱或內部 workspace 名稱。

Cargo 1.101 穩定支援 `trim-paths`。依 [Cargo profile 文件](https://doc.rust-lang.org/stable/cargo/reference/profiles.html#trim-paths)，可在 `Cargo.toml` 設定 release profile：

```toml
[profile.release]
trim-paths = "object"
```

預設值為 `none`；`object` 針對執行檔與函式庫中的路徑，`all` 還會處理支援的診斷輸出，可能影響編輯器定位。若開啟除錯資訊，Cargo 會產生 `.trim-paths.json` 對照檔，內含原始絕對路徑，宜留在受控的除錯環境，不隨公開產物一起發布。macOS 的 linker 或 dSYM 也可能保留絕對路徑。以有錯誤回報功能的 CLI 為例，可以把發布用產物的路徑修整納入驗收，但仍應保留能夠追查事故所需的符號或原始碼映射。採用 `object` 後不應直接刪除既有 crash symbol 的保存流程。

驗證方式可以拆成兩個工作：

1. 在同一作業系統、工具鏈、target 和 Cargo.lock 下，將相同 commit 放在兩個不同的工作目錄，分別清空建置快取後編譯。比較產物雜湊，並檢查兩個根目錄的絕對路徑是否殘留。
2. 使用同一個故意產生可預期錯誤的測試程式，分別檢查原本與新配置的 backtrace 或除錯定位能力。確認發布後仍能由錯誤位置找到相應原始碼。

即使雜湊仍不同，也先找實際差異的來源，例如連結器輸出、時間資訊或平台 SDK，而非假定 trim-paths 失效。路徑修整只是可重現建置的一個條件。

## Git 依賴下載與 CI

Cargo 現在會優先使用已安裝的 Git CLI 取得 Git 依賴，沒有 Git 時使用內建支援。這會讓 Git 的 SSH 設定及認證機制影響依賴下載。官方也說明，未來版本計畫要求 Git CLI；若新行為在升級時產生問題，可暫時設定 `net.git-fetch-with-cli=false`，再釐清差異。參見 [Cargo 網路設定](https://doc.rust-lang.org/stable/cargo/reference/config.html#netgit-fetch-with-cli)。

假設專案在開發機可使用 SSH agent 拉取私有依賴，CI 卻使用限定範圍的部署金鑰。新行為上線前應在乾淨的 CI 環境驗證依賴下載，不應為了解決認證錯誤而把開發者的完整 SSH 憑證放進 Runner。對依賴的 commit 鎖定與最低權限也維持原設定。

## 函式級最佳化與 SyncView

這版另外穩定支援 `#[optimize(size)]`、`#[optimize(speed)]`、`#[optimize(none)]`，在有最佳化的建置中提供函式級提示。官方明確說明提示不保證實際結果，也不會在 `opt-level=0` 生效。採用前應用相同 workload 比較函式的延遲、程式大小與除錯需求。

新的 `std::sync::SyncView` 則能將原本非 Sync 的欄位包裝起來，讓外層結構可在多執行緒共享，同時要求對該欄位的存取遵守獨占借用等型別限制；適用於讀取其他欄位期間不必操作該欄位的情境。若多執行緒本來就需要同時讀寫同一份可變資料，仍要設計對應同步機制。

## 如何安排升級

第一批變更只更新工具鏈，保留 CI 的既有建置命令和 lockfile，驗證私有 Git 依賴及測試。確認可回復後，再分別導入 profile 和 trim-paths。如此遇到建置失敗、產物不同或除錯資訊不足時，可以知道是哪一項改動造成。

延伸閱讀：[Cargo 的依賴更新等待期](/blog/cargo-dependency-cooldown/)。1.100 的等待期控制什麼時候採用新依賴，1.101 的編譯與下載設定則影響已選定依賴如何建置。
