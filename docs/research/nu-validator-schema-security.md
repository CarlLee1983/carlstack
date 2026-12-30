# Nu.Validator 來源紀錄

- 原始 GHSA 2026-12-22：https://github.com/validator/validator/security/advisories/GHSA-h42g-x9f9-rgvr ，CVE-2026-161211 CVSS 3.1 9.8。Maven 和 npm <26.12.22；受影響 Web 與不可信 schema 傳遞，預設 Maven Saxon-HE 的 Java 呼叫受阻但檔案讀取仍有風險；正常 CLI 本身不受這一路徑影響。固定 schema、移除 Schematron/Saxon、代理需同時涵蓋 query 與 POST；公開服務需事件應變。
- 修補標籤 https://github.com/validator/validator/releases/tag/26.12.22 已核對。
- CISA 鏡像 https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json ，2026-12-29T17:48:43.0698Z、catalog 2026.12.29（1874 項），本 CVE 12/29 新增，聯邦期限 2027-01-01、forensicTriage Yes。不宣稱所有主機均遭利用。
- main 32433269011dedb7582cf464aaff9e8115370705 搜尋 GHSA/CVE、Nu.Validator、URL、驗證服務無相同主題。選擇獨立篇，非系列。未實測產品或漏洞。

- 封面為本次原創 imagegen，1536×1024 WebP，目視全圖與 4:3 卡片裁切，無品牌字樣。
