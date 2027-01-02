# 2027-01-02 科技與 AI 快報查核紀錄

查詢窗口以台北時間 2027-01-01 10:00 至 01-02 10:00 為主；較早事件只在有後續公告或當日討論時列出。未把社群回報視為廠商確認。

## 正式選題

- **Foxit**：https://status.foxit.com/history/inci_EjaXR3OZucx42A ，原始頁 12/31 與 1/1 20:00 UTC 更新全文。eSign 確認未授權帳號存取、文件下載、部分 API 憑證使用；Admin Console 其他整合可能受影響；Microsoft 目錄同步撤銷舊及替代 secret，暫停直到官方許可；帳號登入 token 事件尚在處理。未公布完整規模或 CVE。先前 Exalate 文章著重同步服務跨平台停擺與回填，本次聚焦 eSign、目錄同步、SSO、應用程式 session 的不同核發端及撤銷驗證，互相延伸。參考 Microsoft 原始文件：https://learn.microsoft.com/en-us/entra/identity/users/users-revoke-access 、https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-ins 。
- **Zapier**：https://help.zapier.com/hc/en-us/articles/51564498263181-Security-Bulletin-December-31-2026-Unauthorized-access-to-internal-analytics-tool ，12/31 14:15 PT 初次公告、1/1 16:44 PT 增補發現日期與首次通知。查詢期間 3/30–7/27，12/28 發現、12/30 確認、12/31 通知。App Connections 未發現受影響證據，明文步驟須視為暴露；清理工具不涵蓋刪除／歷史版本。附 OWASP https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html 。文章著重於設定版本、連線 ID、執行授權及分析資料分離；不聲稱已知每把實際外洩金鑰。
- **Claude**：https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider 、https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude ，皆讀取全文。第一件 Sift，標題範圍涵蓋 web/Desktop 所有方案（2024/6–2026/12），Code web 2026/1–5、Code Desktop 1–12、Duet web/Desktop 9–12；非終端 Code、API 等指定產品的標題。包含部分 URL 資訊、限定手機位置資料；依廠商稱完整對話及 API request/response 未共享。第二件獨立 Desktop 12/15–27 測試（個人方案 App 使用者小於 10%，Team/Enterprise/API/CLI 不適用），已停用，更新移除程式碼；不混同版本。原始標準 https://opentelemetry.io/docs/security/handling-sensitive-data/#data-minimization 、https://opentelemetry.io/docs/specs/semconv/url/#sensitive-information （v1.46.0，URL 規範為 Development）、https://opentelemetry.io/docs/security/config-best-practices/#scrub-sensitive-data 。站內 PostHog 已討論 trace 內明文金鑰，今日改聚焦頁面 metadata 及第三方 SDK 直接出站。未對 Claude 帳號或應用實測。

三篇均為原創工程分析，測試條件為建議，未執行對外服務請求或重現資安事件。

## 其他摘要與限制

- CISA KEV 官方資料鏡像 https://github.com/cisagov/kev-data ，下載 JSON 版本 2026-12-31T16:00:17.7836Z / 1,883 筆；最近新增仍 HaloPSA CVE-2026-160777，已於 01-01 發文。GitHub Advisory https://github.com/advisories?query=published%3A%3E%3D2027-01-01 涵蓋多筆未審核通報；未以此推斷已利用。
- Codex GitHub issue https://github.com/openai/codex/issues/71902 ：12/31 提出，12/30 Linux ARM64 26.1218.102019／CLI 0.180.0-alpha.5.1 測試，4 筆 HTTP 200，資料為合成 fixture；不是官方確定的全面事件或服務端留存證明。未執行重現。HN https://news.ycombinator.com/front?day=2027-01-01 有討論。
- 台灣 MyData：12/31 行政院要求安全個別通知 https://www.ey.gov.tw/Page/9277F759E41CCD91/58a12669-14a5-4ff4-afac-9edda9b431d8 ；12/30 戶政公告 https://www.ris.gov.tw/info-liferay/app/channel/newsDetail/26364299 ，換統號與換發實體證件有不同條件。未查任何個人資料，未把規劃紙本通知寫成已寄送。
- TRELLIS.3 論文提交 12/30 18:43 UTC https://arxiv.org/abs/2612.49085 ；1/1 HN 討論，研究展示 https://microsoft.github.io/TRELLIS.3/ ，研究用途限制，不宣稱可商用或已安裝使用。
- GitHub Trending https://github.com/trending （全語言，當次 1/2 台北查詢） NVIDIA/SkillEvaluator 顯示新增 177 stars，README https://github.com/NVIDIA/SkillEvaluator ，評估技術、資料與 CI；不當作當日新版本。X 公開搜尋未取得內容。
- 另修正昨日 Agent Sprite Forge 文章描述，保留原發布日期，明確區分指定非物件圖層錯誤及省略 layer 時回退首個物件圖層，依 https://github.com/0x0funky/agent-sprite-forge/blob/v1.2.2/skills/generate2dmap/scripts/export_godot.py#L481-L503 。

以 main e71640c3fb0b7c5080822ce711b88bb9e7d7ff91 查重三個主來源、穩定 ID、產品名、相關主題及研究文件；新增內容主軸不同，AI Agent 系列接續 145、146。未更動日常系統設計系列。
