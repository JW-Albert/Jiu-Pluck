# 部署與開機啟動

以下腳本尚未在實機上驗證，專案也未經公開部署審查。

## deploy.sh

**執行前請先備份 `backend/app.db`。** 這個腳本會：

1. 以 apt 安裝 Python、Node.js 與 npm。
2. 刪除並重建 `backend/venv`，再安裝套件。
3. **刪除 `backend/app.db` 並建立空的資料庫，所有使用者與活動資料隨之消失。**
4. 建置前端到 `frontend/dist`。

它只適合第一次安裝。更新既有環境時請改用：

```bash
(cd backend && source venv/bin/activate && pip install -r requirements.txt)
(cd frontend && npm install && npm run build)
```

後端啟動時會建立缺少的資料表，但不會修改既有資料表的欄位。

## 啟動腳本

`boot/start_production.sh` 同時啟動：

- 後端：Uvicorn，4 個 worker，連接埠 8000
- 前端：`vite preview`，連接埠 5173

任一方結束時，腳本會停止另一方並退出。`vite preview` 是用來預覽建置結果的工具，正式環境建議改以網頁伺服器提供 `frontend/dist`，並將 `/api` 轉送到後端。

## systemd

```bash
sudo ./boot/setup_service.sh
sudo journalctl -u jiu-pluck -f
```

腳本會把目前的專案路徑寫入服務檔、安裝到 `/etc/systemd/system/`、設為開機啟動，再詢問是否立即啟動。執行前需先安裝好後端套件與前端套件。
