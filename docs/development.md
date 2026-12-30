# 開發說明

## 後端結構

| 目錄 | 內容 |
| --- | --- |
| `backend/app/api/` | 路由 |
| `backend/app/services/` | 業務邏輯與外部服務 |
| `backend/app/models/` | SQLAlchemy 模型 |
| `backend/app/schemas/` | 請求與回應格式 |
| `backend/app/core/` | 設定、資料庫與登入 |

後端啟動後，完整的 API 清單在 <http://localhost:8000/docs>。

## 資料庫

資料表在啟動時以 `create_all` 建立，並寫入一份預設課表模板與 `ADMIN_EMAIL` 指定的管理員。`requirements.txt` 雖然包含 Alembic，但 repo 內沒有遷移腳本；修改模型欄位後，既有資料庫需要手動調整。

## 設定 Discord Webhook

只有房主可以設定，目前沒有對應的畫面：

```bash
curl -X POST http://localhost:8000/api/rooms/<房間 ID>/webhooks \
  -H 'Authorization: Bearer <存取權杖>' \
  -H 'Content-Type: application/json' \
  -d '{"url": "<Discord Webhook 網址>"}'
```

## 尚未完成

- Google Calendar 的 OAuth 與同步
- Apple Calendar 的 CalDAV 連線與同步
- 私人活動候選時間的輸入畫面
- 公開活動依學校篩選
- 自動化測試與資料庫遷移
