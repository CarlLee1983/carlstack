---
title: "用 GitHub Copilot 批次整理測試報告"
description: "GitHub Copilot 公測程式化工具呼叫。用三份測試報告比較逐份查詢與批次整理，確認失敗、缺檔和來源都留得下來。"
publishDate: 2026-12-11T10:03:01+08:00
draft: false
featured: false
tags: [AI 工程化, AI Agent Workflow, 維運]
series: AI Agent 工程化與工作流實戰
seriesOrder: 134
cover: ../../assets/covers/github-copilot-programmatic-tool-calling.webp
coverAlt: "綠色工作卡分流到整理盤中，橘色卡片留在右側獨立隔層。"
---

一次部署跑完三組瀏覽器測試。值班的人想知道哪組失敗、點哪裡能看證據，不需要讓模型讀完三份報告才開始作答。[GitHub 12 月 10 日的公告](https://blog.github.com/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot/)提供另一種做法：讓 Copilot 寫一段短 JavaScript，批次叫用既有工具，再把整理結果交回模型。

這項功能仍是預設關閉的公開預覽。GitHub 說程式在受限的本機環境執行，沒有脫離既有工具直接存取檔案、網路或 shell 的權限。工具呼叫仍走原本的權限提示、hooks 與沙盒設定。GitHub 的公告分別列出 CLI、桌面 app、VS Code 和 SDK 的版本與開關。驗收設計只使用唯讀工具，未實跑 Copilot 或量測時間與 token。

## 測試報告保留四種狀態

測試組合固定為 Chromium、WebKit 和 Firefox。合成的 Chromium 報告通過，WebKit 報告記了一個失敗案例，Firefox 應該出現但缺了報告。第一輪用原本逐份呼叫的方式，第二輪才用程式化工具呼叫。兩輪都限制為同一個唯讀工具、同一個來源清單。理想的結構化結果可以長這樣：

```json
{
  "expected": 3,
  "results": [
    {
      "suite": "Chromium",
      "state": "passed",
      "source": "fixtures/chromium.json"
    },
    {
      "suite": "WebKit",
      "state": "failed",
      "case": "article metadata",
      "source": "fixtures/webkit.json"
    },
    {
      "suite": "Firefox",
      "state": "missing",
      "source": "fixtures/firefox.json"
    }
  ],
  "complete": false
}
```

再讓一份原本可讀的報告因工具逾時而讀不到。這次應記為 `error`，與真的沒有產生檔案的 `missing` 分開。缺檔先查建置或上傳，讀取錯誤才考慮重試。**只要有缺檔或讀取錯誤，報告就不能寫成「所有檢查已完成」。** 最後再看自然語言摘要有沒有把這個差別留下來。

## 逐份查詢仍適合臨時追問題

固定格式的報告適合用程式先篩選。若第一份報告的錯誤會決定下一步要找哪台環境、哪一段紀錄，逐份查比較容易保留推理過程，也方便中途停止。已經由 CI 產生的發布門檻，繼續由確定性的檢查決定。Copilot 整理結果，沒有替代發布判定。

在兩輪比較中記下模型往返數、工具呼叫數、總耗時，另對照三組結果、失敗案例與來源是否一致。工具呼叫數可能相同，減少的是模型介入的次數。若省下的等待不明顯，維護既有固定摘要就好。這週可先拿一套測試報告跑完對照，不必把整條發布流程交給預覽功能。

延伸閱讀：[Copilot 的 Agent 執行核心為什麼移到 Rust？](/blog/copilot-agent-runtime-rust-in-process/) 和 [怎麼驗收 Codex CLI 的雲端工作結果](/blog/codex-cli-cloud-run-verification/)。
