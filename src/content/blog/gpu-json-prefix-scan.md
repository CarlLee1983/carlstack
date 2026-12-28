---
title: "GPU 如何平行解析 JSON 字串"
description: "從逸出引號與字串邊界出發，理解有限狀態機、函式組合與 prefix scan，並區分演算法正確性與 GPU 端到端效能。"
publishDate: 2026-12-28T10:00:52+08:00
draft: false
featured: false
tags: [演算法, 效能優化, Rust]
series: 程式設計與演算法基礎
seriesOrder: 5
cover: ../../assets/covers/gpu-json-prefix-scan.webp
coverAlt: "紫藍色背景上，多列透光資料方塊經過樹狀節點匯合，再分流成有序資料帶。"
---

假設要從 `["a,b", 7]` 找出分隔陣列元素的逗號。GPU 可以同時檢查每個 byte，但兩個逗號的字元完全相同。第一個在字串內，第二個才是結構符號。要辨認它們，需要知道前面的引號以及反斜線所造成的逸出狀態。

2026 年 12 月 27 日，[JSON Huang: an algorithm for parsing JSON on GPUs](https://chunkofcoal.com/posts/gpu-json/) 以 Rust GPU 函式庫 pleasant 介紹如何利用平行演算法處理這件事。這是系列第一篇，聚焦字串的定位，作者明確表示完整效能及與 simdjson 的比較將在後續文章提供。

## 三種狀態

一般逐 byte 掃描時，可以用一個變數表示目前處於哪種狀態：

- O：字串外部。
- I：字串內部。
- E：字串內部，前一個反斜線逸出了下一個 byte。

讀到引號時，O 變 I，I 變 O，E 變 I。讀到反斜線時，I 變 E；E 讀取一個 byte 後總是回 I。這能處理字串中的逸出引號，也能處理連續反斜線。這個狀態機只辨認字串邊界，不負責驗證完整 JSON 文法。

若讓每個 GPU 執行緒負責一個 byte，並要求大家等待左邊執行緒提供狀態，處理流程會變成一條依賴鏈，便失去原本的平行優勢。

## 每個 byte 可以先算三種答案

每個 byte 的輸入只有 O、I、E 三種可能。可以在還不知道實際前一個狀態時，為三種情形各算一次。

例如引號的轉換表是 `[I, O, I]`，反斜線的表是 `[O, E, I]`。將兩個相鄰 byte 的轉換表合併時，只要用第一張表的結果去查第二張表，就能得到總共讀完兩個 byte 後的狀態。合併後的表仍只需要三個值。

函式組合具有結合律，可用樹狀方式分組計算。**輸入順序仍必須保留**；結合律容許改變分組，不容許交換反斜線與引號的先後順序。

Prefix scan 可以替每個位置計算前面所有元素的累積結果。這裡累積的元素是轉換函式，而非整數相加。使用 exclusive prefix scan（不包含目前元素），便可得知消耗目前 byte 之前的狀態。最後將每個位置的累積函式套用到初始 O，便能選出在字串之外的結構符號。

## 用 CPU 小範例核對

下面使用 Node.js 表達相同的轉換。此處刻意使用循序組合，以便看清楚順序和初始狀態，沒有使用 GPU。

```js
const assert = require("node:assert/strict");
const O = 0,
  I = 1,
  E = 2;
const id = [O, I, E];
function transition(byte) {
  if (byte === 34) return [I, O, I];
  if (byte === 92) return [O, E, I];
  return [O, I, I];
}
function combine(left, right) {
  return left.map((state) => right[state]);
}
// Serial reference for prefix composition, not a GPU kernel.
function states(bytes) {
  let prefix = id;
  return bytes.map((byte) => {
    const incoming = prefix[O];
    prefix = combine(prefix, transition(byte));
    return incoming;
  });
}
const bytes = [...Buffer.from(JSON.stringify(["a,b", 'x"y', "z\\w", 7]))];
const incomingStates = states(bytes);
const delimiters = bytes
  .map((byte, i) => (byte === 44 && incomingStates[i] === O ? i : -1))
  .filter((i) => i >= 0);
assert.equal(delimiters.length, 3);
```

此範例以 JSON.stringify 產生同時含字串內逗號、逸出引號、反斜線及整數的陣列，預期只有三個陣列分隔逗號。另以引號、反斜線、逗號、一般字元四種類別，產生長度 0 至 6 的所有 5,461 種序列，比較樹狀組合得到的 prefix 狀態與獨立逐 byte 狀態機，結果一致。兩項皆在 Node.js 24.24.0 執行通過；這些序列不一定是合法 JSON，本測試也不代表已驗證完整 parser。

實際 GPU 可用工作群組內的掃描及跨群組的累積方式，把大量 byte 同時映射成轉換表。原文以 Brent–Kung scan 說明：對 n 個元素，總工作量為 `O(n)`、平行深度為 `O(log n)`。實際執行時間仍受工作群組同步、記憶體頻寬及硬體等因素影響。

## 字串邊界只是第一步

找出字串區域後，還得辨認 token、計算巢狀深度、找出容器邊界、建立結果結構，並驗證字串編碼、數字和 token 關係是否符合 JSON 文法。原文把這些工作分成六道步驟，第一篇完成的是第一步的設計說明。

若工作負載是 API 每次接收 1 KB 的 JSON，把資料傳到 GPU、等待運算，再把結果帶回 CPU 可能比解析本身還昂貴。若資料原本就在 GPU，或一次有大量批次紀錄要處理，運算與搬移成本的比例會不同。選型時宜保留現有 CPU parser 作為基準，並以實際工作負載測量。

測試可以分成以下三部分：

- 正確性：使用合法 JSON、逸出字元、深層巢狀、高位元 UTF-8、截斷及不合法的輸入，與可信的 CPU parser 比較輸出或拒絕結果。
- 效能：分別測量資料已在 GPU、資料在 CPU 的兩種情況，包含傳輸、初始化、同步及結果整理；報告吞吐量與延遲，而非只看 kernel 時間。
- 記憶體：記錄輸入大小、暫存結構與輸出峰值，並在不同批次大小下測量。

如果要將它接到現有 API 或匯入資料管線，先做一份輸入大、結構已知的資料集，保留 CPU 解析結果作為對照。確認端到端輸出相同後，再談效能。現階段未實際跑 pleasant 的 GPU 實作或 simdjson 壓測，因此不主張 GPU 比 CPU 更快。

## 來源

- [JSON Huang: Part 1](https://chunkofcoal.com/posts/gpu-json/)，2026-12-27。
- [RFC 8259：The JavaScript Object Notation (JSON) Data Interchange Format](https://www.rfc-editor.org/rfc/rfc8259)。
