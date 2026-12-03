# Django 12 月安全更新

- 查核日：2026-12-03（台灣時間）。一手來源為 [Django 12/2 安全公告](https://www.djangoproject.com/weblog/2026/dec/02/security-releases/)及 [快取鍵前綴文件](https://docs.djangoproject.com/en/5.2/topics/cache/#cache-key-prefixing)。
- 以 CVE-2026-125673、公告 URL、作者 Jacob Walls、版本與 Django 快取搜尋本文、來源目錄與佇列。10 月篇是不同發布批次，保留並連結。
- 文章重點是升級後清除／隔離舊回應。測試方案只用正常請求，不重現漏洞。Django、CDN 與 Redis 未端到端實跑。

- 系列：現代網路協定與 API 平台架構第 36 篇。封面為正式生圖工具原創 1280 × 720 WebP，已檢查全幅與 16:10、4:3 卡片裁切。
