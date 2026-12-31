---
title: "Vite+ 套件管理器的下載來源與快取安全"
description: "從 CVE-2026-162118 與 Vite+ 1.12.0 修補，區分工具本身及專案依賴的 registry，整理開發機、CI 與 Coding Agent 的安全驗收。"
publishDate: 2026-12-31T10:07:56+08:00
draft: false
featured: false
tags: [開發工具, 資安, CI/CD, Node.js]
cover: ../../assets/covers/vite-plus-package-manager-registry.webp
coverAlt: "深藍背景上兩條套件下載路徑經過安全檢查裝置。"
repositoryUrl: https://github.com/voidzero-dev/vite-plus
---

在 JavaScript 專案裡，`package.json` 可以指定套件管理器版本，例如 pnpm。這讓開發機和 CI 容易採用同一版本。若工具鏈會依設定自動下載並執行套件管理器，下載來源也需要明確的管理者。

Vite+ 維護者 2026 年 12 月 24 日公布 [GHSA-wjh6-3hx9-jchm](https://github.com/voidzero-dev/vite-plus/security/advisories/GHSA-wjh6-3hx9-jchm)，12 月 30 日 GitHub Advisory Database 登錄 CVE-2026-162118，CVSS 3.1 為 7.0。受影響的是 Vite+ 0.1.0 至 1.11.1，修補版本為 1.12.0。這次公告所指的是 Vite+ CLI 的工具下載流程，與普通 Vite 開發伺服器是不同問題。

截至 12 月 31 日，已核對公告和正式版本，未重現漏洞，也未在真實 CI 或使用者專案執行測試。公開資料提供漏洞條件，沒有足以證實實際入侵的資訊。

## 為何 1.11.1 仍受影響

12 月 18 日的 [GHSA-9hp4-wvx6-pwcw](https://github.com/voidzero-dev/vite-plus/security/advisories/GHSA-9hp4-wvx6-pwcw) 說明，Vite+ 原先可能根據專案內的設定決定套件管理器下載來源。1.11.1 停止直接在這個流程讀取專案的 `.npmrc`。

後來的公告指出，若透過 npm 啟動 Vite+，npm 仍可能透過環境變數轉交專案指定的 registry。報告確認過 CLI 已安裝、指定版本的 pnpm 尚未快取且沒有獨立可信的完整性鎖定的情況。工具可能下載並執行非預期的程式碼，執行權限與目前使用者相同。

[1.12.0](https://github.com/voidzero-dev/vite-plus/releases/tag/v1.12.0) 在受管理的套件管理器下載流程排除 npm 轉交的 registry 環境變數。維護者仍提供 `VP_PM_REGISTRY` 及使用者、全域 npm 設定作為自訂來源的方式；一般專案依賴的 registry 設定也繼續生效。

這裡有兩種不同用途的網路連線：

- 工具鏈下載，例如取得實際將執行的 pnpm 版本。
- 專案依賴安裝，例如從企業內部 registry 取得私有套件。

讓專案指定第二種來源有其必要性。如果第一種來源也隨 repo 改變，就等同讓不熟悉的專案參與決定開發機會執行哪些程式。

## 開發環境的配置

假設團隊讓 Coding Agent 檢查外部 PR。每次任務會建立獨立 worktree，但共用使用者家目錄及套件管理器的快取。即使 Git 工作目錄互不干擾，工具 cache 仍可能被其他任務影響。

建議由可信的 CI 映像或工作區設定預先安裝工具鏈，版本與完整性資訊從受管理的來源取得。對新 repo，先用無發布憑證的隔離環境讀取設定及依賴清單，確認必要工具下載來源，再進入安裝階段。

熟悉的內部 repo 可以使用固定的私有 registry，也可讓已驗證的工具 cache 在相同信任範圍內重用。若把外部 PR、內部建置與正式發布共用一個可寫 cache，出事時會很難知道哪個工作曾寫入檔案。不同信任等級使用分開的 cache，比每次清掉所有快取更容易維持建置效能。

工具版本鎖定也有範圍。版本號只表示想要哪個版本，來自待審查 repo 的雜湊也沒有獨立的信任來源。建置環境應能追溯工具取得的位置、核對依據與實際執行檔。

## 升級後的驗收

官方建議升級 1.12.0 或後續版本。短期無法升級時，避免在不可信專案內透過 npm 啟動 Vite+。若已發生可疑的下載或執行，應獨立調查工作紀錄、快取來源與憑證使用情況。

這份驗收可使用沒有正式憑證的測試工作區、可信的測試套件與兩個預先核准的 registry，不需要製作惡意套件：

- 核對全域 CLI、CI 映像與實際執行工具的版本，避免只改專案的 lockfile。
- 分別執行工具尚未快取及已經快取的正常建置，記錄工具版本和下載來源。
- 驗證專案 registry 的設定只影響專案依賴，工具下載仍採用管理者設定的來源。
- 用不具正式憑證的工作區驗證相同命令，檢查正式發布流程所需的權限是否與一般工作分離。
- 對企業鏡像確認一般依賴下載功能沒有退化，並保留版本與來源的驗收結果。

既有的 [mise 工具鏈信任設定](/blog/mise-agent-toolchain-trust/) 談的是哪些專案設定能被信任。Vite+ 這次修補則涉及工具下載來源。可以在同一次 CI 改善中把兩項檢查納入，避免 Agent 在開始跑測試前就取得過大的執行權限。

## 下一次更新 CI 映像

把工具鏈版本、工具來源、工作區屬於哪個信任等級、cache 是否共用四項資訊列在 CI 設定的審查紀錄。驗收時至少保留冷快取與暖快取各一次正常建置的結果。這樣才能區分版本更新、來源改變，以及快取帶來的行為差異。

參考資料：[Vite+ 安全公告](https://github.com/voidzero-dev/vite-plus/security/advisories/GHSA-wjh6-3hx9-jchm)、[GitHub Advisory Database](https://github.com/advisories/GHSA-wjh6-3hx9-jchm)、[先前修補公告](https://github.com/voidzero-dev/vite-plus/security/advisories/GHSA-9hp4-wvx6-pwcw)、[v1.12.0](https://github.com/voidzero-dev/vite-plus/releases/tag/v1.12.0)。
