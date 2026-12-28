# mise 開發 Agent 的執行環境

- 查核：2026-12-28 Asia/Taipei；24 小時快報。
- 原始來源：[v2026.12.20 Release](https://github.com/jdx/mise/releases/tag/v2026.12.20)，GitHub Release ID 499557789，published_at 2026-12-27T13:11:00Z。版本標籤日期不等於 release 時間。
- [mise exec](https://mise.jdx.dev/cli/exec.html)、[mise trust](https://mise.jdx.dev/cli/trust.html)。Release 的 Added / Coding agent plugins 及 Fixed / Deferred pruning 說明核對。
- OpenCode、Pi 的 Bash integration 與 Codex 等 Skill 不可混為同一強制機制。外掛本身不自動信任或安裝；一般 CLI exec 在設定允許時仍可能安裝缺少的工具，子程序 PATH 亦可能優先使用 shims 前原有路徑。trust 文件列出一般模式的簡單設定例外、非 Agent 指令自動信任、worktree 與 paranoid mode 差異。保留既有 lockfile、權限與沙盒，不主張 mise 能替代安全隔離。
- 去重：main ccc9a20dfe8d97fe7e3ab7506b0ba211dfa3624f，文章/研究/佇列以 mise、mise.toml、來源 URL、主題與版本詞搜尋，無相同主題；既有 Agent 資料庫授權邊界供延伸閱讀，AI Agent 工程化系列 142。
- TOML 和驗收方案僅依文件整理，未安裝新版 mise 或實際跑五種 Agent 外掛。
- 封面：原創 imagegen，桌面俯拍、三組工具盤連接設定卡；1536×864 WebP，全圖及中央 4:3 卡片裁切目視核對。
