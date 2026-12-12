---
title: "PAN-OS 的 SAML 修補版本與升級驗收"
description: "Palo Alto 更新 CVE-2026-0342 的修補表。整理如何對照 PAN-OS 維護分支、驗證備援與正常登入，以及處理尚未排除的事件。"
publishDate: 2026-12-12T10:02:22+08:00
draft: false
featured: false
tags:
  - 資訊安全
  - 事件應變
series: 現代網路協定與 API 平台架構
seriesOrder: 38
cover: ../../assets/covers/pan-os-saml-hotfix-verification.webp
coverAlt: "兩台帶有狀態燈的藍色網路設備並排放在淺色底座上。"
---

同一對 PAN-OS 防火牆，主機和備機可能跑不同的 hotfix。遇到 SAML 弱點時，升完第一台只知道第一台更新了；備機接手後能不能登入，還得在維護時段另查。CVE-2026-0342 的修補也不能只記「12.1 已更新」，因為同一個主要版本下有多條維護分支。

[Palo Alto 的公告](https://security.paloaltonetworks.com/CVE-2026-0342) 在 2026 年 12 月 9 日發布、12 月 11 日更新修補表。原廠列為高嚴重度（CVSS 4.0：8.3），看過對未修補且未採緩解措施的 PAN-OS 設備的利用嘗試。美國 CISA 在 12 月 10 日收入 [KEV 目錄](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?search=CVE-2026-0342)，加州 [Cal-CSIC 12 月 11 日公告](https://www.caloes.ca.gov/wp-content/uploads/CSIC_Cyber_Advisory_Improper-Signature-Validation-Vulnerability-in-Palo-Alto-Networks-PAN-OS.pdf#page=1)也列了時序。以下以公告與一般維運場景說明，未在實機安裝或測試。

## 用完整版本號查修補分支

這次問題在 SAML 驗證功能。原廠指出，受影響的是執行 PAN-OS 的 PA-Series、VM-Series 防火牆與 Panorama，也針對 Prisma Access 列了獨立處理說明；Cloud NGFW 不受此漏洞影響。盤點時先填設備實際執行的版本、是否用 SAML、登入入口的使用者，以及是否有備援節點。只看管理平台上的設備名稱，不能確定某個入口用哪一份驗證設定。

以 12 月 11 日公告的 Solutions 表為準，這幾個版本的處置不同：

- 12.1.2 至 12.1.4 維護線：對照 12.1.4-h16，或原廠表列的 12.1.11-h1 升級路徑。
- 11.2.8 至 11.2.10 維護線：對照 11.2.10-h20，或原廠表列的 11.2.16-h4 升級路徑。
- 11.2.11 至 11.2.13 維護線：11.2.13-h7 在同一版公告仍標 12 月 16 日預計推出；若等不了，可依相容性與升級指南規劃公告列出的 11.2.16-h4 路徑。

完整清單見原廠表。不同維護線各有修補版本，版本字串較大不代表已修好。用 Prisma Access 時看原廠同頁的託管升級及通知說明，不照搬自管防火牆的操作。

## 驗收正常登入和備援接手

若窗口還沒到，依原廠 [Workarounds and Mitigations](https://security.paloaltonetworks.com/CVE-2026-0342#workarounds-and-mitigations) 盤點可用的緩解條件，例如限制管理面及 User-ID Authentication Portal 的來源。原廠也列出改用非 SAML 驗證的選項；若採用，先安排已驗證可用的替代管理登入，再依團隊原有變更流程套用。管理介面存取已受限，也不代表 VPN 或其他登入入口已處理。

以一對備援防火牆為例，變更紀錄應留三組證據：每台節點實際執行的版本和角色；原本就允許的一般使用者與管理員各自能走完登入及登出；若有核准且可安全切換，備機接手後重跑同一份清單。無法在窗口內切換就留待驗，不寫成「兩台已驗收」。正常登入只驗證業務流，無需在正式環境做漏洞重現。

## 事件調查另開一筆

如果有暴露期間，請事件應變人員依既有程序保存登入、系統與管理日誌；重啟、維護模式或異常登入可作為調查線索，不單憑一筆就下結論。修補完成的證據是版本和正常服務能核對，事件調查需要另一套證據。兩者可以並行，不能互相結案。

維護單先放進實際的節點與登入入口，讓下一班同事能接著查。其他 SAML 設備的分工可對照 [NetScaler 的 SAML 應變案例](/blog/netscaler-cve-2026-88779-saml-kev-remediation/)；版本表不要跨產品套用。
