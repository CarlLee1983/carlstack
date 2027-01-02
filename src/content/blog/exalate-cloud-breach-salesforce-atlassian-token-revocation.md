---
title: "Exalate Cloud 12 月 16 日遭未授權存取，Atlassian、Salesforce、Zendesk 停用 app 並撤銷 token，工單同步停擺"
description: "Exalate 官方狀態頁 12 月 19 日更新指出，12 月 16 日未授權方存取 Exalate Cloud hosting 環境一部分，12 月 17 日識別事件並關閉已識別存取路徑。Atlassian、Salesforce、Zendesk 預防性暫時停用 Exalate app 並撤銷相關 access tokens，Jira Cloud、Salesforce、ServiceNow、Zendesk 同步目前不可用，廠商未公布根因、暴露客戶數與被存取資料。"
publishDate: 2026-12-20T09:12:15+08:00
draft: false
featured: false
tags: [資安, 供應鏈, SaaS 整合]
cover: ../../assets/covers/exalate-cloud-breach-salesforce-atlassian-token-revocation.svg
coverAlt: "深色幾何封面圖，標示 Exalate Cloud 12 月 16 日未授權存取、Atlassian 與 Salesforce 與 Zendesk 停用 app 並撤銷 token，箭頭由 Exalate Cloud 指向各平台同步停擺。"
---

## Exalate 在 12 月 16 日遭未授權存取，官方 12 月 19 日更新仍在調查

Exalate 是跨平台同步工具，用於 Jira Cloud、Salesforce、ServiceNow、Zendesk、Azure DevOps、GitHub、Freshdesk 與 Freshservice 等系統之間的工單與案件同步。[Exalate 官方狀態頁](https://status.exalate.com/incidents/l5vdzxzzg0pr) 12 月 19 日 12:15 CET 更新指出，12 月 16 日未授權方存取 Exalate Cloud hosting 環境的一部分，12 月 17 日 Exalate 識別事件、關閉已識別的存取路徑，並直接通知受影響客戶，調查仍在進行中。主來源沒有公布根因、存取持續時間、被存取的客戶數量，也沒有公布被存取資料的種類與數量。

Atlassian、Salesforce 與 Zendesk 已預防性暫時停用 Exalate app，並撤銷相關 access tokens；Jira Cloud（含 Forge 版）、Salesforce、ServiceNow 與 Zendesk 同步目前不可用。[Exalate 官方狀態頁](https://status.exalate.com/incidents/l5vdzxzzg0pr) 同時指出，12 月 19 日至 20 日週末排程維護期間，所有 Exalate Cloud nodes（含其他 connectors）同步不可用，且沒有確認的恢復時間。次級來源 [timhowland.com 12 月 19 日整理](https://timhowland.com/daily/2026-12-19-cve/) 記載，Salesforce 於 12 月 18 日停用 connected app、移除 marketplace listing，並撤銷所有 access tokens 與 refresh tokens；Atlassian 先撤銷已遭入侵的 tokens，之後全面停用；Exalate Classic 5.39.1 hotfix 於 12 月 18 日釋出。次級來源同時指出，根因、暴露客戶數與被存取資料尚未公開。

這組事實的處置含義很直接。第一，事件落點在 Exalate Cloud hosting 環境，不在單一客戶的 Jira 或 Salesforce 設定，單一客戶改密碼無法處理供應商端存取。第二，三家平台採取停用 app 與撤銷 token 的動作，代表平台端不願在調查完成前繼續信任既有授權關係。第三，同步停擺已經發生，業務影響不需要等資料外洩結論才成立。第四，資料是否被存取、存取到哪些客戶，仍是未知欄位。未知不能寫成已外洩，也不能寫成未外洩；能寫的只有廠商已確認未授權存取、已關閉已識別路徑、調查未結束。

## 整合型 SaaS 把多個平台的寫入權限集中在 integration user 與 token

Exalate 這類同步工具的正常運作方式，是在每個平台取得一組授權身分，再以該身分讀取一邊的工單欄位、寫入另一邊。實務上，這組身分常被稱為 integration user，權限範圍通常涵蓋專案或物件的讀取、建立、更新、留言與附件處理，實際範圍依客戶設定而異。同步工具的價值來自跨平台寫入能力，風險也來自同一能力：授權身分能寫的欄位，攻擊者取得 token 後也能寫；授權身分能讀的案件內容，攻擊者取得 token 後也能讀。此段是依同步工具運作方式所作的機制說明，不代表本次事件已證實 token 被竊取或被用於讀取客戶資料，官方狀態頁沒有公布這一點。

token 集中是第二層風險。單一客戶若同時串接 Jira Cloud、Salesforce 與 Zendesk，三個平台的授權關係都經由同一個供應商的 Cloud 環境運作。推論是，供應商端 hosting 環境遭未授權存取時，暴露面不以單一平台為界，而以供應商集中保管或集中使用的授權材料為界；平台端撤銷 token，正是為了切斷這條集中信任路徑。Atlassian 先撤銷已遭入侵的 tokens、之後全面停用的順序，來自次級來源整理；Salesforce 撤銷所有 access tokens 與 refresh tokens，也來自同一整理。兩家平台的動作範圍不同，判讀時不能互相替代：撤銷所有 token 是全面切斷，撤銷已識別的 compromised tokens 後再全面停用，則顯示處置範圍在事件進展中擴大。推論是，平台端在 12 月 18 日前後掌握的資訊，已經超出單一 token 異常的程度；此推論的依據是停用範圍擴大，官方與次級來源都沒有公布平台端判斷的完整依據。

integration user 的權限設計決定損害上限。若 integration user 只被授權特定專案、特定物件類型與必要欄位，token 遭濫用時的讀寫範圍受該授權限制；若 integration user 具備管理員等級或跨專案讀取權限，範圍隨之擴大。事件發生後逐一盤點每個平台的 integration user 權限，比泛稱「已受影響」或「未受影響」更有用。盤點項目至少包含：授權身分名稱、所屬專案或物件範圍、可讀欄位是否含客戶聯絡資訊與附件、可寫操作是否含刪除與權限變更、token 類型與到期方式、最後一次正常同步時間。這些欄位決定後續 audit log 檢視的範圍，也決定恢復授權時是否應順便收窄權限。

## 12 月 16 日存取、17 日識別、18 日平台停用，間隔決定檢視起點

時間軸只包含已公布的日期。12 月 16 日，未授權方存取 Exalate Cloud hosting 環境一部分。12 月 17 日，Exalate 識別事件、關閉已識別存取路徑、直接通知受影響客戶。12 月 18 日，依[次級來源整理](https://timhowland.com/daily/2026-12-19-cve/)，Salesforce 停用 connected app、移除 marketplace listing、撤銷所有 access tokens 與 refresh tokens，Exalate Classic 5.39.1 hotfix 同日釋出，Atlassian 在先撤銷 compromised tokens 後全面停用。12 月 19 日 12:15 CET，[官方狀態頁](https://status.exalate.com/incidents/l5vdzxzzg0pr)更新現況；12 月 19 日至 20 日週末維護期間，所有 Exalate Cloud nodes 同步不可用。

存取與識別之間隔一天，識別與平台全面停用之間再隔一天。判讀這段間隔時要分清三件事。其一，12 月 16 日是已公布的存取日期，不是已證實的入侵起點；官方沒有公布未授權方何時首次進入、存取持續多久。其二，12 月 17 日關閉的是「已識別」存取路徑，措辭本身保留了尚有未識別路徑的可能，調查進行中也支持這個保留。其三，平台停用發生在識別之後，代表 12 月 16 日至平台撤銷 token 完成之前，既有授權關係處於需要檢視的窗口。廠商指引要求持續檢視 12 月 16 日起的 audit logs，起點與存取日期對齊，理由正在於此。

檢視起點不能只用 12 月 16 日零時硬切。若 audit log 保存期限允許，往前多看數日正常活動，能建立 integration user 的正常行為基線：通常同步的專案、物件數量、執行時段、來源特徵。沒有基線，12 月 16 日之後的每一筆同步紀錄都難以判斷正常或異常。反過來說，往前檢視發現更早的異常時，不能自行認定與本次事件有關，只能記錄時間、操作與物件，交由廠商 support 與平台端比對。時間軸判讀的停止點也很清楚：官方公布根因與存取窗口之前，任何「攻擊者在某時讀取了某類資料」的說法都超出證據。

## 同步停擺的業務後果先發生，資料外洩欄位仍是未知

影響範圍要拆成兩欄。第一欄是已確認的可用性影響：Jira Cloud（含 Forge 版）、Salesforce、ServiceNow、Zendesk 同步目前不可用，12 月 19 日至 20 日維護期間所有 Exalate Cloud nodes（含其他 connectors）同步不可用，沒有確認恢復時間。工單同步停擺的直接後果，是兩邊系統的狀態、留言與欄位更新不再自動一致。客服在 Zendesk 回覆的進度不會自動出現在 Jira，工程在 Jira 更新的修復狀態不會自動回到 Salesforce 案件。停擺時間越長，兩邊資料分歧越大，恢復同步時需要處理的衝突越多。哪些欄位以哪一邊為準、停擺期間人工補登的內容如何避免被舊資料覆蓋，必須在恢復前先定規則，不能等同步重啟後再處理。

第二欄是未確認的機密性影響：根因、暴露客戶數、被存取資料均未公開。受影響客戶已獲直接通知，這是官方陳述；沒有收到通知的客戶，不能僅憑未收到通知就認定未暴露，因為通知範圍與送達狀態未公開，調查也未結束。正確的內部紀錄寫法，是把狀態分成三類：已收到廠商直接通知、尚未收到通知但使用受影響 connector、未使用 Exalate Cloud。三類狀態對應不同的檢視強度與對外溝通措辭。對客戶或合作夥伴說明時，只能陳述已確認事項：供應商確認 12 月 16 日未授權存取、平台已停用 app 並撤銷 token、同步停擺、調查進行中。涉及自身資料是否被存取時，證據不足就寫證據不足，不用「應無影響」這類無法驗證的安撫句。

Exalate Classic 5.39.1 hotfix 於 12 月 18 日釋出，來自次級來源整理。Classic 與 Cloud 的部署型態不同，hotfix 的存在不能推論 Cloud 環境已修復，也不能推論 Classic 客戶與 Cloud 事件無關；公開資料沒有交代 hotfix 修補內容與本次存取的關係。使用 Classic 的組織應依廠商管道確認版本適用範圍，使用 Cloud 的組織則以狀態頁與直接通知為準，兩條處置線不要混寫。

## audit log 檢視要找無法解釋的活動，正常同步噪音是主要誤判來源

廠商指引要求持續檢視 12 月 16 日起 audit logs 中 Exalate integration user 無法解釋的活動，並通報 support。[官方狀態頁](https://status.exalate.com/incidents/l5vdzxzzg0pr)同時提醒防範釣魚，Exalate 不會索取 credentials、tokens 或 passwords；IoC 在 Trust Center，於 NDA 下提供。檢視工作的核心，是從大量正常同步紀錄中挑出無法用正常業務解釋的操作。正常同步的特徵通常包括：操作對象落在既有同步範圍內的專案與物件、欄位變更與另一邊的更新對應、數量與時段符合平日模式、操作類型以建立與更新為主。無法解釋的活動則包括：存取同步範圍外的專案或物件、大量讀取或匯出型操作、刪除操作、權限或設定變更、非工作時段的集中活動、與任何已知工單更新對不上的寫入。

誤判風險主要來自三個來源。第一，同步停擺與維護期間累積的待同步變更，在部分恢復或人工操作時可能集中出現，數量異常不等於攻擊。第二，管理員在事件期間自行輪替憑證、調整權限、測試連線，這些操作若共用 integration user 或未留下變更紀錄，會與異常活動混在一起；事件期間所有人工操作都應記錄時間、操作者與目的，供 log 比對時排除。第三，不同平台 audit log 的欄位粒度不同，某些平台只記錄寫入不記錄讀取，log 中沒有讀取紀錄不能證明沒有讀取發生。檢視結論因此要寫明涵蓋範圍：檢視了哪個平台、哪段時間、哪個 integration user、log 是否包含讀取事件。沒有寫明涵蓋範圍的「未發現異常」，證據價值很低。

通報 support 時，附上具體紀錄比附上結論有用：時間（含時區）、平台、integration user、操作類型、物件識別碼、來源資訊（若 log 有提供）、與正常基線的差異點。IoC 於 NDA 下在 Trust Center 提供，表示指標比對需要走廠商管道，公開檢視無法完成全部比對；內部檢視先挑出無法解釋的活動，再與廠商提供的 IoC 交叉確認，順序不能倒置。釣魚防範要同步執行：事件期間以 Exalate 或平台名義要求提供 credentials、tokens、passwords 的訊息，一律不提供，並透過官方管道查證；廠商已明寫不會索取這些資料，任何索取行為都與官方指引衝突。

## 不要解除安裝 app，憑證輪替依平台逐一執行並留紀錄

廠商指引明確要求不要解除安裝 app 或 package，理由是停用期間無法重新安裝，此更新取代先前指示。解除安裝看似切斷風險，實際後果是恢復時缺少可重新授權的既有安裝，設定與同步對應關係可能需要重建，停擺時間被進一步拉長。正確動作是保留安裝狀態，等待平台恢復 app 與廠商恢復同步，再依指引重新授權。官方同時指出，恢復時可能需要重新授權，組織應預先確認誰持有各平台的管理權限、重新授權需要哪些核准，避免恢復通知到達時卡在權限申請。

其他平台的憑證處理依先前更新執行，次級來源整理如下：GitHub 重新授權；Azure DevOps 更換 client secret 或 PAT；Freshservice 與 Freshdesk 發行新 API key；ServiceNow 設定新 OAuth client secret 並撤銷舊 token。輪替順序建議依暴露程度與業務關鍵性排定：先處理權限範圍最大、涵蓋客戶資料最多的 integration user，再處理其餘 connector；每個平台輪替完成後，記錄舊憑證撤銷時間、新憑證建立時間、操作者與驗證結果。只建立新憑證而未撤銷舊憑證，輪替不算完成；只撤銷舊憑證而未確認同步設定指向新憑證，恢復時會出現連線失敗。ServiceNow 同步目前不可用，但憑證輪替仍可先行，兩件事不衝突。

恢復後的驗證要分段進行，不能以「同步燈號變綠」作為完成標準。第一段驗證授權：重新授權後確認 integration user 身分與權限範圍符合盤點結果，權限過寬者在重新授權時收窄。第二段驗證單筆同步：挑一筆低風險測試工單，確認建立、欄位更新、留言同步在兩邊正確出現，且沒有重複建立。第三段處理停擺期間累積變更：依事先定好的欄位優先規則，決定回填同步的範圍與順序，人工補登內容與自動回填衝突時以人工紀錄為準或逐筆確認，不能讓舊狀態覆蓋停擺期間的最新進度。第四段擴大恢復：分批放行專案或物件類型，每批觀察 audit log 是否出現無法解釋的活動，再放行下一批。任一段驗證失敗，停在該段處理，不跳段擴大。

## 何時改用人工交接與凍結變更，停止規則先寫下來

同步恢復時間未確認，組織需要預先寫明的停止規則，而不是每天憑感覺決定。第一條規則關於人工交接：當同步停擺跨過一個完整工作日，或關鍵案件的狀態分歧已影響對客戶的回覆承諾時，改用人工交接流程，指定單一系統為權威來源，另一邊只作唯讀參考，交接內容以固定格式記錄時間、案件編號、狀態與下一步。人工交接的紀錄同時是恢復回填的依據，格式不一致會讓回填成本倍增。

第二條規則關於凍結變更：停擺期間凍結同步規則、欄位對應與 integration user 權限的非必要變更，只允許憑證輪替與安全處置類操作。理由是恢復驗證需要穩定的設定基線，停擺期間改動對應規則，恢復後出現的異常將無法區分是事件影響、回填衝突還是設定變更造成。第三條規則關於對外承諾：在廠商公布確認恢復時間之前，不對客戶承諾同步恢復日期，只承諾人工處理的回覆時限。第四條規則關於升級：audit log 出現無法解釋的刪除、權限變更或大範圍讀取時，立即通報廠商 support 並保留 log 原始紀錄，同時把該平台的 integration user 權限降至最低或停用，業務便利讓位於證據保存與損害控制。

事件結案條件同樣要先寫明。同步恢復不等於事件結案；結案至少需要廠商公布根因與存取範圍、平台 app 恢復狀態明確、各 connector 憑證輪替與重新授權完成、12 月 16 日起 audit log 檢視完成且無法解釋活動已通報並獲得回覆、停擺期間資料分歧處理完畢。任一項未完成，內部狀態維持事件處理中。在此之前，這起事件能確認的結論只有四點：Exalate Cloud hosting 環境 12 月 16 日遭未授權存取，12 月 17 日識別並關閉已識別路徑，三家平台停用 app 並撤銷 token，同步停擺且恢復時間未定。根因、暴露客戶數與被存取資料，仍待廠商調查公布。

## 來源

- 主來源：[Exalate 官方狀態頁事件更新（12 月 19 日 12:15 CET）](https://status.exalate.com/incidents/l5vdzxzzg0pr)
- 次級來源：[timhowland.com 12 月 19 日整理](https://timhowland.com/daily/2026-12-19-cve/)

延伸閱讀：[Foxit 資安事件與第三方整合憑證撤銷](/blog/foxit-integration-credential-revocation/)，區分簽署 API、目錄同步和登入工作階段的處置方式。
