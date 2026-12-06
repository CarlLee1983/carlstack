# 2026-12-06 工程快報查核

- 去重範圍：CarlStack main `5b798f75830818bb24cb21dd2d22f14c9e3c622d`、草稿文章、研究紀錄、佇列及開啟的 PR（0）。精確 main 上一筆部署 47466021813 成功，內容是 12/5 快報的兩篇文章。
- OpenSSH Portable [提交 5b63da2](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8)：作者時間 12/3 08:40 UTC，同步提交 12/5 09:43 UTC。差異只有預設類型與 ECDSA 預設位元長度，不推論背後原因。比對 [正式發行紀錄](https://www.openssh.org/releasenotes.html)與 [10.6p2 的工具手冊](https://github.com/openssh/openssh-portable/blob/V_10_6_P2/ssh-keygen.1)。系列接第 37 篇，和既有 Alpine 伺服器驗證漏洞不同。
- 測試範圍：Debian OpenSSH 10.0p2。正文的暫存金鑰腳本實際通過；替代試件檢查到 `ecdsa-sha2-nistp384` 與 384 位元。沒有執行開發版、真實登入或部署服務。
- 封面：原創生圖，淺綠底黑墨版畫，兩把不同輪廓鑰匙，WebP 1440 × 810，人工核對全尺寸縮圖、4:3 裁切與替代文字。
- 快報補查：[CISA 官方 KEV 資料鏡像](https://github.com/cisagov/kev-data/blob/develop/known_exploited_vulnerabilities.json)讀到 12/4 18:49 UTC 版本，最新三項為前一輪已報的 Azure APIM 與兩項 PingIDM。沒有把廠商公告或 PoC 當成實際利用。台灣 TWCERT/CC 的 ShadowCloud 公告無核實新進展。
- mcpfs 是值得後續動手測的題目，但 [GitHub 初始提交](https://github.com/openai/mcpfs/commit/48b359f59fb58b7d679594d42dadaa205fd2e62c)在 12/1 UTC；12/5 是 HN 討論，非新版本。未為補篇數而發文。
