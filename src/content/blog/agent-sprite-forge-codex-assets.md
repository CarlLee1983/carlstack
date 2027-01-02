---
title: "Agent Sprite Forge 的遊戲素材製作與驗收"
description: "Agent Sprite Forge v1.2.2 新增 Codex plugin 並修正地圖物件圖層及 GIF 時間。以角色動畫和地圖匯入為例，整理素材規格、付費路徑及遊戲引擎驗收。"
publishDate: 2027-01-01T10:09:00+08:00
updatedDate: 2027-01-02T10:04:51+08:00
draft: false
featured: false
tags: [AI 工程化, 開源專案, 技術選型]
series: AI Agent 工程化與工作流實戰
seriesOrder: 144
cover: ../../assets/covers/agent-sprite-forge-codex-assets.webp
coverAlt: "三張透明卡展示同一像素角色的站立、奔跑與攻擊姿勢，旁邊是分層的森林橋梁地圖。"
repositoryUrl: https://github.com/0x0funky/agent-sprite-forge
---

做 2D 遊戲時，角色圖能生成得很漂亮，匯進遊戲引擎後卻可能出現腳底滑動、動作切換時角色跳位，或樹冠被畫在橋的下方。這些問題涉及素材格式、動畫資料和引擎的匯入規則，單純提高角色立繪的精緻度無法解決。

[Agent Sprite Forge v1.2.2](https://github.com/0x0funky/agent-sprite-forge/releases/tag/v1.2.2) 於台灣時間 2027 年 1 月 1 日 03:33 發布。[作者的 CHANGELOG](https://github.com/0x0funky/agent-sprite-forge/blob/v1.2.2/CHANGELOG.md) 新增 Codex plugin 安裝方式、可明確指定 Gemini 的影片生成路徑，並修正 Godot / LDtk 的物件圖層、GIF 播放次數與累計時間，以及素材技能安裝紀錄。

## 角色動作應交付哪些檔案

Agent Sprite Forge 的[素材套組文件](https://github.com/0x0funky/agent-sprite-forge/blob/v1.2.2/docs/sprite-sets.md) 將工作拆成角色定稿、各動作的生成、有效畫格選取、圖像與透明邊緣整理，最後才匯出引擎可使用的格式。

以一個虛構的俯視角冒險遊戲角色為例，先定一套小範圍素材規格：

- 角色 ID 與參考圖：同一套衣著、比例和配色。
- idle、walk、attack、hurt：各自的影格、每格時間與循環行為。
- Pivot 統一對應角色落腳點；有必要時另設道具或效果的錨點。
- 攻擊動畫的命中時間放進事件資料，由遊戲規則判定傷害，視覺播放本身不決定傷害。
- 素材 atlas 與描述檔一起保存，並記錄生成工具版本、來源、授權及原圖。

這樣同一角色可以出現在新地圖，也能替換單個受擊動作，無須重新生成整套角色。工具支援 Aseprite JSON、PNG atlas，以及 Godot SpriteFrames；使用 Phaser 或 PixiJS 時，可從對應的 atlas 與 JSON 讀取畫格與 metadata。仍要依目前使用的遊戲引擎版本調整匯入。

## Codex plugin 和生成路徑

v1.2.2 的 [README](https://github.com/0x0funky/agent-sprite-forge/blob/v1.2.2/README.md#quickstart) 提供在 Codex 安裝 plugin 的方式，安裝後需要開啟新 session。工程團隊可以先檢視該 tag 的 marketplace 設定和技能內容，確認它會使用哪些路徑、執行哪些指令，再決定是否採用；不要讓正在維護正式專案的 Agent 直接安裝未審閱的第三方技能。

[路徑與 API key 文件](https://github.com/0x0funky/agent-sprite-forge/blob/v1.2.2/docs/routes-and-keys.md) 說明支援已登入的本機 CLI 及設定好的 API。Gemini Omni 1.2 Flash 的影片路徑必須明確指定，預設自動選擇不採用這條影片路徑。其他已配置的付費路徑可能被選用，文件也說明可以設定總費用或呼叫次數上限，以及查看每次生成紀錄。

在開始一批 20 個角色動作之前，先設定一個小批次的花費上限及可接受的輸出，再產生一個動作。若角色不符合規格，修正主圖或動作規格後再跑下一批。素材製作程式的 MIT 授權可查 [LICENSE](https://github.com/0x0funky/agent-sprite-forge/blob/v1.2.2/LICENSE)，README 另說明生成圖片、影片依各提供者條款處理。工具的程式授權不會自動取得他人角色或素材的權利。

## 地圖匯入與動畫驗收

v1.2.2 修復一項很容易漏掉的地圖問題。過去 Godot 與 LDtk 的輸出可能把不同物件都放進第一個物件圖層，驗證卻回報通過。現在工具會依指定圖層匯出。[v1.2.2 的物件圖層處理程式](https://github.com/0x0funky/agent-sprite-forge/blob/v1.2.2/skills/generate2dmap/scripts/export_godot.py#L481-L503) 顯示，有指定 `layer` 時，名稱不是物件圖層就會報錯；省略 `layer` 且存在物件圖層時，則會使用第一個物件圖層。作者表示已用 Godot 4.5.1、4.8 觀察橋與樹冠的實際場景，LDtk 編輯器尚未開啟驗證。

除了靜態檔檔名及圖層檢查，驗收還需要實際建立小場景。例如俯視角地圖的地面、橋面及樹冠應為獨立圖層。角色走過橋面時不可跳到樹冠上方，樹冠也不應阻擋角色通過；障礙與碰撞資料應和畫面吻合。切換角色方向時，落腳位置不應跳動。

動畫的驗收有兩條路徑。按照素材套組文件，PNG-only 套組先檢查 manifest，另檢視 atlas 和實際播放；若有 WebM 等編碼影片，才依文件使用影片解碼比對及驗證報告。對引擎而言，循環動作播放兩次和一次是不同結果。新版本修正 GIF 預覽循環次數及累計時間，不能取代遊戲本身的時間與事件測試。

建議製作一個只有一張小地圖及一個角色的測試場景，包含 idle、走動、攻擊完成後回到 idle 及受到攻擊的流程。把輸出版本、圖層順序和錄影保留。同時在桌機與預計支援的手機驗收素材的透明邊緣、清晰度、載入時間及角色移動，檢查是否需要縮小 atlas 或載入分批。

作者報告 1.2.1 和 1.2.2 對自有圖稿與片段生成的 3,015 張結果逐像素一致；這並未證明所有舊專案、新素材或引擎匯入都無問題。截至 2027 年 1 月 1 日，本篇已查核版本紀錄、素材與圖層文件，未安裝 plugin、未呼叫生成 API，也未實際匯入引擎。可保留這個小場景當成日後更新素材製作工具的回歸基準。
