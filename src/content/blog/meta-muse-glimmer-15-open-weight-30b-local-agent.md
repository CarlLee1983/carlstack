---
title: "Meta 釋出 Muse Glimmer 1.5 開源權重，29.6B 多模態模型主打單張消費級 GPU 跑本機 agent"
description: "Meta 12 月 18 日以 Apache 2.0 釋出 Muse Glimmer 1.5 權重：約 29.6B 參數 dense 多模態、1M+ tokens context，附開源本機推論引擎 muse-inference 與 INT4、NVFP4 兩種 4-bit 量化。Meta 自行報告的分數在 27 列對照中 22 列最佳，但 output tokens 用量約為 1.0 的 2.5 倍，AA-Omniscience 為負分。本機部署的記憶體算術、benchmark 判讀與開源權重的安全取捨一次算清。"
publishDate: 2026-12-20T09:12:15+08:00
draft: false
featured: false
tags: [AI 模型, 開源權重, 本機推論]
cover: ../../assets/covers/meta-muse-glimmer-15-open-weight-30b-local-agent.svg
coverAlt: "深色幾何封面圖，標示 Muse Glimmer 1.5、29.6B 參數、Apache 2.0 開源權重與 1M context，記憶體數字示意 INT4 權重加 1M KV cache 約 22.1 GiB、可塞進 32GB RAM。"
---

## Meta 12 月 18 日釋出了什麼：29.6B dense 多模態權重加本機推論引擎

Meta 在 12 月 18 日釋出 Muse Glimmer 1.5，以 Apache 2.0 授權把開源權重放上 Hugging Face，同時附上開源的本機推論引擎 muse-inference（次級來源整理，引用 Meta blog 與 model card：[On The Wire：Meta releases Muse Glimmer 1.5](https://onthewire.ai/article/meta-releases-muse-glimmer-1-5-a-30b-open-weights-model-it-says-runs-on-a-single)，查核日期 2026-12-20）。模型約 29.6B 參數，dense 架構，多模態，內含約 1.8B 的 vision encoder，與 Glimmer 1.0 同架構。Meta 的定位說法是：這是單張消費級 GPU 或 Mac 上，agentic 與 coding 表現最佳的同級模型。這句話是廠商主張，成立與否取決於後面那張自行報告的對照表，判讀方式在 benchmark 段落拆開看。

釋出的檔案不只有一份權重。除了 BF16 全精度版本，還有兩種 4-bit 量化版本（INT4 與 NVFP4），以及 DFlash-2 drafter heads，用於 speculative decoding 加速生成。這個組合本身說明了目標場景：權重、量化格式、推論引擎、加速用的 drafter 一次給齊，預設使用者要在自己的機器上把模型跑起來，而不是呼叫雲端 endpoint。事實上 Meta 不在自家 API 提供這個模型，想用 Glimmer 1.5 就只有自行部署一條路，這一點對後面的取捨判讀很關鍵：沒有「先用 API 試、之後再搬本機」的漸進路徑，評估成本從第一天就是本機部署成本。

輸入與輸出規格如下：

- 輸入支援 text、image、video，輸出只有 text，不支援 audio。
- Context 長度 1M+ tokens。
- 知識截止日期 2026-02-28。

1M context 放在 30B 級本機模型上是這次釋出最醒目的數字，但 context 能開多長與記憶體塞不塞得下是兩回事。下一段把帳算完，才知道 1M 在什麼硬體上是真的能用、什麼硬體上只是規格表數字。

## 記憶體算術：BF16 約 59GB，4-bit 量化加 KV cache 才是本機部署的實際數字

先算全精度。29.6B 參數以 BF16（每參數 2 bytes）存放，權重本身約 59GB（推算：29.6 × 2 = 59.2，未含任何 runtime 開銷）。單張消費級 GPU 的 VRAM 普遍在 16–32GB 級距，59GB 權重連載入都做不到，更不用說 KV cache。所以 BF16 版本的用途是 fine-tuning、量化來源或多卡部署，對「單張消費級 GPU 跑 agent」的訴求而言，真正的主角是兩種 4-bit 量化。

Meta 公布的表格給了可直接核對的數字（同上次級來源整理 Meta 表格）：在 4-bit KV cache 量化下，32GB RAM 可以跑滿 1M context；權重加 1M context 的 KV cache 合計，INT4 約 22.1 GiB、NVFP4 約 21.8 GiB，而且這個數字不含 2.5–3.5 GiB 的 runtime buffers。把 buffers 加回去，實際佔用約 24.3–25.6 GiB。這條算術決定了三種硬體情境：

- 32GB RAM 的機器（例如大記憶體 Mac 或系統記憶體充足的主機）：權重、1M KV cache、runtime buffers 合計約 25 GiB 上下，留給作業系統與 agent 工具鏈的餘裕約 6–7GB，1M context 可行，但同時跑其他吃記憶體的服務要小心。
- 24 GiB GPU：Meta 的說法是可跑 512K context，或把 vision encoder offload 到 CPU 後跑 1M。換句話說 24 GiB 卡上 1M 不是預設值，是要付出 offload 代價的選項；vision encoder 約 1.8B 參數，搬到 CPU 後，處理 image/video 輸入時的延遲會落在 CPU 路徑上，純文字 agent 任務則不受影響（推論）。
- 16GB 級距的卡或筆電：權重本身 4-bit 約 15GB 上下（推算：29.6B × 0.5 byte ≈ 14.8GB），KV cache 與 buffers 無處安放，除非大幅縮短 context 或把部分層 offload 到系統記憶體，速度代價通常讓 agent 迴圈變得難以忍受。這一級距不在 Meta 的訴求範圍內。

KV cache 量化到 4-bit 是這組數字成立的前提。1M tokens 的 KV cache 若不量化，以 30B 級模型的層數與 hidden size 推算會是數十 GiB 等級（推論，未取得官方未量化數字），4-bit 量化把這塊壓到可以與權重共存於 32GB。代價是長 context 下的檢索精度可能受 KV 量化影響，Meta 公布的是整體 benchmark 的量化損失，長文件 needle 類任務的退化幅度沒有單獨數字，這是導入驗證時要自己測的項目。

量化精度損失方面，Meta 報告 NVFP4 平均損失 1.3%、INT4 平均損失 2.0%，是 16 個 benchmark 的平均值。兩個判讀重點：第一，這是平均，單一任務的損失可能高於或低於這個數，coding agent 這種對輸出格式與長程一致性敏感的任務，2% 的平均損失落在關鍵步驟上會被 agent 迴圈放大（推論）。第二，NVFP4 損失較小，但格式支援取決於硬體與推論引擎，muse-inference 之外若改用其他引擎，要先確認 NVFP4 路徑是否完整支援；INT4 的相容性通常較廣。選哪個量化版本，先看自己的硬體與引擎，再看那 0.7 個百分點的差距。

## Benchmark 判讀：27 列中 22 列最佳是 Meta 自行報告，且用最高 reasoning 設定

先講證據等級。以下分數全部是 Meta 自行報告，經次級來源整理（[LLMsRanked：Muse Glimmer 1.5 launch](https://llmsranked.com/news/muse-glimmer-1-5-launch/) 與前引 On The Wire 整理，查核日期 2026-12-20），不是第三方獨立複測。對照組是 Glimmer 1.0、Inkling 2 Mini、Qwen 3.8-27B、Qwen4-35B-A3B，27 列對照中 Glimmer 1.5 有 22 列最佳。代表性數字：

- Artificial Analysis Intelligence Index v5.0.2：34，對照組依序為 6、20、20、25。
- DeepSWE v1.1：74.1，對照組為 4.4、48.2、49.1、63.0。
- Terminal-Bench 4.1：34.9，對照組為 0.5、5.6、5.6、21.2。

DeepSWE 與 Terminal-Bench 的差距幅度很大，這正是 Meta 主打 agentic 與 coding 的依據。判讀時要扣掉兩個因素。第一，分數是在最高 reasoning 設定下取得。Reasoning 設定拉高通常代表生成更多思考 token，分數與成本一起上升；對照組是否在同等設定下測，次級來源未完整交代，跨模型比較要保留這個不確定性。第二，成本面在同一張表裡就有警訊：Glimmer 1.5 的 output tokens/task 為 66.2K，Glimmer 1.0 只有 26.1K，約 2.5 倍。換句話說，1.5 的分數有一部分是用生成量買來的。在本機部署場景，這直接換算成牆鐘時間：單張消費級 GPU 的生成速度有限，每個任務多生成 40K tokens，agent 迴圈的等待時間按比例拉長。雲端 API 上 token 是錢，本機上 token 是時間，兩邊都要算，只是貨幣不同。

落後項目同樣要看。除了 output tokens 用量，Glimmer 1.5 在 ScreenSpot Pro 落後對照組，AA-Omniscience v1.1 為 -5.9，而 Qwen4-35B-A3B 為 2.0。AA-Omniscience 這類指標衡量模型在不知道答案時是否承認不知道、以及答錯的懲罰，負分代表答錯與亂答的扣分超過答對的得分（指標定義屬一般判讀，確切計分以 Artificial Analysis 文件為準）。對 agent 部署而言，這個負分比總分排名更值得注意：agent 在迴圈中會把模型輸出當成事實繼續往下執行，一個傾向自信答錯的模型，錯誤會被工具呼叫放大成實際動作。把 Glimmer 1.5 接上能寫檔、能跑指令的 agent 框架時，驗證層（測試、lint、人工確認不可逆動作）不是選配，是對這個分數的直接回應。

早期使用者回報速度與品質不一，次級來源整理了 Hacker News 討論，屬個別經驗，硬體、量化版本、推論引擎設定都不同，無法互相比較。這類回報的用途是提醒變異存在，不是判定模型好壞；自己的機器上跑自己的任務，數字才算數。

## 與雲端 API 模型的取捨：資料不出機換來的是維護成本與速度上限

本機部署 Glimmer 1.5 與呼叫雲端 API 模型，取捨落在四個具體面向上。

資料邊界是最硬的理由。程式碼庫、內部文件、客戶資料進到本機模型後不離開機器，不需要評估第三方 API 的資料保留政策，離線環境也能跑。對受管制產業或有客戶合約限制的團隊，這一點單獨成立就足以決定架構。

延遲與吞吐是反過來的帳。本機單卡的生成速度有物理上限，加上前面算的 66.2K output tokens/task，複雜 coding 任務的單次迴圈可能以分鐘計；雲端 API 用資料中心級硬體與批次推論，速度與並行數都不是單卡能比。需要多人同時使用、或任務量大到要排隊時，本機方案的單位成本優勢會被等待時間吃掉。

維護成本常被低估。權重更新、量化版本選擇、muse-inference 或其他引擎的版本相容、驅動與 CUDA/MLX 環境、context 與 KV cache 參數調校，都是自己團隊的事。Meta 不提供 API 意味著沒有官方託管的退路，引擎出問題時能找的只有社群與自己。Apache 2.0 授權則把另一邊的風險拿掉：商用、修改、再散布都允許，不必擔心授權條款中途變更影響已部署版本。

能力上限要誠實看待。30B 級模型與前沿雲端模型不在同一個能力帶，Meta 的對照表比的是同級開源權重模型，不是雲端旗艦。合理的分工是推論性質的（推論）：把量大、敏感、可驗證的任務（程式碼初稿、文件整理、log 分析、測試生成）放本機，把需要最強推理且資料可外送的任務留給雲端，兩邊用同一套 agent 框架切換，而不是二選一。

## 開源權重的安全面：拒絕率數字寫在 model card，fine-tune 可以把拒絕拿掉

安全評估同樣來自 model card 自行報告。內部 cyber benchmark 上，模型拒絕 98.3% 的 jailbreak 嘗試，三個公開 benchmark 為 95.8%；SecureBio BioTIER 拒絕率 98.0%。Chem/bio 方面，未緩解評估不能排除高風險，殘餘風險評估為 moderate 或更低。這組數字的判讀方式：拒絕率是對特定測試集的量測，不是保證；98.3% 意味著在該測試集上約每 60 次嘗試有 1 次未被拒絕，部署在對外服務上時，這個殘餘率要乘上實際流量看。

更重要的是 model card 明寫的兩句話：safeguards 可經 fine-tuning 削弱或移除，評估結果不適用於修改版。這是開源權重的結構性事實，不是 Glimmer 1.5 獨有。釋出一天內，Hugging Face 上已有 188 個名稱含 Muse-Glimmer-1.5 的 repo，其中 35 個名稱含 Uncensored 或 abliterated（次級來源 12 月 19 日觀察）。對部署者的實際含義有兩層：

- 供應鏈驗證變成必修課。下載權重時認明 Meta 官方 repo，核對檔案雜湊，不要從名稱相似的第三方 repo 抓量化版就上線；第三方量化與 fine-tune 版本的行為與安全特性都未經 Meta 評估，名稱裡的 Uncensored 已表明拒絕機制被動過。
- 內部部署的安全邊界要自己畫。模型跑在本機、接上 agent 工具後，風險從「模型會不會拒絕」轉移到「agent 能執行什麼」：檔案系統權限、網路出口、指令執行沙箱。拒絕率再高，也擋不住一個被 prompt injection 操控、且握有寫入權限的 agent。工具層的最小權限與不可逆動作確認，是開源權重部署的標準配備。

## 導入驗證步驟與停止規則：先用自己的任務集測，再談取代雲端

把 Glimmer 1.5 放進實際工作流之前，驗證順序建議如下，每一步都有明確的停止條件：

- 先確認硬體帳：目標機器記憶體或 VRAM 對照前面的算術，32GB RAM 跑 1M、24 GiB GPU 跑 512K 或 offload vision encoder 跑 1M。硬體不達標就先縮 context 預期，不要用 offload 硬撐後再怪模型慢。
- 用自己的任務集測，不要用公開 benchmark 代替。挑 20–30 個真實任務（修 bug、寫測試、文件問答、長文件檢索），記錄成功率、每任務 output tokens 與牆鐘時間，與現行雲端方案同題對照。Meta 的 66.2K tokens/task 是警示燈，自己的任務上若生成量與時間不可接受，分數再高也停。
- 量化版精度要單獨驗證。INT4 與 NVFP4 各跑一輪任務集，比較成功率差異是否落在可接受範圍；長 context 任務另外測 KV cache 4-bit 量化下的檢索正確率。平均損失 1.3% 與 2.0% 是 Meta 的數字，自己的任務分布不同，結論可能不同。
- 安全面驗證：確認權重來源為官方 repo 並核對雜湊；agent 工具權限收斂到最小集合；不可逆動作（刪除、部署、對外發送）保留人工確認。AA-Omniscience -5.9 的含義是模型可能自信答錯，驗證層不能因為「跑在本機」就省略。
- 停止規則先寫下來：任務成功率低於現行方案某個門檻、單任務時間超過可接受上限、或量化版在關鍵任務上出現格式崩壞，任一成立就停在試用階段，不進正式工作流。試用成本是幾天的時間，硬推上線的成本是團隊對本機模型的信任。

結論落在數字上：Glimmer 1.5 把 30B 級多模態模型、1M context 與 Apache 2.0 權重塞進 32GB RAM 的機器，Meta 自行報告的 agentic 與 coding 分數在同級對照中領先，代價是約 2.5 倍的 output token 用量、AA-Omniscience 負分所指的自信答錯傾向，以及開源權重固有的 safeguards 可移除問題。資料不能出機、任務可驗證、能接受本機速度上限的團隊，值得用自己的任務集實測一輪；其餘情況，雲端 API 仍是成本與速度的基準線。

## 來源

- [On The Wire：Meta releases Muse Glimmer 1.5, a 30B open-weights model it says runs on a single GPU](https://onthewire.ai/article/meta-releases-muse-glimmer-1-5-a-30b-open-weights-model-it-says-runs-on-a-single)（次級整理，引用 Meta blog 與 model card，查核日期 2026-12-20）
- [LLMsRanked：Muse Glimmer 1.5 launch](https://llmsranked.com/news/muse-glimmer-1-5-launch/)（次級來源，查核日期 2026-12-20）
