<p align="center"><img src="docs/images/app-logo.png" width="96" alt="MCPL"></p>

# MCPL：Minecraft 模組整合包翻譯工具

把 Minecraft 整合包翻成**台灣繁體中文**的 Windows 工具。模組文字、FTB 任務、書本、腳本與光影選單一起翻，用語轉成台灣說法。套用前自動備份，隨時可以移除還原。

目前版本：**2.0.0**（代號 bonfire）

## 下載

- 官方網站：<https://mcpl.zeitfrei.uk>
- 或到本倉庫的 [Releases](https://github.com/KiziRay/minecraft-packlocal/releases) 下載 `MCPL-2.0.0.exe`

免安裝，單一執行檔，Windows 10／11（64 位元）。第一次執行時 Windows 可能顯示 SmartScreen 提醒，這是因為執行檔沒有付費的程式碼簽章。

下載後可以核對檔案指紋（SHA-256），每一版的指紋寫在該版 Release 的說明裡。

已經在用 1.0.x 的人：開啟舊版會看到更新提示，按更新即可。2.0 是全新重建，舊版的設定與翻譯紀錄不會帶過來。

## 怎麼用：四個步驟

| 步驟 | 做什麼 |
|---|---|
| 1. 檢查整合包 | 選整合包的資料夾，工具讀出可以翻譯的文字，告訴你有多少條、已經有中文的有多少 |
| 2. 翻譯 | 用你選的翻譯方式把還沒有中文的翻完，中途可以停、可以續 |
| 3. 補齊與校對 | 看結果、補翻沒翻到的、修改任何一句、統一同一個詞的譯名 |
| 4. 套用到遊戲 | 寫進遊戲資料夾並設定成繁體中文；原檔先備份，可以一鍵移除 |

<p align="center">
<img src="docs/images/step-1-scan.png" width="45%" alt="檢查整合包">
<img src="docs/images/step-2-translate.png" width="45%" alt="翻譯">
<img src="docs/images/step-3-quality.png" width="45%" alt="補齊與校對">
<img src="docs/images/step-4-apply.png" width="45%" alt="套用到遊戲">
</p>

## 翻譯方式

選一種你有的：

- **訂閱帳號**：你已經訂閱 Claude、ChatGPT、Gemini 或 Grok，並安裝了該公司的命令列工具
- **自訂 API**：用你自己的 API 金鑰，依用量計費
- **本機模型**：在自己的電腦上執行，免費、不用帳號，速度較慢、品質較普通
- Google Colab：預留，尚未開放

翻譯前會先用模組自帶的繁中、你自己的翻譯記憶與共享翻譯庫，只有真的沒有中文的才送去翻。

## 會翻什麼、不會翻什麼

**會翻**：Forge／NeoForge／Fabric／Quilt 模組的語言檔、FTB Quests 任務、Patchouli 等書本、KubeJS 與資料包裡的顯示文字、選單外觀設定、光影選單。

**不會翻**：

- 圖片與貼圖上的字
- 模組作者直接寫在程式裡的文字。這種文字不在語言檔，任何翻譯工具都換不掉。工具在檢查完成與結果頁會列出「可能有翻不到的英文」的模組
- 有數位簽章的模組檔（改了會失效，工具會略過）

不保證 100% 中文化。

## 社群功能

用 Discord 登入後可以使用：

- **共享翻譯庫**：大家翻過的句子互相沿用
- **翻譯包分享**：把整包或單一模組的譯文做成檔案分享給別人
- **聊天大廳**與**錯譯回報**

不登入（訪客）也能使用翻譯與套用。

## 自動更新

有新版時工具會在畫面上方提示。更新檔經數位簽章驗證，並核對大小與指紋後才會替換。

## 隱私與條款

- [隱私權政策](https://mcpl.zeitfrei.uk/privacy)
- [服務條款](https://mcpl.zeitfrei.uk/terms)

你的 API 金鑰只存在自己的電腦。診斷回報要你自己按下送出才會傳，內容會先遮掉路徑、使用者名稱與金鑰，不含原文與譯文。

## 問題回報與討論

- 工具內：設定 → 回報與診斷
- Discord：<https://discord.gg/zeitfrei>

## 關於這個倉庫

這裡只放說明文件與發佈檔，**不含原始碼**。2.0 的原始碼沒有公開。

## 授權

MCPL 以 [PolyForm Noncommercial License 1.0.0](./LICENSE) 提供：可以免費使用，不得用於商業用途。第三方聲明見 [NOTICE.md](./NOTICE.md)。

Minecraft 是 Mojang／Microsoft 的商標。本工具與 Mojang、Microsoft 以及各模組、整合包的作者沒有關聯；模組與整合包的名稱與內容屬於各自的權利人。
