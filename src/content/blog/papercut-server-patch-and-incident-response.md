---
title: "PaperCut 資安事件的修補與入侵調查"
description: "2026 年 12 月 30 日 CISA 將四項 PaperCut 漏洞列入 KEV。整理 NG/MF 受影響版本、功能相容性、掃描與列印權限，以及部署更新和事件調查的驗收。"
publishDate: 2026-12-31T10:10:20+08:00
draft: false
featured: false
tags: [資安, 系統設計, API 整合]
cover: ../../assets/covers/papercut-server-patch-and-incident-response.webp
coverAlt: "灰白桌面上的辦公室印表機、空白紙張及封存的設備證據箱。"
---

PaperCut NG/MF 是企業、學校等組織使用的列印管理系統。維護者 2026 年 12 月 29 日發布[安全公告](https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/)，指出收到少數對外開放的 PaperCut 伺服器遭攻擊報告，並確認多項弱點可組合造成 Application Server 遠端程式碼執行。

12 月 30 日 [CISA KEV](https://github.com/cisagov/kev-data) 新增四項 PaperCut 漏洞，這是修補公告後的新進展。原廠並未證實公告中的每項漏洞都曾於同一事件遭利用，也未公布所有受害環境細節。

## 受影響版本及優先處置

Windows、Linux 和 macOS 上的既有 PaperCut NG/MF 版本需要核對：

- 26.x 至 26.0.7：升級至 26.0.8。
- 25.x 至 25.0.14：升級至 25.0.15 或依需求遷至 26.0.8。
- 24.x 及更早版本：此次公告未提供同分支修補，依升級需求遷移至 26.0.8。

原廠將 PaperCut Hive、Pocket、Mobility Print 和 Print Deploy 排除在這份公告影響範圍外。若暫時無法升級，維護者建議持續封鎖包括反向代理在內的網際網路入口，內部連線也限定於可信使用者和裝置，並且安排儘早升級。

KEV 的 12 月 30 日版資料新增：

- CVE-2026-94182：Release Station 驗證弱點，涉及未授權取得有效 token。KEV 標記需要鑑識分流。
- CVE-2026-160616：外部 API 對低權限帳號的管理設定操作檢查不足，官方 CVSS 4.0 為 7.1。
- CVE-2026-160618：MF 設有 scan-to-folder 功能、且攻擊者有必要的 API 權限等條件下，可能在應用程式帳號可寫的目錄寫入非預期檔案。官方 CVSS 4.0 為 5.9。
- CVE-2026-160619：MF 裝置整合在特定條件下會處理不可信的序列化資料；若能將不當檔案放在敏感位置，可能導致程式碼執行。官方 CVSS 4.0 為 9.2，KEV 標記需要鑑識分流。

標記需鑑識分流的兩項漏洞（94182、160619）的美國聯邦適用機關處置期限是 2027 年 1 月 2 日，160616、160618 是 1 月 13 日。這些日期是美國要求適用機關的處置期限，不是企業應等待到最後一天的建議時間。原廠 12 月 30 日 17:10 AEDT 更新指出，尚未確認修補發布之後的下一波攻擊。

## 企業列印系統的權限設計

列印管理系統要處理使用者帳號、列印工作、掃描目的地、裝置整合及服務設定。部分操作可能讀取文件內容或寫入檔案，服務帳號因而容易累積很廣的權限。

假設一家虛構企業設有多個部門的印表機及掃描工作站。業務人員應能取回自己的列印工作，但不能修改應用程式設定。掃描工作站可寫入指定資料夾，不需要新增程式、修改應用程式安裝目錄或部署插件。

設計時可將掃描檔案的可寫位置與應用程式檔案分開，讓服務帳號只得到處理這些工作的必要權限。管理 API 必須由伺服器核對身分及操作授權；不應接受客戶端自行指定的角色或權限。對會影響後續執行的設定及外掛，應獨立核准並保存修改紀錄。

這些原則適用於其他文件、報表與影像處理服務，也能限制多項弱點相互影響時的範圍。PaperCut 本身的可配置權限仍應依原廠加固文件核對。

## 升級後確認列印流程

原廠要求同時升級 Application Server、Site Servers，並更新 secondary print servers。各安裝採同一發行分支。尤其要閱讀 [升級前檢查清單](https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/#steps-to-upgrade)，位於獨立電腦的 Release Station 若未完成 12 月 10 日公告的加固步驟，升級後可能無法連線。

在非正式環境可使用合成帳號及空白測試文件，保留以下結果：

- 應用程式、各站點及次要列印伺服器實際版本一致。
- 每個部門原有的受控列印、放行、掃描流程可運作。
- 一般使用者不能修改站點或安全設定，掃描工作只能寫到核准路徑。
- 原有自訂卡號處理 script 已經依新版本規則核准，而不是重新放寬所有路徑。
- 網路出口與管理入口的限制保持有效。

上述是建議驗收，未安裝 PaperCut 或執行測試，也沒有在任何真實企業主機進行漏洞驗證。

## 入侵調查獨立於升級

既有裝置有可能在更新前受到攻擊。原廠提供的檢查方向有非預期帳號或管理員權限、非預期掃描設定及 Site Server、異常插件、日誌遭修改及服務重新啟動等。依事故應變流程保存日誌、備份與其他證據，並由資安人員評估是否需要隔離、重建和憑證輪替。

若有入侵跡象，原廠建議保全目前的備份，重建 Application Server，再回復到未出現可疑活動前的乾淨備份。恢復前應評估備份是否可信，避免把遭變更的檔案或帳號一起復原。

工作紀錄可分兩張驗收單：一張記錄版本升級及正常業務流程，另一張記錄網路暴露歷史、入侵指標、鑑識範圍與恢復判定。更新版本已通過並不表示調查可以直接結案。

延伸閱讀：[跨系統 API 授權](/blog/mydata-api-authorization/)。

來源：[PaperCut 12 月 29 日公告](https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/)、[CISA KEV 官方資料庫](https://github.com/cisagov/kev-data)、[CISA 官方 JSON 鏡像](https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json)。
