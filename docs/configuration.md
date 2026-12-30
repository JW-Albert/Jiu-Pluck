# 設定

後端從專案根目錄的 `ENV/.env` 讀取設定，路徑是相對於 `backend/`，因此請在 `backend/` 內啟動後端。放在 `backend/.env` 不會被讀取。

```bash
cp ENV/.env.example ENV/.env
```

| 變數 | 預設值 | 說明 |
| --- | --- | --- |
| `APP_ENV` | `dev` | 環境名稱 |
| `APP_SECRET_KEY` | 請自行設定 | 簽署 JWT，也用來加密已保存的 Apple 憑證；更換後既有的登入與憑證都會失效 |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `60` | 存取權杖的有效分鐘數 |
| `REFRESH_TOKEN_EXPIRE_DAYS` | `7` | 更新權杖的有效天數 |
| `DATABASE_URL` | `sqlite+aiosqlite:///./app.db` | 相對路徑以 `backend/` 為準 |
| `ADMIN_EMAIL` | 無 | 啟動時自動建立的管理員帳號，同樣以驗證碼登入 |
| `SMTP_HOST` | 無 | 空值代表不寄信，內容改印在終端機 |
| `SMTP_PORT` | `587` | |
| `SMTP_USERNAME`、`SMTP_PASSWORD` | 無 | 寄信帳號 |
| `SMTP_FROM` | 無 | 寄件人 |
| `SMTP_USE_TLS` | `true` | 使用 STARTTLS，通常搭配 587 |
| `SMTP_USE_SSL` | `false` | 使用 SSL 直連，通常搭配 465；範本中沒有列出，需要時自行加入 |
| `GOOGLE_CLIENT_ID`、`GOOGLE_CLIENT_SECRET`、`GOOGLE_REDIRECT_URI`、`GOOGLE_CALENDAR_SCOPES` | 見範本 | 保留給尚未實作的 Google Calendar，目前可以忽略 |

範本的 `SMTP_HOST` 是示範值，沒有清空或換成真實主機時，註冊與登入會因無法寄信而失敗。
