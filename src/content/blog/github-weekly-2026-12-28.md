---
title: "GitHub 週榜前十：GNM、Horizon 與 MLflow"
description: 12 月 28 日 GitHub Trending 全語言週榜，整理前十名的累積星數、本週新增星數、版本變更與工程應用。
publishDate: 2026-12-28T09:05:48+08:00
draft: false
featured: false
tags: [開源專案, AI Agent Workflow, 技術選型]
series: GitHub 熱門專案週報
seriesOrder: 9
cover: ../../assets/github-weekly-2026-12-28.webp
coverAlt: "GitHub 週榜雙欄圖：左側 GNM、OpenHack、Cinetic、Horizon、3FS；右側 reverse-api-engineer、anarlog、agentic-awesome-skills、Vibe-Trading、MLflow，附第 1 至 10 名與約略累積星數。"
---

Google 這週上榜的是一套可調整人體形狀、骨架與姿勢的 3D 模型。Horizon 則把新聞與技術文章分成不同的編輯流程，MLflow 3.19 也新增了從 Agent 執行紀錄建立評估資料的功能。如果手上已有 AI 自動化或遊戲專案，這三個方向很適合各自做一個小實驗。

資料擷取於 2026 年 12 月 28 日 09:02（台灣時間，UTC+8），依 [GitHub Trending 全語言週榜](https://github.com/trending?since=weekly) 原排列，未加口語篩選。兩種星數均採當次榜單快照，GitHub 未列出精確統計起訖。以下查核專案文件、授權及發行紀錄，尚未安裝或實測各工具。

## 1. GNM

**累積 10,601 顆星｜本週新增 6,797 顆星**

[google/GNM](https://github.com/google/GNM) 是參數化人體模型及感知技術的開源專案。12 月 21 日公開的 [GNM Body 預覽](https://github.com/google/GNM/blob/main/gnm/shape/README_BODY.md)，將身體、頭部與雙手統一在同一網格，將骨架尺寸、表面形狀與姿勢分開控制。適合角色建模、動作研究或需要調整人體比例的開發者。

Body 初版尚未包含訓練過的姿勢修正模型，極端姿勢的變形還需要自己檢查。可選一個角色，用同一網格依序檢查站立、蹲下與手臂抬起的關節表現，再決定能否接進美術流程。專案採 Apache-2.0；目前 [Releases](https://github.com/google/GNM/releases) 主要列出網站素材及 avatar 預發布資產，Body 的狀態以預覽文件為準。

## 2. OpenHack

**累積 6,231 顆星｜本週新增 3,707 顆星**

[openhackai/OpenHack](https://github.com/openhackai/OpenHack) 是本機 AI 資安檢測與滲透測試工具，採 AGPL-3.0。[v2.1.1](https://github.com/openhackai/OpenHack/releases/tag/v2.1.1) 增加測試前的再次確認及請求識別。這裡只保留榜單事實及防守角度，不提供滲透操作。對維運團隊而言，適合用於研究如何記錄授權範圍、隔離測試環境與保存告警證據。任何工具的同意對話框都不能代替資產擁有者的明確授權；使用外部模型也需要另行考慮程式片段與請求的資料處理條款。

## 3. Cinetic

**累積 14,400 顆星｜本週新增 8,024 顆星**

[Cinetic](https://github.com/Leonxlnx/cinetic) 上週第 6、本週第 3。原本的影片工作流可參考 [上期週榜](/blog/github-weekly-2026-12-21/)。12 月 26 日 [v3.1.0](https://github.com/Leonxlnx/cinetic/releases/tag/v3.1.0) 新增文字路徑動畫、文字內嵌影片及依錄音調整字詞出現時間的工具。

適合需要反覆更新產品示範或教學影片的人。這次可以取一句旁白，做一段 10 秒的文字動畫，替換錄音後檢查文字是否仍與時間點對齊，並比較兩次輸出的畫面。程式採 MIT；使用的音樂、字型、示範及外部影片要分別查授權。

## 4. Horizon

**累積 21,055 顆星｜本週新增 4,365 顆星**

[Thysrael/Horizon](https://github.com/Thysrael/Horizon) 是自建的 AI 新聞摘要工具。[v2.0.0](https://github.com/Thysrael/Horizon/releases/tag/v2.0.0) 改用 Processing Profiles，讓不同類型的文章有自己的分類、評分與補充資料規則。每份 profile 有四個檔案：輸出與工具設定、分類規則、評分指引與補充資料指引。

對經營技術網站或研究週報的人，這個分法相當實用。資安公告需要核對受影響版本和修補方式，工程文章則應讀取原文並找出實作取捨。可以用十則已知新聞和五篇長文測路由、重複事件與漏掉重大訊息的比例。1.x 的舊設定並不直接相容，升級前看 [遷移指南](https://github.com/Thysrael/Horizon/blob/v2.0.0/docs/upgrading.md)。採 MIT 授權。

## 5. Fire-Flyer File System（3FS）

**累積 12,966 顆星｜本週新增 2,004 顆星**

[deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) 是為 AI 訓練和推論設計的分散式檔案系統，利用 SSD 與 RDMA 網路提供共享儲存。它以 CRAQ 複製處理強一致性，並提供 FUSE 及原生用戶端。預設 `vnext` 分支加入抹除編碼及 [專用 KVCache 用戶端](https://github.com/deepseek-ai/3FS/blob/vnext/src/client/kvcache/lib/README.md)，後者直接透過儲存端 chunk API 存取。

適合正在評估大型模型訓練資料、checkpoint 或推論快取的基礎設施團隊。若系統只需普通檔案上傳，RDMA、FoundationDB 與多節點維運成本可能不划算。評估時要量測讀取長尾延遲、寫入吞吐及故障後恢復情形，不能直接套用官方叢集的效能數字。採 MIT；未見 [正式 GitHub Release](https://github.com/deepseek-ai/3FS/releases)。

## 6. reverse-api-engineer

**累積 13,932 顆星｜本週新增 7,331 顆星**

[kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) 是分析網站請求並產生 API 用戶端的工具，採 MIT。[v0.19.0](https://github.com/kalil0321/reverse-api-engineer/releases/tag/v0.19.0) 新增本機隔離模式及 Antigravity CLI 支援，也擴充輸出類型。

工程上可以用自有測試服務的假資料，研究本機執行與遠端模型之間的資料分界。第三方網站的內部介面可能隨時變動，也可能有存取條件及個資限制。這類工具應限定在有明確授權的環境，不用它繞過網站的驗證或限制。

## 7. anarlog

**累積 14,918 顆星｜本週新增 3,474 顆星**

[fastrepl/anarlog](https://github.com/fastrepl/anarlog) 是本機優先的會議筆記軟體，支援裝置音訊轉錄、SQLite 筆記儲存與 Markdown 匯出。12 月 25 日 [桌面版 2.0.22](https://anarlog.so/changelog/desktop/2.0.22/) 新增快捷錄音及會議、資料夾操作。

若團隊的會議內容不能送出公司，本機轉錄與摘要需要分開設定。[專案文件](https://github.com/fastrepl/anarlog#readme) 說明即時裝置端轉錄取決於硬體，摘要可選本機模型或遠端服務；Pro 的同步及搜尋也有各自的傳輸路徑。先使用自製、無個資的錄音查轉錄、離線摘要和匯出結果，再評估正式會議，並取得與會者適當同意。採 MIT。

## 8. Agentic Awesome Skills

**累積 55,459 顆星｜本週新增 2,930 顆星**

[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) 是供 Codex、Claude Code 等代理使用的技能集合。[v23.6.0](https://github.com/sickn33/agentic-awesome-skills/releases/tag/v23.6.0) 於 12 月 27 日 UTC 新增 31 項技能，維護者記錄總數為 4,009。AAS Core 可查詢技能、檢查組合及預覽計畫，套用與復原仍列為實驗功能。

已有自訂 AGENTS.md 的團隊不必整包安裝。挑一個重複任務，對照自身規則及選定技能的檔案、工具權限和輸出，並固定版本；測過再考慮共用。原創程式採 MIT、原創文字採 CC BY 4.0，匯入的第三方技能各有條款，詳見 [授權說明](https://github.com/sickn33/agentic-awesome-skills#license)。

## 9. Vibe-Trading

**累積 44,302 顆星｜本週新增 3,217 顆星**

[HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) 提供量化研究、回測和模擬交易的 Agent 工作流。[v0.1.21](https://github.com/HKUDS/Vibe-Trading/releases/tag/v0.1.21) 重做回測及研究功能，包括樣本外評估、成交模擬、費用和滑價。12 月 26 日的 [研究紀錄指南](https://github.com/HKUDS/Vibe-Trading/blob/main/guides/research-lab.md) 說明研究輸入快照與結果雜湊的保存方式。

適合研究金融資料工程及可重現的資料分析。可以用固定的合成價格資料，核對兩次模擬是否使用相同輸入、費用假設及結果。回測結果不代表實際收益；此處只建議離線研究，不進行真實委託。專案採 MIT。

## 10. MLflow

**累積 30,636 顆星｜本週新增 1,320 顆星**

[MLflow](https://github.com/mlflow/mlflow) 提供模型與 Agent 的執行紀錄、評估、提示詞版本管理及 AI Gateway，可自行託管。[3.19.0](https://github.com/mlflow/mlflow/releases/tag/v3.19.0) 於 12 月 21 日加入實驗性的問題偵測及更細的 trace 查詢，也能把選定的單輪 trace 放進評估資料集。

若現有 Agent 有一件偶爾失敗的任務，可以保存一筆不含隱私的失敗輸出和驗收條件，修正後用同一份資料再跑，並記錄模型與提示詞版本。這版要求 Python 3.11 以上；自架問題偵測還需 SQL 後端、背景工作及已設定的模型。採 Apache-2.0，資料庫升版須先備份並按 [官方說明](https://mlflow.org/docs/latest/self-hosting/architecture/backend-store/) 處理。

## 這週的研究順序

如果已有每日科技快報，我會先試 Horizon 的分類規則。只要用一批已讀過的新聞與技術長文，就能比較改動前後的選題與來源品質。接著可用 MLflow 留下其中一件 Agent 失敗的驗收案例，這樣下次調整模型或提示詞時，有固定的輸入可重跑。GNM Body 則適合放在獨立的角色素材研究環境，先驗證幾個姿勢再談遊戲整合。

上期：[GitHub 週榜前十：Codex 外掛、Argus 與 Cinetic](/blog/github-weekly-2026-12-21/)。
