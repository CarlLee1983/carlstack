# NIST 後量子密碼遷移時程與系統盤點

- https://csrc.nist.gov/projects/crypto-transitions 12/30 更新；https://csrc.nist.gov/Projects/crypto-transitions/news 12/30 明確發布加速遷移時程，頁面宣告取代 SP 800-131A、IR 8547 的先前時程。
- https://csrc.nist.gov/projects/crypto-transitions/timelines 逐列查核 ECDSA、EdDSA、ECDH、ECMQV；小於 384 位曲線 deprecated、2027 年底後獨立新簽章/建立金鑰 disallowed，驗證與重新計算有 legacy use；註解有 dual signature、composite/hybrid 條件。2028 年底後其他傳統公鑰演算法逐步 deprecated，2032 年底後一般 disallowed，保留個別列差異。FIPS 203/204/205 用途依 NIST 頁面。非全球法律、非當下產品支援清單。
- 基準 65f6c07d5b80e27d941fa88f1399753441b3b76a 搜尋原網址、PQC/後量子；OpenSSH keygen 既有文章焦點為工具預設，本文為日期與用例盤點。現代網路協定與 API 平台架構 #43。15 分鐘為教學假設，未跑實際遷移或效能測試。

- 代表圖由正式 imagegen 原創產生，1536×1024 WebP。已目視全尺寸與 4:3 中央卡片裁切，主體可辨、無文字或品牌標誌。
