# PaperCut 資安事件修補與入侵調查

- 12/29 維護者完整公告（12/30 17:10 AEDT 更新）https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/，少數原先對外暴露的設備遭利用，未確認每一項漏洞皆曾用於同一事件，尚無確認修補後下一波。NG/MF 全平台，26.0.8/25.0.15，<=24 無舊分支修補；Hive、Pocket、Mobility Print、Print Deploy 排除。
- CISA 官方鏡像 https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json 2026-12-30T15:51:05.4745Z，1882 項；新增 94182（1/2，forensicTriage Yes）、160616（1/13，No）、160618（1/13，No）、160619（1/2，Yes）。四項 ransomware use Unknown；期限 2027 年，適用美國聯邦機關。
- 本文聚焦升級與入侵調查分工，涵蓋安全配置及回歸驗收；未安裝或實測。基準 65f6c07d5b80e27d941fa88f1399753441b3b76a 查 PaperCut、CVE、來源、主題無既有文章。
- 封面由正式 imagegen 原創產生，1536×1024 WebP，已目視全尺寸和 4:3 中央裁切；無品牌字樣。
