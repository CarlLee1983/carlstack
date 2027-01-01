# 2027-01-01 科技與 AI 快報研究紀錄

查核日期：2027-01-01（Asia/Taipei）。當日先交付快報與 KEV 提醒。基準 main 4d85ae377aba1845402f55a131696624979cc03a。以穩定 ID、主來源 URL、產品與作者名稱查 blog、research、queue，四個主題無直接重複；MoE 延伸既有 Router / local deployment 文章，非再講基本定義。ws 接續現代網路協定 45，Sprite Forge 接續 AI Agent 工程化 144。

- HaloPSA：CISA GitHub 官方 KEV JSON 2026-12-31T16:00:17.7836Z，1883 筆，當日新增 CVE-2026-160777，forensicTriage Yes、due 2027-01-03、ransomware Unknown。原廠原文 https://www.usehalo.com/checking-for-a-halo2shell-exploit（12/28）與官方 NHS https://digital.nhs.uk/cyber-alerts/2026/cc-4931（12/29）已讀全文相關段落。原廠 status incident 直接頁不可讀，不假定 hosted rollout 狀態。無漏洞重現。
- ws：原公告 12/18，NVD 12/29、GitHub Advisory Database review/publication 12/31，https://github.com/advisories/GHSA-8862-65x6-997w 與 https://github.com/advisories/GHSA-25qv-j4h4-x525，8.23.4 release https://github.com/websockets/ws/releases/tag/8.23.4；Node perf_hooks 文件。兩項 CVSS 7.5，分支修補版本一致；停用壓縮只適用 CVE-2026-162250。未重現、未測負載。
- River-1-Base：https://river.ai/river-1-base 12/31 原始技術報告，https://huggingface.co/riverai-org/River-1-Base 模型卡。數據與測試為發行方自述；區分 57.3% MFU（16K）與 97.7% stable 24h goodput、89.7% 全階段。模型卡 254 shards、5.32 TB on disk（主要 BF16），host DRAM 469.3 GB、GPU 1.88 TB packed EP16；16 個 global layers、46 local layers、native max 1,048,576；256K LongBench-v2 與 SWE-bench Verified Func n=232 分別限定比較口徑。license 專有條款，LICENSE 檔未直接讀到，僅確認名稱，不聲稱商用許可。未下載、部署或測模型。
- Agent Sprite Forge：GitHub API release v1.2.2 2026-12-31T19:33:39Z；tag README/LICENSE/CHANGELOG/docs/sprite-sets.md/docs/routes-and-keys.md/docs/maps.md；https://github.com/0x0funky/agent-sprite-forge/releases/tag/v1.2.2 。GitHub Trending 當日第 1，新增 1251 stars。作者 Godot 4.5.1/4.8 場景載入驗證，LDtk editor 尚未開啟。PNG-only 和 encoded video 檢查不同；不安裝第三方技能、不呼叫生成 API。
- 台灣旺旺保 2816，TWSE 官方 JSON https://openapi.twse.com.tw/v1/opendata/t187ap04_L 出表日期 1160101、發言 1151231 152816；公司自述異常存取、攻擊已阻斷，鑑識及主管機關通報中，無重大業務財務影響；外洩未確認。只列快報，非新增技術分析。
- HN 近期熱門討論 https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html（原文 12/29；1/1 查 HN 快照 310 points / 55 comments），非當日新發布，快報清楚標示。Nimony 6.0.0 原文 12/29，不湊篇。Apache ASF 事件 12/8，官方 12/21，12/31 只是再報導；OpenSearch DLS CVE-2026-156607 官方 12/30 12:30 PST（12/31 04:30 Taipei）早於今日 24h 視窗，先保留不刊。X 公開搜尋無法開啟，未聲稱 X 趨勢。

## 封面與內容驗收

以正式 ImageGen 分別製作四張原創 1536 × 1024 封面；構圖依序為實景工單櫃與門禁、藍紅紙雕資料處理槽、陶瓷稀疏矩陣、像素角色與分層森林素材。不是原廠產品畫面或實測截圖。保留本地 WebP 與描述，檢查全尺寸及 16:10、4:3、16:9 卡片裁切。未臨摹品牌或遊戲角色。

本機 dev server 回報啟動，但 127.0.0.1:4321 連線拒絕，系統 Chromium 實體檔及 Playwright 指定 Chromium 不存在；未繞過環境限制。未完成本機實頁預覽，正式部署後另檢查頁面及索引。
