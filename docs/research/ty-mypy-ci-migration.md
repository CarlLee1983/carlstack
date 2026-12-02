# 從 mypy 換到 ty 1.0：來源與驗收

- 2026-12-02 Asia/Taipei 查核：[Astral 公告](https://astral.sh/blog/ty-1.0) 與 [1.0.0 發布紀錄](https://github.com/astral-sh/ty/releases/tag/1.0.0) 都標示 2026-12-01。24 倍與 73% 為 Astral 報告的 OpenAI 內部搬遷數字，本文沒有重跑。
- [mypy 外掛 hook](https://mypy.readthedocs.io/en/stable/extending_mypy.html#current-list-of-plugin-hooks) 支援 `get_function_hook` 機制；[ty 設定](https://docs.astral.sh/ty/reference/configuration/) 提供目標 Python、import 搜尋路徑等設定。以本地發行版核實案例，不由單一實驗外推所有框架／外掛的支援狀況。
- Linux、Python 3.12.16、`mypy 2.1.0`（compiled）、`ty 1.0.0`：普通參數錯誤兩者 exit 1；只由 mypy 外掛回報的 `archived` 分別 exit 1 與 0；改成 `Literal` 且不用外掛後，兩者 exit 1，合法 `shipped` 兩者 exit 0。沒有量測速度，沒有執行正式產品或框架。
- 原始 URL、tag、作者與主題查正文、研究及佇列，無同題。站內 TSRS 型別檢查文討論 TypeScript 工具，沒有同一 Python 內容；此篇不納入其他系列。
- 封面方向：高視角薄片與單一不重合標記，薄荷綠、靛藍與淡琥珀。與 Roc 的黑底光學稜鏡及 Orca 的訊號儀器不同。

- 原創封面 1280 × 720 WebP（77,482 bytes），全幅與 320 × 240 居中裁切已目視，交疊處紅色圓形可辨。
