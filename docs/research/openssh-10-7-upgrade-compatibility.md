# OpenSSH 10.7 來源紀錄

- 2026-12-29 Taipei 讀取完整官方版本紀錄 https://www.openssh.org/txt/release-10.7 ，2026-12-28 發布。Portable p1/p2 同內容；前三項安全修補為非預設 proxy mode client UAF、Kerberos 特定組合票證替換、compile-time LDNS DNSSEC 信任。以官方 ANT ID 為識別值，不將所有相關 CVE 當相同問題。
- 版本紀錄 Potentially-incompatible changes 和 Future deprecation notice：ControlPath token、KnownHostsCommand、procfs、forwarded agent、壓縮和傳統協商。現有金鑰預設文已涵蓋 ssh-keygen，本文連結、不重寫原篇。
- main f2ffefdf4570341f987ae77fc97f11ca2d607a58 搜尋 OpenSSH 10.7、release URL、既有 Alpine 與 keygen 文章；此篇聚焦發布後升級相容性。系列 order 41。
- 未安裝新版並實際重現漏洞或升級。原創 imagegen 深藍版畫金屬連線。

- 封面 1536×1024 WebP，已目視全圖與中央 4:3 卡片裁切，無品牌文字。
