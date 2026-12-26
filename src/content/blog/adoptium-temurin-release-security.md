---
title: "Eclipse Adoptium 資安事件與 JDK 來源驗證"
description: "整理 2026 年 12 月 Temurin 建置與發布基礎設施事件，說明 JDK 下載、CI 快取及簽章信任來源的檢查方法。"
publishDate: 2026-12-26T10:05:25+08:00
draft: false
featured: false
tags: [資安, CI/CD, Java, 供應鏈安全]
cover: ../../assets/covers/adoptium-temurin-release-security.webp
coverAlt: "放大鏡檢視紙箱的金屬封印，代表驗證軟體發布檔案的來源。"
---

使用 GitHub Actions 的 Java 專案經常透過 Eclipse Temurin 安裝 JDK。即使工作流程沒有改動，每次新建置也可能從外部取得執行環境。2026 年 12 月 24 日的 Eclipse Adoptium 資安事件，指出這段下載與發布流程本身也需要納入供應鏈檢查。

## 建置與發布系統發生了什麼事？

研究人員在 12 月 24 日向 [Adoptium infrastructure 專案回報事件](https://github.com/adoptium/infrastructure/issues/4634)。後續更新確認多個儲存庫有憑證曝光，涉及兩個自動化帳號。Adoptium 暫停 API 以便調查。

[StepSecurity 的調查](https://www.stepsecurity.io/blog/adoptium-ci-compromise-bot-accounts-release-secrets-azure-temurin) 指出，受影響的發布憑證包括 Marketplace 資料簽署金鑰，Temurin 17.0.21.1+2 的 Linux x64 Marketplace 下載連結曾被改動並重新簽署。研究人員檢查了數個 JDK 版本的發布檔案，未發現所檢查檔案在該次事件期間被變更；這是截至 12 月 24 日的有限範圍觀察。Marketplace 的簽署金鑰與 JDK 發布檔案的 GPG 簽署金鑰不同，研究人員未確認後者被取得。

截至 12 月 26 日台北時間查核，[Adoptium 官方網站](https://adoptium.net/en-GB/marketplace) 的事件通知表示受影響憑證已輪替，API 已恢復，建置及發布系統的完整性仍在調查。[服務狀態](https://status.adoptium.net/) 顯示 API 已可運作，但 TRSS 仍處於重大中斷狀態。

目前沒有證據可以據此認定所有 Temurin 二進位檔遭竄改。也沒有針對這次事件發布一個適用於全部 JDK 安裝的修補版本或 CVE。

## 一次 Java 建置涉及哪些來源？

一個專案可能在 CI 使用 setup-java，Dockerfile 使用 Temurin 基礎映像檔，在伺服器上則透過 Linux 套件管理員安裝 JDK。三種方式的下載位置、版本選擇與完整性驗證都不同。

- 自動安裝 JDK 的 CI：檢查實際解析出的版本、架構、下載來源以及工具快取。只固定 Java 主版本，後續建置仍可能取得不同的修補版本。
- 容器映像檔：記錄實際拉取的映像檔 digest。固定 tag 無法證明每次取得同一份內容。
- Linux 套件：確認正在使用的 repository、金鑰識別值與已安裝套件版本，依官方後續公告更新相應信任設定。

版本、雜湊與簽章各回答不同問題。雜湊用來比較是否為同一組位元組；簽章驗證內容是否由特定金鑰簽署。假如該金鑰可能失守，從同一個可疑來源下載檔案與雜湊值，就不足以重新建立信任。還需要從已驗證的來源取得比對資訊，並核對金鑰是否仍有效。

## CI 下載紀錄與快取盤點

假設某個服務每天會建置 20 次，其中 10 次使用既有快取，另外 10 次需要下載 JDK。這只是用來理解工作量的假設。調查對象仍包含全部 20 次建置。快取本身也可能源於先前的下載。

工程團隊應從可信的建置記錄整理實際取得的版本、下載時間、來源、檔案雜湊或映像檔 digest，以及使用該執行環境產生的發布成品。下載紀錄不足的情況下，把該批建置標為待核實，不要因為建置成功就視為安全。

有確定未受影響的既有版本時，可先保留已驗證的快取，以降低 CI 中斷影響。若完整性未確認，應隔離可疑成品。StepSecurity 也建議暫停從 packages.adoptium.net 進行 APT 新安裝與更新，直到發布憑證及套件庫內容確認無虞；API 已恢復不代表這項調查已完成。恢復建置前依官方公告確認金鑰輪替與下載路徑，再從已驗證來源取得 JDK。保留原始紀錄供後續比對，避免直接清空所有快取而失去調查線索。

## 如何驗證恢復後的建置？

可以在不持有部署憑證的獨立 Runner，用同一份 commit、鎖定的依賴及核實後的 JDK 重新建置。確認版本與預期來源相符，再執行單元及整合測試。若產物有可重現建置保證，可以進一步比較雜湊；若含時間戳或其他非確定性資料，則需採專案適用的比對方式，不應直接把任何雜湊差異判作入侵。

[actions/setup-java v6 文件](https://github.com/actions/setup-java#download-integrity-and-signatures) 說明，Temurin 下載檔案可啟用 `verify-signature: true`，簽章驗證失敗時會讓工作失敗。這個設定不會重新驗證 Runner 已有的 JDK；待下載來源與簽署金鑰確認可信之後，才適合在獨立 Runner 加上 `force-download: true` 重新下載與驗證。若供應商輪替簽署金鑰，需要另從可信官方資料核實新金鑰。

部署授權最後由獨立、受信任的發布流程判斷。也可參考[前一篇 Forgejo Actions 權限漏洞分析](/blog/forgejo-actions-pr-secrets-security/)，將外部測試工作和正式發布權限分離。

這次查核未下載或執行可能受影響的 JDK，亦未實測簽章驗證。建議現在先把現有 CI 的 JDK 安裝方式與實際版本列出來，追蹤 Adoptium 後續完整性調查結果，再決定哪些成品需要重新驗證。

## 參考資料

- [Adoptium 事件通報，2026-12-24](https://github.com/adoptium/infrastructure/issues/4634)
- [Adoptium Marketplace 官方事件通知](https://adoptium.net/en-GB/marketplace)
- [服務狀態](https://status.adoptium.net/)
- [StepSecurity 事件調查，2026-12-24](https://www.stepsecurity.io/blog/adoptium-ci-compromise-bot-accounts-release-secrets-azure-temurin)
