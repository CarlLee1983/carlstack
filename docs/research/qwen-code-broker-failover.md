# Qwen Code 任務故障復原：查核紀錄

- 查核日期：2026-11-29（Asia/Taipei）。以正規化 release URL、Qwen Code、Hosted Harness、Broker failover、PR ID 查正文、佇列和研究檔。既有 Tetral 文章談擴容與耐久狀態，本文以 Qwen Code 接手既有執行與狀態查詢中斷為主，放同系列並連結前文。
- [v0.29.0 正式版本說明](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.0)列出 Hosted Harness 的受管 Turn 恢復範圍。[PR #18455](https://github.com/QwenLM/qwen-code/pull/18455)說明接手流程；[PR #18463](https://github.com/QwenLM/qwen-code/pull/18463)說明狀態查詢中斷、取消請求時核對原 Worker、證據缺失時的預期行為。
- 檔案追加三步是編輯提供的建議驗收；無獨立執行 Qwen 受管環境、效能數字或整體 exactly-once 承諾。
