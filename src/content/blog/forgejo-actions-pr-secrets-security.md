---
title: "Forgejo Actions 的 PR 權限漏洞（CVE-2026-159194）"
description: "整理 Forgejo 12 月安全事件、修補版本與暫時停用 Actions 的措施，並說明自架 Git 服務如何驗收外部 PR、Runner 與部署憑證的權限隔離。"
publishDate: 2026-12-25T10:02:31+08:00
draft: false
featured: false
tags: [資安, 開發工具, 漏洞修補]
cover: ../../assets/covers/forgejo-actions-pr-secrets-security.webp
coverAlt: "兩條 Git 分支由不同方向進入檢查關卡，只有受信任的一側連到封閉的憑證箱。"
---

自架 Git 服務開放外部貢獻時，通常會允許提交者發出 Pull Request（PR），交給 CI 執行測試。不過，用於發布套件、部署網站或更新其他儲存庫的金鑰，應該只在受信任的工作流程中使用。

2026 年 12 月 24 日公開的 [CVE-2026-159194](https://github.com/advisories/GHSA-vvr4-4jjm-86rw) 涉及 Forgejo Actions 的這個權限區隔。GitHub Advisory Database 將它列為尚未經 GitHub 審查的公告，CVSS 3.1 為 9.9，並記載 12 月已有實際利用。這裡依官方版本頁、Codeberg 的事件聲明及公告核對，未執行攻擊或測試修補版。

## 事件時間與修補版本

12 月 22 日，[Codeberg 官方聲明](https://social.anoxinon.de/@Codeberg/117831508891479730) 表示，一名 Forgejo 貢獻者發現並對 Codeberg 上的 Forgejo 組織使用該漏洞，其他 Codeberg 組織與使用者未受影響。Codeberg 暫時停用 Actions，等待修補。這是當時官方對已知事件的說明，不能據此認定其他自架環境也遭入侵，或把該次使用直接定性為惡意攻擊。

同日 [Forgejo 官方通知](https://floss.social/@forgejo/117831604053194879) 說明，利用者需要登入，並建議暫時以以下設定停用 Actions，直到有修補版：

```ini
[actions]
ENABLED=false
```

12 月 23 日，Forgejo 發布 [15.0.15 LTS](https://forgejo.org/releases/15.x/) 與 [17.0.5](https://forgejo.org/releases/17.x/)。12 月 24 日登錄的漏洞說明將 15.0.15 前，以及 16.x 起至 17.0.5 前列為受影響範圍。舊分支應沿原廠支援的升級路線遷移，不應只依 Runner 的版本判斷 Forgejo 主服務是否已修補。

## PR 測試與部署的權限

依 [Forgejo 的 Actions 安全文件](https://forgejo.org/docs/latest/admin/actions/security/) 及 [PR 安全說明](https://forgejo.org/docs/latest/user/actions/security-pull-request/)，外部貢獻者的程式碼和工作流程應被視為不受信任的輸入。一般 PR 測試可以執行這些程式碼，但不可接觸正式部署的秘密。需要使用 secrets 的 `pull_request_target` 工作流程，必須以受信任的目標分支工作流程為基礎。

這次公告指出，Forgejo 在判斷 PR 的基底 Git reference 時有缺陷，可能使原應使用受信任定義的事件執行不受信任的工作流程，進而暴露 repository secrets。

假設有一個公開的 CLI 專案，建置成功後會發布 npm 套件。外部 PR 需要跑單元測試，合併後才會跑套件發布。最直接的安排是讓 PR 測試使用沒有發布憑證的 Runner，發布流程在受保護分支發生合併後，依該次 commit 的確切版本執行。即使套件發布需要額外的核准，也應由發布工作流程自己的權限設定判定。

共用一組帶有正式金鑰的 Runner 可能省下一些管理成本，卻擴大了測試工作可接觸的資源。Runner 不應因為工作是在已登入使用者的 PR 裡觸發，就視為可存取正式環境。

## 升級與事件調查

升級前可以先整理三份清冊：

- Forgejo 實際執行版本、Actions 啟用狀態與 Runner 的服務範圍。
- 哪些 repository 和組織對外開放，哪些工作流程接收外部 PR，哪些工作可以讀取部署、套件發布或異地 Git 伺服器的憑證。
- 12 月期間的 PR、工作執行紀錄、套件發布紀錄及部署紀錄。先保全紀錄，再依實際曝險決定撤銷和輪替的範圍。

暫停 Actions 可能使正常測試和自動部署延後，因此修補完成後需安排可控的恢復流程。用無正式金鑰的測試儲存庫建立一般外部 PR，確認測試只能使用測試資源；以受信任的合併觸發發布演練，確認來源 commit 和預期的發布權限一致。對 legacy Runner 的本機檔案及網路隔離也應單獨檢查。

**若無法確認不受信任的工作流程曾接觸哪些正式憑證，先暫停該發布路徑。** 待事件應變完成、可疑憑證撤銷並確認發布產物來源後，再恢復正常發布。修補只能防止同一漏洞繼續被利用，無法收回已遭讀取的秘密。

延伸閱讀：[GitHub Actions 鎖檔與共用工作流的審查](/blog/github-actions-lockfile-review-boundary/)。鎖定 Action 的版本有助於追溯依賴內容，PR 的執行權限則是另一項獨立的驗收工作。
