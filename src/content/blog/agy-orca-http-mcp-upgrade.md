---
title: "agy 升級後，Orca 為什麼出現兩份 MCP 工具？"
description: "Antigravity CLI 1.5.26 開始在預設 ACP 模式支援 HTTP MCP。看 Orca 如何移除重複轉送，以及怎麼分開驗收新啟動和重新連線。"
publishDate: 2026-12-09T10:05:36+08:00
updatedDate: 2026-12-10T10:02:43+08:00
draft: false
featured: false
tags: [AI Agent, AI Agent Workflow, MCP]
series: AI Agent 工程化與工作流實戰
seriesOrder: 132
cover: ../../assets/covers/agy-orca-http-mcp-upgrade.webp
coverAlt: "一條線接入透明接頭，兩條不同顏色的線從接頭分出。"
---

在 Orca 打開一個新的 Antigravity 對話，同一台 MCP 伺服器卻出現兩份。其中一份沿用原名，另一份多了一段尾碼。這是 Orca 使用者在 [#60782](https://github.com/stablyai/orca/issues/60782) 回報的現象，發生在 agy 1.5.26 與仍會轉送設定的 Orca 搭配時。若團隊原本只打算升級 agy，驗收仍得把 Orca 一起算進去。

## 同一份設定為什麼會讀兩次

[Antigravity CLI 1.5.26](https://github.com/google-antigravity/antigravity-cli/releases/tag/1.5.26) 在 12 月 8 日發布。它讓 `agy acp` 的預設單程序模式支援 HTTP MCP。先前 HTTP 傳輸在 `--process-per-session` 模式才有支援。這裡的 ACP 是編輯器或宿主用來連代理的協定；HTTP MCP 是代理連工具伺服器用的傳輸方式。

Orca 原本會讀取 agy 自己的 MCP 設定，把符合條件的 HTTP／SSE 項目轉給 agy。這個做法補了舊版缺口。到了 1.5.26，agy 自己也會載入設定中的 HTTP 伺服器。Orca 若再轉送同一項，agy 仍可能收下並用另一個名稱註冊。兩個名字可以指到同一端點，所以看工具清單時，不能只靠名稱判斷是否接了兩套服務。

由 ACP 客戶端配置的 MCP 工具，預設改由 `call_mcp_tool` 按需載入，省去一開始把所有工具 schema 帶進提示詞。這影響工具如何出現在代理的上下文。遇到工具似乎少了，先確認實際的唯讀呼叫能不能成功，再判斷是伺服器沒註冊，還是工具尚未載入。

## 版本和啟動方式都要記

[Orca #60803](https://github.com/stablyai/orca/pull/60803) 已在 12 月 8 日合入主分支。當 Orca 已辨識到 agy 1.5.26 或更新版本，就不再轉送 agy 自己的這批項目。舊版或版本不明時仍照舊轉送，避免舊版工具全數消失。這只處理 agy 自身設定的轉送，不能用來推論 Orca 中所有 MCP 設定都被停用。

12 月 9 日查核時，Orca 的 [v1.4.299 發行版](https://github.com/stablyai/orca/releases/tag/v1.4.299)對應的[載入程式](https://github.com/stablyai/orca/blob/v1.4.299/src/main/antigravity/antigravity-own-mcp-servers.ts)還沒有這個版本判斷。12 月 10 日複核，[v1.4.300 發行說明](https://github.com/stablyai/orca/releases/tag/v1.4.300)已列入 #60803，[該版本的載入程式](https://github.com/stablyai/orca/blob/v1.4.300/src/main/antigravity/antigravity-own-mcp-servers.ts)也已包含 agy 1.5.26 的版本判斷。若還記著前一天的 v1.4.299，現在可以用這兩個正式版本辨認差異。

重連也要另外驗。依 PR 作者說明，接回仍在執行的 agy 程序時，Orca 會跳過版本探測，仍可能走舊的轉送流程。作者報告在 macOS arm64 以隔離設定測過，還看到同一個需 OAuth 的端點發起兩次登入。這是作者的測試結果，不表示工具呼叫一定執行兩次，也不能解讀成其他作業系統已通過。

## 用一個唯讀工具驗收

先選一個測試端點，只回傳固定值，例如 `status=ok`。讓它只出現在 agy 自己的設定，不在 Orca 另外加同一個端點。測試環境不要連正式資料，也不要把認證標頭寫進紀錄。

1. 記下 Orca 發行版或測試提交、實際執行的 agy 版本，以及這次 Orca 使用的是主機上的 CLI 還是它管理的執行環境。
2. 開新對話，核對同一端點有沒有以兩個名字出現，並確認能讀到預期值。如果工具按需載入，還要核對測試端是否真的收到一次預期的工具呼叫。初始化、工具列舉和工具執行分開記。
3. 在測試環境重連既有程序，重做同一讀取。若新啟動乾淨、重連才多一份，留下兩次結果，不要把它記成使用者重複填了設定。若連新啟動都少了一份該有的工具，也要當作回歸，而不是只追求清單短一點。

這輪核對發行說明、PR 和對應版本的程式碼，沒有在本機跑 Orca／agy 的登入或重連。升級前我會先驗這一個端點；重連尚未通過，就先不把這組版本換進依賴 MCP 的工作流。若要進一步測跨代理的交接，可接著看[用 Antigravity Swarm 分工、Codex 複審](/blog/antigravity-swarm-codex-review/)的固定提交做法。
