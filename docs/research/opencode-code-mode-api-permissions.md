# OpenCode 2.7 來源紀錄

- 2026-12-29 官方完整 changelog https://opencode.ai/changelog/v2.7.0 。opencode_api 功能旗標移除，舊 setting false 不再生效；webfetch 改 Code Mode；子代理背景任務、persistent 與 compaction 記錄。
- https://github.com/anomalyco/opencode/pull/76688 已合併，啟用條件包含 opencode_api、CodeModeApi.isAvailable 與 localID；wrk_ 不提供。https://github.com/anomalyco/opencode/pull/76081 權限分離。
- https://github.com/anomalyco/opencode/pull/77067 合併；顯式目錄檢查、保存匹配的 allowlisted pattern（星號仍可能匹配斜線）。https://github.com/anomalyco/opencode/pull/77072 合併，Plan agent 預設 deny，可被設定或插件覆寫。維護者測試是自述，未重跑或安裝 OpenCode。
- main 32433269011dedb7582cf464aaff9e8115370705 搜尋原始 URL、PR ID、opencode_api 無重複。mise、Meta Muse、沙盒篇的判斷不同；本篇聚焦 2.7 各能力權限與舊旗標。系列 142→143。

- 封面為本次原創 imagegen，1536×1024 WebP，目視全圖與 4:3 卡片裁切，無品牌字樣。
