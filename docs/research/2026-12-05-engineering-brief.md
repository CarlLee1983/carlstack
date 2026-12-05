# 2026-12-05 工程快報查核

採台灣時間 12/04 10:00 至 12/05 10:00 的公開可核實更新。美國來源區分當地日期與 UTC。

- PingIDM：供應商 CNA [80325](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/80xxx/CVE-2026-80325.json)、[80326](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/80xxx/CVE-2026-80326.json) 的版本、評分及 CISA ADP 的 12/04 KEV 更新為依據。[公開版本說明](https://docs.pingidentity.com/pingidm/8.1/release-notes/changed-functionality.html)確認沿用 access.json 的設定差異。[原廠支援公告](https://support.pingidentity.com/s/article/PingIDM-SECADV202607)的公開讀取未取得全文，不以摘要補作修補矩陣。未重現漏洞。
- Azure APIM：[CNA 與 CISA ADP](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/139xxx/CVE-2026-139934.json)、[加拿大網路安全中心](https://www.cyber.gc.ca/en/alerts-advisories/microsoft-security-advisory-av26-1232)、[Microsoft 憑證輪替指南](https://techcommunity.microsoft.com/blog/integrationsonazureblog/rotating-credentials-in-azure-api-management/4575478)。CVE 已入 KEV，不從通用輪替文章推定租戶、憑證或出事日期；沒有租戶實測。
- ShadowCloud：[TWCERT/CC 12/04 公告](https://www.twcert.org.tw/tw/cp-104-11514-17781-1.html)。初次揭露 11/17、此次進展是國內疑似組織獲通知；沒有公開就其資料外流作確認。
- Agents SDK：[alpha.4 版本說明](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.4)、[固定 tag 的模式測試](https://github.com/openai/openai-agents-python/blob/v1.0.0-alpha.4/native/codex/tests/test_model_controls.py#L51-L81)、[替身測試](https://github.com/openai/openai-agents-python/blob/v1.0.0-alpha.4/native/codex/tests/test_testing.py)。僅描述 Codex-backed Python alpha 行為，未實跑上游測試或模型。
- [數發部語料庫原文](https://moda.gov.tw/press/press-releases/21730)與[使用範圍例](https://taic.moda.gov.tw/datasets/75079eb1-df86-4f6d-a3d4-3bb1e8b85754)。規模與授權是不同問題，未做語料下載或評測。
- 台積電[亞利桑那原文](https://pr.tsmc.com/chinese/news/3358)；熊本[公司協議](https://pr.tsmc.com/chinese/news/3333)及[中央社報導](https://www.cna.com.tw/news/afe/202612040198.aspx)。未取得經濟部核准文件，核准歸因中央社；南北廠區路線圖不指派到第五廠。
- X 搜尋公開頁未取得內容。HN 與 GitHub Trending 為線索，不以社群排序證明事實。GitHub Advisory Database 已查；CISA 頁面未直接讀取，採 CVE Project 中 CISA ADP 的具名紀錄。
