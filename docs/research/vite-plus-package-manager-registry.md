# Vite+ 套件管理器的下載來源與快取安全

- 12/24 維護者公告 https://github.com/voidzero-dev/vite-plus/security/advisories/GHSA-wjh6-3hx9-jchm，12/30 GitHub Advisory Database 登錄（https://github.com/advisories/GHSA-wjh6-3hx9-jchm）。CVE-2026-162118，CVSS 3.1 7.0；0.1.0 至 1.11.1，1.12.0 修補；已安裝 CLI、透過 npm 啟動時 registry 經環境轉交、未快取及無獨立 integrity pin 的條件。
- 12/18 相關公告 https://github.com/voidzero-dev/vite-plus/security/advisories/GHSA-9hp4-wvx6-pwcw；1.11.1 不直接讀 project npmrc，1.12.0 執行工具下載時忽略 npm registry 環境變數，保留 VP_PM_REGISTRY 或 user/global npm config。正式 release https://github.com/voidzero-dev/vite-plus/releases/tag/v1.12.0。
- 基準 65f6c07d5b80e27d941fa88f1399753441b3b76a：搜尋 URL、GHSA、CVE、Vite+ 無同主題，Vite 開發伺服器為不同機制、mise 文章為信任配置。本文獨立篇，沒有重寫既有主題。不執行漏洞，不宣稱已遭利用，驗收為建議。

- 代表圖由正式 imagegen 原創產生，1536×1024 WebP。已目視全尺寸與 4:3 中央卡片裁切，主體可辨、無文字或品牌標誌。
