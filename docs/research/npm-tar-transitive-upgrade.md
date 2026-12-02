# npm tar 修補與間接依賴驗收：來源與查核

- 2026-12-02 Asia/Taipei 查 [GitHub Advisory API](https://api.github.com/advisories?ecosystem=npm&affects=tar&published=2026-12-01..2026-12-02&per_page=100)，當次回傳 18 筆該套件的公告。正文只取 [CVE-2026-140240](https://github.com/advisories/GHSA-7c32-79xj-j3jp)、[CVE-2026-140238](https://github.com/advisories/GHSA-mpg7-vg3p-wc3m)及另一個 7.5.24 門檻的[公告](https://github.com/advisories/GHSA-ph3c-p786-j4rp)說明範圍，不把 8.0.2 宣稱為所有未知漏洞的修補。
- [上游 8.0.2](https://github.com/isaacs/node-tar/releases/tag/v8.0.2)及[npm metadata](https://registry.npmjs.org/tar/8.0.2)核對 release 與 Node `>=22`。[`npm ls`](https://docs.npmjs.com/cli/v11/commands/npm-ls)與[Node 模組參考](https://nodejs.org/api/module.html#modulecreaterequirefilename)支持盤點方法。
- 獨立本機小專案：`tar@8.0.2` 與本地 `unpacker` 引入的 `tar@7.5.24`。不執行 PoC，不提供觸發資料，不對外部站點測試。
- 來源 URL、package、CVE、GHSA 在正文、研究和佇列無同題。此篇不拆成系列。

- 實跑 Node 24.22.3、npm 11.19.1。鎖定重裝與 npm ls 顯示兩份版本，createRequire 從兩個位置分別取得 8.0.2／7.5.24。8.0.2 使用非同步打包／解包與絕對路徑，單一自建文字檔以 cmp 比對一致；初次用相對路徑的同步版未通過，正文未把它列為驗證成功。
- 封面為 1280 × 720 原創 WebP（125,148 bytes），全幅與 320 × 240 置中裁切均已目視。
