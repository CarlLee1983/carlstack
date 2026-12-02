---
title: "npm tar 修補與間接依賴驗收"
description: "用兩份 tar 同時安裝的小專案，說明為何只升直接依賴不夠，以及怎麼從正式解壓入口確認實際載入的版本。"
publishDate: 2026-12-02T10:14:56+08:00
draft: false
featured: false
tags: [資安, npm, 供應鏈安全]
repositoryUrl: https://github.com/isaacs/node-tar
cover: ../../assets/covers/npm-tar-transitive-upgrade.webp
coverAlt: "打開的牛皮紙箱裡放著兩個小紙盒，綠色檢查燈照亮箱內。"
---

12 月 2 日台灣時間上午，GitHub Advisory Database 發布一批 npm `tar` 套件的安全公告。其中 [CVE-2026-140238](https://github.com/advisories/GHSA-mpg7-vg3p-wc3m) 標示受影響範圍為 `<8.0.0`，[CVE-2026-140240](https://github.com/advisories/GHSA-7c32-79xj-j3jp) 則影響 `<8.0.2`。前者可能造成檔案遭覆寫，後者可能耗盡 CPU 或記憶體。兩則公告均列為 High，沒有在這些來源確認在野利用。要同時修掉這兩項，`8.0.0` 不夠；[上游 8.0.2](https://github.com/isaacs/node-tar/releases/tag/v8.0.2)是後一項列出的最低修補版。

如果應用程式和某個匯入模組都使用 `tar`，前端清單或根目錄的 `package.json` 只會告訴你其中一份。修補工單應跟著處理壓縮檔的 worker、CLI 或服務，確認它實際載入的套件。

## 根目錄升到 8.0.2，匯入模組仍可能用舊版

下面是一個獨立測試目錄。根套件固定依賴 `tar@8.0.2`，本地的 `unpacker` 則固定依賴 `tar@7.5.24`。目錄的兩份 `package.json` 如下：

```json
{
  "name": "package-inventory-demo",
  "version": "1.0.0",
  "private": true,
  "dependencies": {
    "tar": "8.0.2",
    "unpacker": "file:./unpacker"
  }
}
```

```json
{
  "name": "unpacker",
  "version": "1.0.0",
  "private": true,
  "dependencies": {
    "tar": "7.5.24"
  }
}
```

在測試目錄用 `npm install --ignore-scripts --no-audit --no-fund` 建立鎖檔，再用 `npm ci --ignore-scripts --no-audit --no-fund` 重裝。執行 [`npm ls tar --all`](https://docs.npmjs.com/cli/v11/commands/npm-ls) 可看到兩條依賴路徑。要確認實際載入版本，再用 Node 的 [`createRequire`](https://nodejs.org/api/module.html#modulecreaterequirefilename) 從兩個位置各查一次：

```javascript
const { createRequire } = require("node:module");
const direct = require("tar/package.json").version;
const fromUnpacker = createRequire(require.resolve("unpacker/package.json"));
const indirect = fromUnpacker("tar/package.json").version;
console.log({ direct, indirect });
```

在 Linux、Node 24.22.3、npm 11.19.1 執行，這組測試回傳 `direct: "8.0.2"`、`indirect: "7.5.24"`。後者達到[另一筆公告](https://github.com/advisories/GHSA-ph3c-p786-j4rp)的修補門檻，仍落在 CVE-2026-140240 的受影響範圍。測試沒有讓舊版本處理任何外來壓縮檔。

## 先升依賴的上游，再驗收正式執行環境

正式專案若由間接依賴帶入舊版，先找導入它的套件是否已有相容版本。[`tar@8.0.2` 的發行 metadata](https://registry.npmjs.org/tar/8.0.2)要求 Node `>=22`；仍在 Node 20 的解壓服務需要一起規劃執行環境升級，不能只用 override 改版號。若短期無法升版，把接受外部壓縮檔的入口暫時關掉，或改讓檔案進入已修補的處理環境。

更新後用鎖檔重建部署產物。從實際會呼叫解壓的套件位置確認版本，再跑正常檔案的匯入。測試用一個自己建立的文字檔，驗證經 8.0.2 非同步 API 以絕對路徑打包及解開後的檔案內容一致。這只能證明該正常流程可用；真實服務還要測主要接受格式、錯誤回傳，以及大檔案的時間與資源上限。

**結案條件：正式產物沒有仍可被解壓入口載入的受影響副本，正常匯入也通過。** 先挑一條接受外部壓縮檔的路徑，把鎖檔中的來源套件、正式載入版本及正常匯入結果寫進同一張工單。
