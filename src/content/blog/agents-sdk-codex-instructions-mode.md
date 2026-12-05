---
title: "OpenAI Agents SDK 的 Codex 指令模式"
description: "Python Agents SDK 1.0.0-alpha.4 改變自訂 instructions 的組法。用同一份輸入檢查保留、取代與追加，避免升級後靠模型回答猜設定。"
publishDate: 2026-12-05T10:07:27+08:00
draft: false
featured: false
tags:
  - AI Agent Workflow
  - OpenAI
  - 測試
series: AI Agent 工程化與工作流實戰
seriesOrder: 129
cover: ../../assets/covers/agents-sdk-codex-instructions-mode.webp
coverAlt: "桌上疊放的幾張厚紙卡，一張半透明色卡被滑開，象徵取代與疊加。"
---

一個讀取 CI 日誌的 Agent 在兩版都回了「測試失敗，請看日誌」。答案看起來沒變，卻不能用它確認提示詞也沒變。當程式只給一行自訂文字，SDK 可以把它接在預設提示後面，也可以用它整段取代。這兩種做法尤其容易在改版時被看成同一件事。

[OpenAI Python Agents SDK 1.0.0-alpha.4](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.4) 在 2026 年 12 月 4 日釋出。這次改的是 `openai_agents.codex.Agent` 的預覽版行為，不是所有 Agents SDK、API 或 Codex CLI 都改了預設。此版本的預先編譯套件包含 Codex runtime 0.172.0。

## 有自訂指令時，先看你想保留什麼

- **保留預設。** 如果沒有任務層的提示要加，省略 `instructions`。
- **取代基礎提示。** 在這個 alpha 提供非空的 `instructions` 且不指定模式，會用自訂內容當基礎提示。適合應用程式本來就要完整定義那段提示。
- **追加自訂指令。** 使用 `instructions_mode="codex"`，讓自訂文字接在 Codex 基礎提示之後。這是想保留 alpha.3 做法時的選項。

空字串不能一律當成沒傳。這個 tag 的[官方測試](https://github.com/openai/openai-agents-python/blob/v1.0.0-alpha.4/native/codex/tests/test_model_controls.py#L51-L81)把省略、傳空字串、非空自訂文字與兩種追加情況分開驗。測試也檢查權限相關指令仍存在；取代基礎提示不等於把所有 runtime、工具或權限控制關掉。

## 用固定回覆檢查送出的請求

拿唯讀 CI 摘要當例子。三次都餵相同的合成日誌，替身模型也都回同一句 `OK.`。不同的是 Agent 的建構參數。觀察送出的 `developer` 訊息，而不是那句回覆：

1. 省略指令，記錄本次鎖定的 SDK／模型組合所送出的基準提示。
2. 傳入「只列失敗測試名稱與執行編號」，確認基礎訊息是這一段自訂文字。
3. 再用相同文字加上 Codex 模式，確認基準提示和自訂那段都在，而且順序正確。

[SDK 自己的替身測試](https://github.com/openai/openai-agents-python/blob/v1.0.0-alpha.4/native/codex/tests/test_testing.py)用固定 Responses 回覆並查詢已捕捉的請求。這讓提示組合跟模型輸出品質分開驗。不要從官方 fixture 複製第一句英文當永遠不變的契約；基準用同版、同模型、同一個 fixture 的第一組就好。如果你的應用從表單讀設定，把「未填」轉成空字串，再加這一組。若會恢復歷史 session，再驗恢復後的請求，別拿新 session 的結果代替。

這裡的依據是版本說明與上游測試，沒有安裝 alpha wheel、呼叫模型或測量效果。替身通過只能證明指令怎麼組裝；真正的 CI 摘要是否少漏錯誤，仍需用正常、失敗與資料不足三種日誌另行驗收。

## 唯讀靠工具權限，不靠一句話

如果任務是整理 CI，Agent 就只應拿到讀日誌的工具。不要把可推分支、留言或重跑部署的權限交給它，再期待提示詞擋下誤操作。把提示的組合測試與工具權限的檢查分兩條：前者驗證說明被送到哪個欄位，後者才決定程式真的能做什麼。

下一步可以先找出程式裡建立 `openai_agents.codex.Agent` 的位置，確認哪幾個是要追加、哪幾個真的是要取代。用固定的假日誌做比對，確認語意後再考慮把預覽版換進日常工作流。

延伸閱讀：[用 AI 開發時，怎麼找出交付瓶頸？](/blog/ai-agent-delivery-bottleneck/)。
