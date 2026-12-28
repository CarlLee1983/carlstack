# JSON 字串平行掃描

- 查核：2026-12-28 Asia/Taipei。
- [JSON Huang Part 1](https://chunkofcoal.com/posts/gpu-json/) 原文 2026-12-27；作者自述尚未提供完整 simdjson 效能比較。Read sections on state machine, transition composition, exclusive prefix scan, and limitations.
- [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259) 是完整 JSON 文法規格。文章只說明第一步字串定位。
- 去重：main ccc9a20dfe8d97fe7e3ab7506b0ba211dfa3624f，原始 URL、JSON Huang、pleasant、GPU JSON、simdjson、prefix scan，未有相同題材；程式設計與演算法基礎系列 5。
- Node 24.24.0 CPU 實驗：正式文章 JS 片段執行成功，逸出引號、反斜線及字串內逗號的陣列只有三個外部逗號。另以 4 種字元類別和長度 0 至 6 的 5,461 個序列，比對獨立逐 byte 掃描及保持順序的樹狀函式組合，全部一致。這不驗證完整 JSON，也未執行 GPU pleasant、simdjson 效能比較或硬體測試。
- 封面：原創 imagegen，深藍紫抽象資料流及樹狀節點；1536×864 WebP，全圖及中央 4:3 卡片裁切目視核對。
