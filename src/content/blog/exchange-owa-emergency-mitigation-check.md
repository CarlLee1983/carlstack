---
title: "怎麼確認每台 Exchange 都套用了 OWA 緊急緩解？"
description: "Exchange OWA 漏洞 CVE-2026-145693 已遭利用。12 月安全更新不含永久修補。逐台核對 M2.1.0、封鎖清單和瀏覽器例外。"
publishDate: 2026-12-08T10:02:11+08:00
updatedDate: 2026-12-09T10:04:54+08:00
draft: false
featured: false
tags: [資安, 漏洞修補, 維運]
cover: ../../assets/covers/exchange-owa-emergency-mitigation-check.webp
coverAlt: "三個郵件分類槽各收著一封信，其中一個槽的琥珀色卡榫仍然打開。"
---

公司有三台對外提供 Outlook on the web（OWA）的 Exchange，前面由負載平衡器分流。登入一次成功，只能說那次請求抵達的節點有回應；和三台都套用了緊急緩解，是不同的事。尤其之前為了移除舊漏洞的緩解而把它封鎖的節點，這次不會自己補上。

Microsoft 於 2026 年 12 月 6 日公告 [CVE-2026-145693](https://msrc.microsoft.com/update-guide/en-US/advisory/CVE-2026-145693)，[CISA 在 12 月 7 日將它列入 KEV](https://github.com/cisagov/kev-data/blob/develop/known_exploited_vulnerabilities.json)；[加拿大資安中心也發布警示](https://www.cyber.gc.ca/en/alerts-advisories/microsoft-security-advisory-av26-1236)。這個漏洞影響自架 Exchange Server 的 OWA，[CERT-EU 評為 CVSS 9.3](https://cert.europa.eu/publications/security-advisories/2026-023/)。Exchange Online 不受影響。依 [Microsoft Exchange 團隊 12 月 7 日更新](https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588)，Exchange SE 的正式安全更新仍待發布；已停止支援的 2016 與 2019 不會獲得正式修補。

[Exchange 團隊 12 月 8 日的更新公告](https://techcommunity.microsoft.com/blog/exchange/released-december-2026-exchange-server-security-updates/4579442)確認，當月的 Exchange SE 安全更新**不含 CVE-2026-145693 的永久修補**，仍須保留緩解。更新單分兩欄記：12 月安全更新的安裝結果，以及每台的 M2.1.0 狀態。節點重開後先確認 Exchange 服務正常，再重查緩解狀態才放回流量。

## 逐台確認，而不是只測入口

先從資產清單列出所有承載 OWA 的節點，包含平時不承接流量的備援機。每台留下四個欄位：完整版本、是否在服務、M2.1.0 是否已套用、是否被封鎖。最後再記錄證據的擷取時間，方便交班知道看到的是新結果還是昨天的截圖。

[Microsoft Learn 的 Emergency Mitigation Service 文件](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/post-installation-tasks/security-best-practices/exchange-emergency-mitigation-service)與 CERT-EU 都提供狀態查核方式。核對 Exchange Management Shell 的 `MitigationsApplied` 與 `MitigationsBlocked`，再與 Microsoft Exchange Health Checker 的 EEMS 報告比對。結果矛盾或還拿不到資料的節點，先標「未驗證」；不要把它併進已緩解台數。

Microsoft 指出，啟用 EM Service 且更新到 2026 年 6 月或之後適用版本的 Exchange SE，才有這次的自動緩解途徑。若節點離線或無法使用 EM Service，可按原廠公告使用最新版 Exchange on-premises Mitigation Tool（EOMT）。這裡要以**最新原廠公告和手上的工具版本**為準：CERT-EU 的初版示例沿用五月的 CVE 參數，Microsoft 12 月 7 日更新版則直接列本次的 CVE 參數。不要把不同時間點的文件混成一份指令。

## 用正常使用流程驗收

這次使用 Content Security Policy（CSP）緩解。Internet Explorer 與 Edge 的 IE 模式不受保護。應另盤點瀏覽器相容模式；若組織仍保留舊模式，不能將該路徑列為已防護。

驗收不用重現漏洞。用合成帳號確認正常登入、收信、寄信與切換節點；再核對 Microsoft 列出的已知副作用，例如列印行事曆、內嵌圖片及已發佈行事曆。重要功能有退化時，先記錄影響與原廠替代作法，不要為了消掉告警直接撤銷緩解。

一張交接表應能回答：「三台中哪兩台驗證完了？哪一台因為沒回報仍是未知？瀏覽器例外交給誰處理？」正式更新發布後另開修補驗收，依原廠指示檢查完整 build、節點回流和暫時規則是否該撤。**已緩解不是已修補，已修補也不能回頭否定過去的可疑存取。** 如已有異常跡象，另保留相關紀錄並交由事件應變流程處理。

本文核對公開文件與版本條件，未操作真實 Exchange 或測試漏洞。
