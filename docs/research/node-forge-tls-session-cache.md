# node-forge TLS 憑證驗證與 Session Cache

- 12/27 維護者兩則公告：https://github.com/digitalbazaar/forge/security/advisories/GHSA-wh4r-fjr5-fj52 與 https://github.com/digitalbazaar/forge/security/advisories/GHSA-7v6x-962f-pq9p，資料庫更新 12/30，CVE-2026-161284/161286、CVSS 3.1 7.4。<=1.4.5、1.4.6 修補；跨 host 特定 cache 與同步 transport 回呼的不同影響及暫時措施按公告。
- https://github.com/digitalbazaar/forge/releases/tag/v1.4.6 12/27 tag。維護者測試不視為本站實測；沒有重現漏洞或線上測試，無確認已遭利用證據。
- 基準 65f6c07d5b80e27d941fa88f1399753441b3b76a 查 GHSA/CVE、node-forge/TLS cache；既有 TLS 信任鏈文章偏向診斷，本篇專注 session scope 與失敗時的驗收。現代網路協定與 API 平台架構 #44。

- 代表圖由正式 imagegen 原創產生，1536×1024 WebP。已目視全尺寸與 4:3 中央卡片裁切，主體可辨、無文字或品牌標誌。
