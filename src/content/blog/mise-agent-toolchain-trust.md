---
title: "用 mise 統一 AI Agent 與 CI 的開發環境"
description: "mise v2026.12.20 新增多種開發 Agent 整合。從工具版本、專案信任與非互動式執行切入，整理本機、Agent 和 CI 的共同驗收方式。"
publishDate: 2026-12-28T10:00:52+08:00
draft: false
featured: false
tags: [開發工具, AI Agent Workflow, GitHub Actions, 軟體品質]
series: AI Agent 工程化與工作流實戰
seriesOrder: 142
cover: ../../assets/covers/mise-agent-toolchain-trust.webp
coverAlt: "米白工作桌上三組藍金色工具盒連接同一張設定卡，卡片下方有一把金色鑰匙。"
---

同一個 Node.js 專案，在開發者電腦可以建置，到了 Agent 的終端機卻找不到 pnpm。也有另一種情況：Agent 碰到錯誤就改套件版本，最後 CI 綠燈，但問題原本只是 Agent 執行了另一個 Node.js 版本。

[mise v2026.12.20](https://github.com/jdx/mise/releases/tag/v2026.12.20) 實際於 2026 年 12 月 27 日 13:11 UTC 發布。這次新增針對程式開發 Agent 的整合，並收緊 Agent 身分下的專案信任行為。適合用來整理多專案的開發環境，尤其是一個團隊同時使用 Node.js、Bun、Python 或 Go 時。

## Agent 的 shell 不一定跟開發者一樣

平常在終端機打開專案目錄，shell 啟動檔可能已載入版本管理工具、PATH 或環境變數。Agent 透過工具執行 Bash 時，未必使用相同的啟動流程。如果只在 README 寫「先切換 Node 版本」，人類可以補做，Agent 可能漏掉。

mise 可以在專案中宣告工具版本和任務。這版對不同 Agent 採取兩種整合方式：

- OpenCode V1、V2 和 Pi：外掛在 Bash 命令中透過 `mise env --json --require-trust` 取得專案的工具環境及 `[env]`。
- Codex、GitHub Copilot CLI、Cursor：提供共用 Skill，引導 Agent 使用 `mise exec`、`mise run` 和本機安裝版本的文件。

兩者的強制程度不同。前者介入命令環境，後者依賴 Agent 遵循指引。就算安裝了 Codex Skill，也不能據此認為所有工具呼叫自動經過 mise。

## 將版本與任務放在專案

假設有個 TypeScript API，要由工程師、Agent、CI 三方執行型別檢查與測試。可以採用下面的配置方式（示意配置，未實際以這版 mise 安裝或執行）。

`mise.toml`：

```toml
[tools]
node = "22.17.1"
pnpm = "12.1.0"

[tasks.verify]
run = "pnpm run typecheck && pnpm test"
```

依 [mise exec 文件](https://mise.jdx.dev/cli/exec.html)，子程序自行從 PATH 找工具時，一般 PATH 中較前面的其他目錄仍可能優先。如果測試發現版本不符，應檢查實際子程序的 PATH，再評估是否採用 `activate_aggressive` 設定。缺少工具時 exec 也可能自動安裝；在受控 Agent 執行環境宜明確關閉非預期的自動安裝，並由授權流程準備工具。

專案仍需保留套件管理器自己的 lockfile，安裝依賴時採鎖定模式。mise 管理可執行工具與命令入口；pnpm lockfile 管理 JavaScript 依賴的解析結果。不同作業系統也可能有各自的原生相依套件。

可以要求三種執行環境都透過 `mise run verify` 進入同一個驗證任務，並在紀錄中保留實際 Node 與 pnpm 版本、commit SHA、退出狀態。如此一來，測試失敗時至少能確認對方正在測哪份程式和哪個 runtime。

只維護一個 Node 專案、現有 CI 已固定 Node 與套件管理器時，原有版本管理方式可能足夠。需要管理多語言、多 repository，或常出現 Agent 和開發者的工具版本差異時，再評估引入 mise 的收益。若增加一套版本宣告，卻保留互相矛盾的舊 CI 設定，仍會產生兩套環境。

## 專案信任與安裝權限

版本設定也可能帶有環境變數、任務命令及可執行行為。這次官方特別說明 Agent 整合不會自行信任專案或安裝工具；mise 在代表 Agent 執行時，也不再因處於 CI 就自動信任專案。MCP server 與巢狀 mise 指令同樣須先取得信任。一般人工操作的信任規則另有例外：只宣告簡單版本及不含 secrets 的任務，沒有模板的設定可無須額外信任；paranoid mode 則更嚴格。詳見 [mise trust](https://mise.jdx.dev/cli/trust.html)。因此反例測試應使用確實需要信任的測試配置，並分別檢查外掛入口和直接執行 CLI 的行為。舊版 mise 不支援 `--require-trust`，因此不能只更新 Skill，還要核對執行的 CLI。

採用時可把權限拆成三件事。第一是人員或受控初始化流程審查專案設定，第二是允許 Sandbox 下載所核准的依賴，第三是允許 Agent 跑指定任務。信任配置不代表取得正式環境部署、讀取憑證或修改其他專案的權限。Agent 遇到未信任的 checkout，應停止該次執行並報告待審查的設定，不該為了通過測試跳過這個檢查。

這也和[Agent 的資料庫授權邊界](/blog/agent-database-authorization-boundary/)相近。工具可用性和執行特定操作的權限要分開驗收。

## 升級版本時保留舊工作區

這版另外修正 deferred pruning。官方指出，若某個舊工具版本被重新安裝、仍有專案引用，或目前無法讀取該專案的設定，清理流程會更謹慎。它也改善某些容器或 Sandbox 看不見其他程序時的延後清理行為。

對同時跑多個 Agent 的環境而言，更新版本時要考慮正在跑測試的工作區。共享同一份安裝快取有利於省時間，但版本移除會影響還在使用它的工作。可以保留各工作區的設定及可重建的工具版本；真正需要互相隔離時，用不同的容器或環境，別把版本管理工具當成 Sandbox。

## 如何驗收

選一個非正式發布的 repository，以乾淨環境做四組實驗：

1. 以原有本機入口、Agent 命令和 CI 任務各跑一次相同 commit，保存實際工具版本及測試結果。
2. 在 Agent 的非互動式 shell 刻意帶入不同版本的 PATH，確認透過 mise 的入口仍選到專案指定版本。
3. 建一份新的未信任測試 checkout，不含真實憑證，確認 Agent 不會擅自信任、安裝或執行任務。由維護者審查後再授權。
4. 在兩份工作區分別使用不同的工具版本，升級其中一份，確認另一份未被清理破壞。

只要第二或第三項失敗，就不應將新整合宣稱為團隊的標準執行入口。本篇核對了官方版本說明，未在實際 Agent 或 CI 中安裝新版 mise，這四組是導入時的驗收方案。

## 來源

- [mise v2026.12.20 Release](https://github.com/jdx/mise/releases/tag/v2026.12.20)，2026-12-27。
- [mise exec 官方文件](https://mise.jdx.dev/cli/exec.html)。
- [mise trust 官方文件](https://mise.jdx.dev/cli/trust.html)。
