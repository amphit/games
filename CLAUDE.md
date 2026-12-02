# CLAUDE.md — amphit/games

> 每次任務開始前先讀本檔。規則有變動時，同步更新本檔。

## 專案用途
自然保育主題的網頁小遊戲（如「圈粉動物園」），由自然保育與環境資訊基金會製作，
發佈並嵌入到 Google Sites 網站「我就愛玩game啊」。
目標玩家：一般大眾與學生，多數用手機遊玩。

## 資料夾結構
```
/
├── CLAUDE.md          本檔（給 Claude 的工作守則）
├── README.md          專案簡介 + 遊戲清單
├── index.html         遊戲入口頁（列出所有遊戲，連到各資料夾）
├── shared/            （選用）共用 CSS/JS/字型，僅放真正被多款遊戲共用的東西
└── <game-slug>/       一款遊戲一個資料夾，slug 用小寫英文加連字號，例：fan-zoo
    ├── index.html     遊戲進入點（必須）
    ├── style.css
    ├── game.js
    ├── assets/        圖片、音效（壓縮過，單檔建議 < 500KB）
    └── README.md      遊戲說明：玩法、保育知識點、資料來源、素材授權
```

## 新增遊戲的規則
1. 技術：純 HTML / CSS / JavaScript，不需建置步驟（no build）。需要函式庫時用固定版本的 CDN，或直接放進該遊戲資料夾。
2. 每款遊戲自成一個資料夾，彼此不互相依賴（共用的才放 `shared/`）。所有路徑用**相對路徑**。
3. 手機優先：`<meta name="viewport" content="width=device-width, initial-scale=1">`，支援觸控，在 360px 寬度不跑版、不出現橫向捲軸。
4. 必須能在 iframe 內正常運作（Google Sites 嵌入）：不依賴 `alert/confirm` 彈窗、不開新視窗、不需登入；`localStorage` 要包 try/catch。
5. 介面文字用繁體中文（台灣用語）。
6. 保育知識內容須附資料來源（出處名稱 + 網址），寫在遊戲 README 或遊戲內「資料來源」區。
7. 圖片、音效需確認授權並在遊戲 README 註明；不使用來源不明素材。
8. 新增遊戲後：更新根目錄 `index.html` 與 `README.md` 的遊戲清單。
9. Git：在 `claude/*` 分支開發，開 PR 給瑞賓審，不直接推 main。

## 部署方式
- GitHub Pages：從 `main` 分支根目錄發佈（repo 已啟用 Pages）。
  - 網址格式：`https://amphit.github.io/games/<game-slug>/`
  - PR 合併進 main 後約 1–2 分鐘自動更新。
- Google Sites「我就愛玩game啊」：編輯頁面 →「插入」→「嵌入」→「依網址」貼上遊戲網址
  （或用「嵌入程式碼」放 `<iframe src="..." width="100%" height="700">`），發佈網站。
- 上線前檢查：手機實機或 360px 模擬器測試、iframe 內測試、所有連結與素材載入正常。
