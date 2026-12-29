# Ansible Galaxy 事件來源紀錄

- 查核 2026-12-29 Asia/Taipei。Ansible Community 官方討論 #47041 首篇於 12/28 14:20 UTC 更新；實際讀取公開論壇 JSON 完整首篇，站台下線、憑證輪替、Galaxy session invalidation，調查持續。https://forum.ansible.com/t/galaxy-ansible-com-currently-down/47041
- Lava 12/28 原文 https://lava.security/blog/ansible-galaxy-compromise ：12/26 發現與通報，研究方建議 12/7 起盤點直接、鏡像、快取的 collections。尚未公開漏洞技術細節、特定受污染套件或復站日期；不將 AI 推測當事實。
- 安裝判據 https://docs.ansible.com/projects/ansible/latest/collections_guide/collections_installing.html ：固定版本與簽章、tarball/Git 不走同一簽章驗證路徑。原有可信 digest 驗收須獨立於受調查來源。
- main f2ffefdf4570341f987ae77fc97f11ca2d607a58 搜尋 Ansible Galaxy、原始 URL 與名稱，無相同文章；對照近作 Adoptium，但 Collection 實際執行脈絡不同。未接觸實際受影響環境。
- 封面原創 imagegen，工業倉庫檢查台，和 Adoptium 近作紙箱攝影差異化。

- 封面 1536×1024 WebP，已目視全圖與中央 4:3 卡片裁切，無品牌文字。

- 本地以無害 fixture 測試 GNU sha256sum 校驗，原檔通過，追加內容後非零結束；非 Galaxy 套件或漏洞實測。
