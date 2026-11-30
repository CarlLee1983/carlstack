# PHP 8.2 支援截止查核

- 查核時間：2026-11-30 Asia/Taipei。PHP 官方期限 https://www.php.net/supported-versions.php ：8.2 安全支援截止 2026-12-31；8.3 及 8.4 分別到 2027 與 2028 年底。
- https://adamgreenough.net/blog/wordpress-php-versions/ ：近期獨立調查，原文方法列出熱門外掛調查日 11/28；流量分布僅供脈絡，未外推比例或安全受影響數。
- https://wordpress.org/about/requirements/ ：PHP 8.3 以上為建議，與最低可運作版本分開。https://developer.wordpress.org/plugins/wordpress-org/how-your-readme-txt-works/ ：從 WordPress 5.8 起讀外掛主 PHP 檔標頭，Requires PHP 是最低版本。
- https://getcomposer.org/doc/03-cli.md#check-platform-reqs ：檢查執行中的環境，忽略 config.platform。
- https://access.redhat.com/security/updates/backporting ：不同供應商的回補與上游版本號分開看，不為個別套件背書。
- 既有 `php-november-security-runtime-verification` 仍屬當月修補，本文範圍是支援截止與升級相容。沒有重現安全漏洞，沒有操作實際站點或做效能比較。
