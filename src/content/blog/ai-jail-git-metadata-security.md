---
title: "ai-jail 的 Git 中繼資料保護漏洞（CVE-2026-160020）"
description: "說明 Agent 沙盒的 Git 中繼資料保護缺陷、修補版本及工作區交接時應驗收的隔離條件。"
publishDate: 2026-12-26T10:05:25+08:00
draft: false
featured: false
tags: [資安, AI Agent Workflow, Git, 漏洞修補]
series: AI Agent 工程化與工作流實戰
seriesOrder: 140
cover: ../../assets/covers/ai-jail-git-metadata-security.webp
coverAlt: "代理與操作者位在分隔的房間，透過檢查托盤交接文件，主機端另有上鎖櫃子。"
---

使用 AI Agent 修改程式碼時，常見做法是讓它在限制網路與檔案存取的沙盒內執行。任務結束後，開發者再用自己的終端機開啟同一個工作區檢查差異。這段交接會讓主機上的 Git 讀取沙盒曾經接觸的儲存庫中繼資料，產生另一個需要驗收的權限邊界。

2026 年 12 月 25 日，[ai-jail 維護者公布 GHSA-xhv7-ff72-4jx9](https://github.com/akitaonrails/ai-jail/security/advisories/GHSA-xhv7-ff72-4jx9)。這次漏洞涉及選用的 Git 中繼資料保護機制，影響版本為 3.8.0 至 3.10.1，修補版本為 3.10.2。

## 既有保護與漏洞範圍

ai-jail 的選項 `--protect-git-metadata` 旨在限制沙盒程序修改 Git 設定及 hooks，同時保留正常的版本控制操作。Git 儲存庫的實際中繼資料位置可能透過其他指標決定，舊版保護沒有完整涵蓋這些位置及替換行為。之後由主機執行 Git 時，可能讀取受到沙盒程序影響的設定，並在主機端執行非預期動作。

維護者公告將受影響範圍列為 3.8.0 至 3.10.1，並記載在 Linux 3.10.0 重現，macOS 的部分風險由設定分析得出，尚未在 Mac 重現。修補涵蓋公告指出的中繼資料指標及替換問題。公告也說明仍有不受這項修補涵蓋的情境，不能把版本更新當成所有工作區隔離問題均已解決。

[GitHub Advisory Database 的 CVE-2026-160020](https://github.com/advisories/GHSA-wxq3-qxfj-2452) 同日列為尚未審查的 High、CVSS 4.0 8.6；原專案公告則標為 Moderate。兩種分級有差異，應參照實際工作區設定與暴露條件。沒有找到實際攻擊的官方證據。

## 主機執行 Git 是一個新的執行環境

假設 Agent 只能寫入指定的工作區，不能從沙盒內讀取主機上的部署憑證。人工審查時，主機終端機的權限和沙盒未必相同；若 Git 在啟動時讀到未經檢查的中繼資料，就可能讓先前的沙盒限制失去作用。

這種情境也出現在 linked worktree、巢狀儲存庫以及 Agent 能建立新專案的工作流程。保護一個檔案或目錄名稱，要同時檢查程式如何解析該路徑以及它是否可被替換。一般檔案寫入測試成功，無法代表 Git 所有中繼資料位置受到相同保護。

## Agent 與審查者可以分開工作區

對於不需 Agent 自行 commit 的任務，可以讓它只輸出待審查的程式差異和測試結果。不把 Agent 工作區當作主機端的可信儲存庫。收到輸出後，由隔離的審查流程核對路徑、變更範圍、檔案類型，並在獨立可信的工作區套用已確認內容。具部署權限的操作仍放在後面的發布流程。

若產品需要 Agent 自己使用 Git commit，則需允許必要的索引及物件變更，同時限制 Git 設定、hooks 和相關中繼資料的非預期修改。工作區交接前，使用獨立的可信流程檢查這些設定不曾被改動。尤其是會影響後續主機端程式執行的設定，應列入驗收範圍。

對於疑似受影響的舊工作區，不建議立即以日常主機帳號執行 Git 指令。先隔離工作區並保存必要證據，使用可信環境判斷是否需重建工作區及重新核對主機安全紀錄。

## 把交接列入安全測試

驗收時，可在沒有實際專案憑證與外部發布權限的拋棄式環境建立普通儲存庫及 linked worktree 測試案例。檢查受保護中繼資料不可修改或替換、正常程式檔可修改、正常 commit 能完成（若產品承諾支援 commit），以及審查端只接收允許的檔案。對不受保護的操作，測試應回報拒絕或明確的限制，不能只看任務成功狀態。

目前這篇分析沒有重現漏洞，也沒有測試 ai-jail 3.10.2。若團隊已使用受影響版本，應更新到修補版並檢視先前由 Agent 修改過的工作區。若正在建立自己的 Agent 工具鏈，可延伸[狀態機與沙盒架構](/blog/ai-agent-state-machine-sandbox-architecture/)的權限設計，增加沙盒輸出到主機審查的驗收項目。

## 參考資料

- [ai-jail 維護者安全公告，2026-12-25](https://github.com/akitaonrails/ai-jail/security/advisories/GHSA-xhv7-ff72-4jx9)
- [CVE-2026-160020，GitHub Advisory Database](https://github.com/advisories/GHSA-wxq3-qxfj-2452)
- [ai-jail 3.10.2](https://github.com/akitaonrails/ai-jail/releases/tag/v3.10.2)
