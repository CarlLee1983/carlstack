---
title: "OpenSSH 更換預設金鑰類型，CI 會受什麼影響？"
description: "OpenSSH 開發版把 ssh-keygen 的預設從 Ed25519 改成 ECDSA P-384。檢查產生金鑰、讀取公鑰與註冊到服務的三個步驟。"
publishDate: 2026-12-06T10:02:36+08:00
draft: false
featured: false
tags:
  - OpenSSH
  - 資安
  - CI/CD
series: 現代網路協定與 API 平台架構
seriesOrder: 37
cover: ../../assets/covers/openssh-keygen-default-key-type.webp
coverAlt: "淺綠工作墊上並排放著兩把造型不同的金屬鑰匙。"
---

假設部署工作先執行 `ssh-keygen`，下一步再把 Ed25519 公鑰上傳給服務。如果第一步靠預設值，第二步卻要求固定檔名或固定演算法，更新 Runner 映像就可能讓兩步對不上。新的金鑰有時還是會成功產生，錯誤到註冊時才出現。

OpenBSD 在 2026 年 12 月 3 日做了這項變更，[OpenSSH Portable 的提交](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8)於 12 月 5 日同步。未指定金鑰類型時，`ssh-keygen` 的預設由 Ed25519 改成 ECDSA；ECDSA 未指定長度時，也由 256 改成 384 位元。截至 12 月 6 日，[正式發行紀錄](https://www.openssh.org/releasenotes.html)仍以 10.6p2 為最新，不應預期每台機器現在就有新行為。

## 檔名固定，公鑰類型還是可能變

依 [10.6p2 的 ssh-keygen 手冊](https://github.com/openssh/openssh-portable/blob/V_10_6_P2/ssh-keygen.1)，`-t` 選金鑰類型，`-b` 選位元長度，`-f` 選輸出路徑。改版時要分開看：

- 如果未指定 `-t`，也沿用工具建議的路徑，下游可能找不到舊的預設檔名。
- 只指定 `-f` 時，檔案可以出現在原路徑，但公鑰第一欄會因類型改變。目的服務如果只接受特定類型，註冊才會失敗。
- 只指定 `-t ecdsa` 時，上游改過的預設長度仍會生效。如果接收端要求某一條曲線，就明寫 `-b`。

這次改的是新金鑰的產生方式。它不會改寫現有私鑰或 `authorized_keys`，也不表示每個 SSH 伺服器的驗證政策改了。提交未交代變更動機，不能拿它推定 Ed25519 已遭破解。即使改用 ECDSA P-384，也不等於完成 SSH 的後量子金鑰交換遷移。

## 用同一支檢查比對兩版 Runner

若團隊已經選定 Ed25519，CI 可以用短命測試金鑰確認 Runner 上的產物符合原規格。以下只在新的暫存目錄執行，不讀取既有金鑰，也不接觸遠端服務：

```sh
#!/bin/sh
set -eu
umask 077
work=$(mktemp -d)
trap 'rm -rf "$work"' EXIT

ssh-keygen -q -t ed25519 -N '' -f "$work/deploy-test"
key_type=$(awk 'NR == 1 { print $1; exit }' "$work/deploy-test.pub")
if [ "$key_type" != ssh-ed25519 ]; then
  printf 'Unexpected SSH public key type: %s\n' "$key_type" >&2
  exit 1
fi
printf 'Public key type: %s\n' "$key_type"
```

空密碼只用在這份用完就刪的測試金鑰，不拿它設定正式私鑰。在 Debian 的 OpenSSH 10.0p2 上，Ed25519 產物通過檢查。另產生 ECDSA P-384 試件，確認可由公鑰第一欄與指紋工具辨別。沒有建置 OpenSSH 開發版，也未連到真實部署服務。

CI 自己產生的測試金鑰符合規格，仍不能證明接收端會接受它。若註冊是部署的一部分，在兩版 Runner 跑完本地檢查後，再用測試帳戶驗證註冊與登入。輸出只留測試類型及結果，私鑰不寫進 CI 日誌或上傳成建置產物。已固定類型且使用既有金鑰的流程，這次沒有理由光為了追新預設而輪替。

## 查工作裡產生金鑰的地方

從 CI 工作、容器入口和維運腳本找 `ssh-keygen` 呼叫。對每一處記下期望的演算法、輸出路徑和接收端條件，再確認三者有沒有寫在同一份可審查的設定。發現一處用預設值時，先補這一處的產物檢查，再升級 Runner。

若正在處理的是 Alpine 上正在執行的 `sshd`，另看[密碼驗證漏洞與修補驗證](/blog/alpine-openssh-password-authentication-bypass/)。那是伺服器是否載入修補的問題，和這裡產生新金鑰的變更分開驗。
