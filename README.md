# 台灣高山極限長征路線庫（Alpine-Trekking）

台灣高山長征路線的靜態網站與路線產生工具，包含兩條主線：

- **中央山脈大縱走（29 天）**：勝光 → 藤枝，約 271 km，逐日分段距離／上河工時與 Leaflet 地圖（`central_mountain_range.html`，資料在 `assets/data/D1.json`～`D29.json`，D13／D19 為預備日）。
- **台灣百岳純徒步一筆書（96 天）**：富貴角 → 鵝鑾鼻，1,246 km、100 座百岳（`100peaks.html`，資料內嵌；分段摘要在 `itinerary_metadata.json`，由 `generate_100peaks.py` 產生）。

首頁為 `index.html`，`trail.html` 是路線圖展示，`trail_generator.html` 是路線產生器介面。

## 快速開始

純看網站只需要靜態伺服器：

```bash
python3 -m http.server 8000 --bind 127.0.0.1
# 開 http://127.0.0.1:8000/
```

需要路線產生 API 時，用統一伺服器（靜態檔案＋`/generate_trail`）：

```bash
pip install -r requirements.txt
python3 unified_server.py            # 預設 127.0.0.1:8000
```

`api_server.py`（8001）與 `trail_server.py`（5001）是早期版本，功能與 `unified_server.py` 重疊，保留供參考，新開發請以 unified 為準。所有伺服器預設只綁本機、debug 關閉；要對外開放請自行評估並加反向代理。

## 資料慣例

- 每個 `D*.json`：`waypoints`（依行進順序）、`segments`（from/to/distance km/time 分鐘）、`trackPoints1..n` 與 segments 1:1 對應、`metadata`（總距離／總工時）。
- 分段距離以軌跡實長為準，工時採上河文化標準；兩者來源不同，陡峭路段工時會顯得較長。
- `scripts/` 是重建各日軌跡的一次性腳本（OSM／Overpass 與 GPX 來源），`scripts/osm_trail_router.py` 是共用路由器。OSM bbox 快取（`assets/data/osm_bbox_cache/`）不進版本控制，執行腳本時會自動重建。
- `tests/` 放除錯與測試頁面，不屬於正式網站。

## 授權

尚未指定授權條款，著作權歸原作者所有；使用前請先取得同意。
