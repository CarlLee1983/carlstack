# 2026-12-04 工程快報：來源與驗收

採 2026-12-03 10:00 至 12-04 10:00（Asia/Taipei）為摘要窗口。以公告日期無足夠精度者不補造時分。三篇工程分析，第三篇是摘要後核實的時效補充。當日 Addy Osmani 指定文章是另一項工作，不計入本批。

- OpenAI Health alerts：https://developers.openai.com/api/docs/changelog#december-2026 （12/3 公告）；https://developers.openai.com/api/docs/guides/health-alerts （實際篩選、分母、門檻、評估、通知存取及恢復）。數字是自行計算的教學假設；未建立規則、發出真實流量或交付通知。
- Rspack 2.3.6：https://github.com/web-infra-dev/rspack/releases/tag/v2.3.6 （由 Release API 核對 12/03 07:43:34 UTC）；https://github.com/web-infra-dev/rspack/pull/17039 （合併 12/03 04:56:43 UTC，說明影響條件、修正、冷暖快取檢查、115 項及另有移除案例）。未跑 Rspack 或重現；本文的假設與檢查程序是工程建議，不是實測。
- 鴻海 12/02 重訊早於窗口；12/03 公視跟進，不把攻擊方說法當成外洩規模。DOMPurify 與 Pion 屬當日 CVE／GitHub 索引資訊，不當成新釋出修補，不另起深度稿。美國參院聽證保留於摘要。CISA 主頁無法讀取，官方鏡像所見更新落後；不引用第三方 KEV 標記作利用證明。不宣稱 X 或 Trending 熱度。
- 基底 main b41863f；以原始 URL、CVE、產品／主題及 PR 編號檢索文章、研究紀錄與佇列。OpenAI 順接既有 AI Agent 工程化與工作流實戰第 128 篇，Rspack 獨立。
- 三篇均不含可執行攻擊示例。只新增本批文章、三張原創封面與查核紀錄。
- 封面均為正式生圖工具生成的原創 1600×900 WebP：Health alerts 是米色直視版畫鈴鐺（155,070 bytes）；Rspack 是低角度藍紫玻璃方塊（84,552 bytes）。完整畫面、16:9 與 4:3 置中卡片已目視，重點未遭裁掉；無商標或未授權圖片。
- Acronis CVE-2026-87887：https://www.cve.org/CVERecord?id=CVE-2026-87887 及 https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/87xxx/CVE-2026-87887.json 。Acronis CNA 12/03 14:18 UTC 公開；查 CISA-ADP 更新（20:58 UTC）有 12/03 KEV 與 Exploitation: active，補足早期鏡像不足。採 CNA 受影響 build、CVSS 7.5 及降版文字，不推論未列版本為推薦目的地。公告頁 web reader 僅見 JS 提示，供應商 CNA 紀錄可讀。無入侵重現、實機更版、還原實測。原創橄欖／琥珀色水粉封面 1600×900 WebP、281,506 bytes；全圖與 4:3 裁切均目視。
