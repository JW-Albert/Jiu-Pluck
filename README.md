# Jiu-Pluck

給想約同學出門的大學生：填好課表就能看到自己的空堂，用邀請碼開私人房間揪團投票，或建立公開活動讓其他人報名。後端是 FastAPI 與 SQLite，前端是 React 與 TypeScript。

> 目前是原型。私人房間、投票與課表可以使用；行事曆同步尚未實作，公開活動列表有已知錯誤，見[限制](#限制)。

## 快速開始

需要 Python 3.11 以上與 Node.js。先建立設定檔：

```bash
git clone https://github.com/JW-Albert/Jiu-Pluck.git && cd Jiu-Pluck
cp ENV/.env.example ENV/.env
```

編輯 `ENV/.env`：把 `APP_SECRET_KEY` 換成隨機字串，並把 `SMTP_HOST` 改成空值。`SMTP_HOST` 為空時不會寄信，驗證碼直接印在後端的終端機。

啟動後端：

```bash
cd backend && python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

在另一個終端機啟動前端：

```bash
cd frontend && npm install && npm run dev
```

開啟 <http://localhost:5173> 註冊。在 Apple Silicon 的 Mac 上，後端會因缺少 `greenlet` 而無法啟動，請先執行 `pip install greenlet`。

以模擬資料測試：在 Python 3.11 上以 FastAPI 測試用戶端走過註冊、驗證、登入、建立與加入房間、投票、公開活動與空堂查詢；前端已完成 `npm run build`。瀏覽器畫面、真實寄信、Discord 通知與部署腳本尚未驗證。

## 架構

```mermaid
flowchart LR
    B[瀏覽器<br/>React] -->|/api，由 Vite 代理| R[backend/app/api<br/>路由]
    R --> V[backend/app/services<br/>業務邏輯]
    V --> D[(SQLite)]
    V -->|驗證碼| M[SMTP 或終端機]
    V -->|新活動、投票| W[Discord Webhook]
```

| 目錄 | 用途 |
| --- | --- |
| `backend/app/` | API、資料模型與業務邏輯 |
| `frontend/src/` | 頁面、元件與 API 用戶端 |
| `ENV/` | 環境變數範本與實際設定 |
| `boot/` | 正式環境啟動腳本與 systemd 服務 |

## 關鍵設計決策

**用 Email 驗證碼登入，不設密碼**
- 問題：揪團工具使用頻率低，密碼容易忘記，也多一份保管責任。
- 選擇：登入時產生 6 位數驗證碼，10 分鐘內有效且只能用一次；登入後以 JWT 維持狀態。
- 代價：正式環境必須有可用的 SMTP，寄信失敗就無法登入。

**私人活動用投票，公開活動用報名**
- 問題：熟人之間要先喬時間，陌生人的活動則是時間已定、只需確認人數。
- 選擇：私人活動隸屬於房間，成員回覆 yes、no 或 maybe；公開活動有固定時間，使用者加入或退出。
- 代價：兩種活動共用一張資料表，部分欄位只對其中一種有意義。

**課表模板需經管理員審核**
- 問題：各校節次時間不同，全部由開發者維護並不實際。
- 選擇：使用者可提交模板，管理員核准後才公開；沒有選模板時採用內建的八節時間。
- 代價：需要有人處理審核。

## 限制

- **公開活動列表：** 只要存在任何公開活動，一般使用者開啟列表就會得到 500，因為回應缺少必要欄位。管理員走另一段程式，不經過這個查詢。
- **行事曆：** Google Calendar 尚未實作；Apple Calendar 只會加密保存憑證，不會測試連線。兩者都不會同步任何活動。
- **候選時間：** 後端支援私人活動的多個候選時間，但前端沒有輸入欄位，送出的一律是空清單。
- **Discord：** 只在房間有新活動或投票時通知，而且 Webhook 只能透過 API 設定，沒有畫面。
- **依學校篩選：** 公開活動的 `school` 參數沒有作用。
- **`run.sh`：** 全新環境下會建立虛擬環境，卻不會安裝 Python 套件，請依上方步驟手動安裝。
- **`deploy.sh` 會刪除資料庫 `backend/app.db`**，已有資料時請勿執行，見[部署說明](docs/deployment.md)。
- 沒有自動化測試與資料庫遷移，也未經公開部署審查。

## 文件

- [設定](docs/configuration.md)
- [部署與開機啟動](docs/deployment.md)
- [開發說明](docs/development.md)

## 授權

[MIT](LICENSE)
