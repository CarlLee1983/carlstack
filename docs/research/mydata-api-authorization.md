# MyData 事件與跨系統授權查核

- 數發部 2026-12-29 公告，12/30 更新：https://moda.gov.tw/press/press-releases/21940 。全文已讀。12/16 16:20 發現異常、1 小時內第 3 級通報；458,986 戶可能被讀取或下載，非個人數、非全部確認外洩。分母更新為約 994 萬戶，正文不寫比例，避免沿用早期數字。官方研判 AI 工具及驗證繞過、跨 API 取用資料，未直接駭入兩資料系統。具體漏洞、工具與實際下載筆數未公開。
- 12/30 10:00 查詢服務與不以簡訊、Email、通訊軟體通知均依公告，未操作查詢或私人資料。
- OWASP API1 與 API6 參考：https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/ 、https://owasp.org/API-Security/editions/2023/en/0xa6-unrestricted-access-to-sensitive-business-flows/ 。工程建議及數字皆虛構，無真實系統測試，不定性為已公開的具體 CVE。
- main 32433269011dedb7582cf464aaff9e8115370705，搜尋 MyData、21940、458,986、原始來源、主題無重複。系列既有 41，新增 42；與 OWASP 通用篇區分為跨系統具體授權及異常讀取。

- 封面為本次原創 imagegen，1536×1024 WebP，目視全圖與 4:3 卡片裁切，無品牌字樣。
