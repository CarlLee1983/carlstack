---
title: "從 mypy 換到 ty 1.0 的 CI 驗收"
description: "用一個訂單狀態檢查重現 mypy 外掛規則在 ty 1.0 未被執行的情況，再用相同 commit 的雙跑結果決定何時切換 CI。"
publishDate: 2026-12-02T10:09:02+08:00
draft: false
featured: false
tags: [開發工具, 技術選型, CI/CD]
repositoryUrl: https://github.com/astral-sh/ty
cover: ../../assets/covers/ty-mypy-ci-migration.webp
coverAlt: "薄荷綠桌面上兩張深藍與淡黃的打孔薄片交疊，中間有一個紅色圓形。"
---

把 CI 裡的 `mypy` 換成 `ty check` 後，第一次綠燈只能說明新工具沒找到會讓步驟失敗的問題。如果團隊用 mypy 外掛守住框架型別或業務規則，還得知道哪一條規則在新工具裡繼續生效。

Astral 在 2026 年 12 月 1 日發布 [ty 1.0](https://astral.sh/blog/ty-1.0)。[發布紀錄](https://github.com/astral-sh/ty/releases/tag/1.0.0)列了泛型求解與型別推論的改進。Astral 另列 OpenAI 內部搬遷的速度中位數改善 24 倍、尖峰記憶體用量降低 73%。那組數字來自它自己的環境；要估你家 CI 少等幾分鐘，得用同一份程式和同一種 runner 量。

## 一條外掛規則怎麼從 CI 消失

假設出貨流程只接受 `pending` 和 `shipped`。舊程式的公開函式收 `str`，團隊用 [mypy 的函式外掛](https://mypy.readthedocs.io/en/stable/extending_mypy.html#current-list-of-plugin-hooks)攔下其中一個不合法的字串。以下三個檔案放在同一目錄。

`shipping.py`：

```python
def set_status(status: str) -> None:
    pass


set_status("archived")
```

`mypy.ini`：

```ini
[mypy]
plugins = status_plugin.py
```

`status_plugin.py`：

```python
from mypy.nodes import StrExpr
from mypy.plugin import FunctionContext, Plugin


def check_status(ctx: FunctionContext):
    arg = ctx.args[0][0] if ctx.args[0] else None
    if isinstance(arg, StrExpr) and arg.value == "archived":
        ctx.api.fail("archived is unavailable for this workflow", ctx.context)
    return ctx.default_return_type


class StatusPlugin(Plugin):
    def get_function_hook(self, fullname: str):
        if fullname == "shipping.set_status":
            return check_status
        return None


def plugin(version: str):
    return StatusPlugin
```

在 Linux、Python 3.12.16 的隔離環境，安裝 `mypy==2.1.0` 與 `ty==1.0.0`。執行 `mypy shipping.py` 得到外掛的 `[misc]` 診斷，結束碼 1；`ty check shipping.py` 則通過，結束碼 0。用另一個檔案把字串 `"3"` 傳給接收 `int` 的函式時，兩套工具都回 1。這場實驗檢查的是一個 mypy 外掛是否繼續執行，沒有測框架整合或效能。

這個出貨案例可以把限制寫回函式簽章。將 `shipping.py` 換成：

```python
from typing import Literal


def set_status(status: Literal["pending", "shipped"]) -> None:
    pass


set_status("archived")
```

用只含 `[mypy]` 的 `mypy-plain.ini` 關掉範例外掛，再執行 `mypy --config-file mypy-plain.ini shipping.py` 和 `ty check shipping.py`。這次兩個指令都會攔下 `archived`；改呼叫 `set_status("shipped")` 則都通過。型別檢查只涵蓋靜態程式；若狀態來自 HTTP 或佇列，仍要在輸入邊界檢查值。

## 在同一個 commit 比對兩套結果

既有 mypy 步驟先保留為必須通過的檢查。新增 ty 報告步驟，固定兩套版本、Python 目標、依賴鎖檔與檢查目錄，讓結束碼跟報告一起留下。不要只比較告警數：mypy 的 `arg-type` 和 ty 的 `invalid-argument-type` 在範例裡指的是同一處問題。逐筆用路徑、程式位置與規則意義核對，另列因外掛、忽略設定或 import 搜尋路徑不同而只出現在一邊的項目。ty 的 Python 版本與搜尋路徑可對照[設定文件](https://docs.astral.sh/ty/reference/configuration/)。

我會用一筆故意寫壞、一筆正常的案例守住每條必保規則。若框架外掛替 ORM 或動態產生的欄位補型別，先拿實際會出錯的欄位或呼叫驗收。不是每種外掛都適合改成 `Literal`；牽涉動態資料時，可讓現有檢查繼續守那個套件，或改以公開型別宣告和測試補上缺口。

**切換條件：保留的規則都能在錯誤樣本失敗、正常樣本通過，才把 ty 升為必須通過的檢查。** 先挑一個套件試跑。確認診斷差異有交代後，再紀錄同一 runner 上冷跑與有快取的時間，決定是否擴到全 repo。
