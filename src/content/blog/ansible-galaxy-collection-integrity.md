---
title: "Ansible Galaxy 資安事件與套件完整性驗證"
description: "Ansible Galaxy 因資安事件停機。從已下載的 Collection、快取與簽章著手，整理自動化部署的影響盤點、隔離與重新啟用條件。"
publishDate: 2026-12-29T10:04:20+08:00
draft: false
featured: false
tags: [資安, Ansible, 軟體供應鏈, DevOps, CI/CD]
cover: ../../assets/covers/ansible-galaxy-collection-integrity.webp
coverAlt: "深綠色倉庫中排列成列的金屬套件匣，中央一個匣子放在獨立檢查台。"
---

12 月 28 日，Ansible Community 更新 [Galaxy 停機公告](https://forum.ansible.com/t/galaxy-ansible-com-currently-down/47041)，確認資安事件，已下線站台、輪替憑證並使 Galaxy 的工作階段失效。調查與復原仍在進行。

[Lava 的研究報告](https://lava.security/blog/ansible-galaxy-compromise) 指出，研究人員在 12 月 26 日發現 Galaxy 正式環境遭零日漏洞利用，並向 Red Hat 通報。他們將 12 月 7 日列為建議回溯的起點。這是研究方的判斷；截至 12 月 29 日上午，官方尚未公布遭竄改的特定 Collection、受影響版本清單或復站日期。也沒有證據可以據此斷言所有使用 Galaxy 的部署環境都被入侵。

## 盤點實際取得與執行的套件

Ansible Collection 可以含角色、模組與外掛。CI 可能在部署階段下載它們，也可能直接使用預先建置的 Execution Environment。更新 Ansible 本身，不會自動覆蓋另外安裝的 Collection（見[官方安裝文件](https://docs.ansible.com/projects/ansible/latest/collections_guide/collections_installing.html)）。

以一個管理 Linux 主機的自動化流程為例，建置階段安裝 Collection，部署階段再取得 SSH 憑證與目標主機清單。若建置產物含不可信程式，執行時可用的權限便成為影響範圍的一部分。

建議分別整理以下資料：

- 12 月 7 日以來，每次安裝或更新的時間、來源端點、套件名稱、版本及原始壓縮檔。
- 內部鏡像、CI 快取、Runner 的 Collection 路徑、容器映像 digest，以及它們被哪些工作使用。
- 已執行該版本的部署紀錄、目標環境與當時可取得的憑證。

將收集的證據另存唯讀副本。不要先清除快取或重新下載相同版本來覆蓋原檔；今天取得的檔案不能回答昨天使用了哪些位元組。

## 版本與內容完整性

`requirements.yml` 可以宣告固定版本。這能避免每一次建置解出不同版本，但它不是內容摘要。若下載來源不可信，即使版本欄位相同，也有必要比對原始檔案。

Lava 建議比對當初審核留存的 SHA-256，或比對已安裝內容與可信的建置副本。重新壓縮、封裝也可能改變壓縮檔雜湊，因此差異需要調查，不能直接等同遭植入惡意程式。反過來說，與事後才從同一來源取得的雜湊相符，也不能建立事件前的信任。

Ansible 官方文件另外說明簽章驗證。分發伺服器提供的簽章可驗證 `MANIFEST.json`，再透過清單驗證套件內容。若使用本機 tarball、Git 或 URL 安裝，文件明確說明使用者提供的 GnuPG 簽章不會循相同安裝驗證路徑。不能把「有 keyring」當成所有套件都通過簽章檢查。

對離線核准產物，可另外維護受保護的雜湊清單。在 Linux CI 裡，可以用這個指令檢查既有檔案；清單必須來自先前可信的審核紀錄，而不是在檢查當下由受查資料重新產生。

```bash
sha256sum --check approved.sha256
```

如果依賴不支援簽章，原本核准的 digest 與來源紀錄便更重要。無可信基準時，應隔離產物並從確認可靠的來源重新審查，而非使用第一次看到的雜湊駁回事件風險。

## 恢復部署的條件

Galaxy 是否復站與公司內部部署是否可恢復，是兩個獨立的判斷。例行工作可以從保全的已核准產物重建隔離環境；涉及異常或缺少可信基準的工作應暫停重新執行。

復原流程建議包含：

1. 列出直接與遞移相依套件，對齊實際建置所使用的檔案，而不是只掃需求檔。
2. 從已核准副本建立乾淨的執行環境；對不一致項目做差異審查。
3. 使用無正式憑證、無正式主機權限的測試環境驗證部署行為。若需正式復原，由維運負責人檢查事件範圍與必要的憑證輪替。
4. 記錄最後核准的套件 digest 與執行環境 digest，將它們納入每次部署的驗收紀錄。

這是處置流程建議，未在受影響的 Galaxy 或任何正式環境實測。研究方也尚未公開漏洞細節，沒有理由去重現未修補的攻擊。

延伸閱讀：[Eclipse Adoptium 資安事件與 JDK 來源驗證](/blog/adoptium-temurin-release-security/)。

## 下一步

從一個常用 Playbook 開始，確認能否用事件前審核的封裝產物重建並列出其所有相依套件。若團隊只能拿出版本名稱、拿不出當時實際部署的內容，優先補上可保全的產物與來源證明。
