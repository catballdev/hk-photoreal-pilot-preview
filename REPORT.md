# 香港飛行遊戲「實景畫質」試點報告 — Photomesh 串流驗證

- 日期：2026-11-27
- 專案目錄：`~/workspace/hk-photoreal-pilot/`（獨立試點，冇郁 `hk-sky-flight` 同 `hk-geodata-pilot-v2a`）
- 試點頁：`index.html`（CesiumJS 1.124）＋ `server.js`（本地靜態＋反向代理，原因見第 3 節）
- 背景依據：`~/workspace/research_notes/hk-geodata-for-flight-game-20261127/report.md`

---

## 1. 用咗邊個串流端點

**地政總署「三維可視化地圖（方格形式模型）」API（Tile-based / photomesh）**，端點由 CSDI 官方 API 文件頁（`portal.csdi.gov.hk/csdi-webpage/apidoc/3d-visualisation-map-api`）頁面原始碼直接攞到：

```
https://data.map.gov.hk/api/3d-data/3dtiles/f2/tileset.json?key=3967f8f365694e0798af3e7678509421
```

（key 係官方文件頁公開俾開發者嘅範例 key；條款：5 GB/s 頻寬、100 並發上限＋Fair Usage Policy，見研究報告第 4 節。）

實測 tileset 結構：
- 根 tileset 係 **3D Tiles 1.1**（11 KB，curl 直攞 200，約 2.3 s），下面 17 個子 tileset；
- 子層實際內容係 **3D Tiles 1.0 風格 b3dm**（由 OSGB 轉換嘅痕跡：`Tile_+096_+240_L19_0000.b3dm` 呢類命名），入面嵌 **glTF 2.0 + KTX2 相片紋理 + `KHR_materials_unlit`** — 即係真・航空攝影測量網格（photomesh），唔係貼圖假樓。
- CesiumJS 可以原封不動串流佢，唔使自己轉換。

對照（同批官方串流，今次冇做主測）：
- 無紋理模型：`…/api/3d-data/3dtiles/t_bi_f1/tileset.json?key=…`
- 3D Spatial Data（建築／基建）：`…/api/3d-data/3dsd/WGS84/building/tileset.json?key=…`

## 2. 試點頁做到咩

- CesiumJS（本地 npm 版 1.124，唔經 Ion、橢球地形、關閉底圖 — photomesh 本身包地形建築）載入維港 photomesh tileset；
- 鏡頭初始位置維港西口上空（114.128, 22.288, 170 m）向東望；
- tiles 載齊（或 90 秒安全開關）後自動沿預設航道西→東飛：西九龍／中環 → 灣仔 → 北角／紅磡 → 鯉魚門（114.232, 22.292），高度 145–180 m，全程約 150 秒一圈循環；
- HUD 即時顯示：tileset 就緒時間、第一幀時間、tile 載入事件數、pending/processing、已串流 MB、FPS、鏡頭座標；
- 署名行（條款硬性要求）：「三維實景模型資料來源：地政總署，經空間數據共享平台（CSDI）提供。© 地政總署，香港特別行政區政府。」

## 3. 測試方法同環境限制（先講明，數字先有意義）

- 測試環境：本 VM（1.5 共享 vCPU）＋ Playwright headless Chromium，WebGL 行 **SwiftShader 軟件渲染** — 同真手機／桌面 GPU 完全唔同世界，**FPS 數字唔可以 extrapolate 去真機**。
- VM 嘅 headless Chromium 直連唔到外網（egress proxy CONNECT 對瀏覽器失敗，`ERR_TUNNEL_CONNECTION_FAILED`），所以先有 `server.js` 本地反向代理（`/hk3d/` → 官方端點）同本地 Cesium build。**真用戶瀏覽器可以直接打官方端點**，代理只係測試基建，唔係產品架構。串流數字以 server 代理計數為準（頁面 Resource Timing 有 150 條上限會低估，已核實）。
- 冇做任何壓力測試，全部係正常試玩級流量；冇下載大型數據集（只經串流按需攞 tile，另加 2 塊各約 54 KB 嘅 b3dm 做離線分析）。

## 4. 實測結果

| 指標 | 實測 | 備註 |
|---|---|---|
| tileset.json 就緒 | **5.0–5.9 s**（三輪分別 5.41 / 5.0 / 5.89 s） | 經本地代理＋VM egress；含 Cesium 啟動 |
| 第一幀 render | **5.9–6.9 s** | postRender 首次觸發 |
| 首批 tile 載入事件 | ≤15 s 內已有 11 次 | CDP 輪次 t=15 s 樣本 |
| 起始視角 tiles 載齊（pending=0、processing=0） | **約 173 s**（SSE 64，飛行途中達成） | SwiftShader 處理隊列係瓶頸，唔係網絡 |
| 串流量（SSE 64 粗 LOD） | **9.4 MB / 65 個請求**（約 3 分鐘，飛咗大半條維港） | server 代理實計 |
| 串流量（SSE 32） | **19.5 MB / 117 個請求**（約 106 s 樣本，未載齊） | 細緻一級，流量約雙倍起跳 |
| 串流量（SSE 16，遊戲級細緻度） | 8.8 MB / 61 請求（116 s 時點，仍在載入中，processing 積壓 29） | 未完成全程，總量會更高 |
| 已載 tiles（SSE 64 輪） | tileLoad 事件 64 次；`statistics.numberOfLoadedTilesTotal` 41；視錐內 tiles 總數 1,946 | |
| 場景規模（SSE 64） | 選中三角形 18,218；幾何 4.75 MB；**紋理 15.94 MB** | 紋理係 photomesh 嘅重量主體 |
| 鏡頭航跡 | 114.128 → **114.228**（22.293, 177 m） | 一輪入面飛到接近鯉魚門，航道邏輯驗證 OK |
| FPS（headless） | **≈0（遠低於 1 fps）** | SwiftShader＋1.5 vCPU＋tile 解碼（Draco/KTX2）塞爆主線程；**唔代表真機表現**，見第 6 節 |

**畫質描述**（老實分開講）：Cesium 畫面截圖喺呢個環境影唔到（見第 5 節），畫質判斷來自 (a) tile 內容結構實證：b3dm 內嵌 glTF 單一網格＋**KTX2 相片紋理**（粗 tile 28 KB 紋理／965 頂點；細 tile 42 KB 紋理／390 頂點一小塊）＋ unlit 材質，即航空相片直接貼上真地形真建築網格；(b) 同一套數據就係 Open3Dhk（3d.map.gov.hk）俾公眾睇嗰套像真模型。喺 145–180 m 高度沿維港飛，呢種 photomesh 嘅像真度係三套官方數據入面最高 — 建築立面、屋頂、道路、船隻都係相片級，唔係 GTA 嗰種「建模＋PBR 光影」，而係「Google Earth 式真景」。代價：冇動態光影／時段變化（紋理係拍攝當刻光線，unlit），近距離（<50 m）會見網格拉扯同紋理模糊，樹木／玻璃幕牆邊緣有 photogrammetry 常見嘅溶化感。

## 5. 截圖情況（照實交代）

- Playwright 截圖 ×2、CDP `Page.captureScreenshot` ×2：**全部 timeout**（各等 120 s／60 s）。原因：SwiftShader 下 tile 處理（Draco 解碼＋KTX2 轉碼）長期霸佔主線程，compositor 出唔到穩定幀俾截圖機制。呢個係測試環境限制，唔係頁面死咗 — 同期 metrics 一直更新、鏡頭一直移動、tiles 一直載入完成。
- 替代證據（齊全）：`logs/metrics.json`（CDP 輪次完整 metrics：64 次 tile 載入、pending→0、鏡頭座標軌跡）、`logs/cdp-run.log`（逐 15 s 樣本）、server 代理計數（9.43 MB／65 請求同頁面數字吻合）。
- 離線補證：`shots/shot-tile-offline-render.png` — 將一塊串流攞到嘅 b3dm 抽出 glTF 用 Three.js 離線渲染，**幾何渲染成功**（727 × 664 m 一塊，見圖中灰色地形塊），但 KTX2 紋理解碼喺 headless worker 入面失敗，所以張圖冇相片紋理、得灰模 — 只證明「串流內容係真 3D 網格」，唔好當畫質圖睇。原始 tile 喺 `assets/sample-tile.glb`／`fine-tile.glb`，可自行用支援 KTX2 嘅檢視器開嚟睇紋理。

## 6. 手機可行性判斷（老實評估）

- **WebGL2**：CesiumJS 1.124 起必須 WebGL2。現行 iPhone（Safari 15+）同近五年 Android 都支援，覆蓋冇大問題；舊機直接出局，要做 fallback（退返 V1 風格化版）。
- **流量**：粗 LOD（SSE 64）飛大半條維港 ≈ 9.4 MB；遊戲會用嘅 SSE 16–24 推算全程（約 12 km）**30–80 MB 級**一局，4G/5G 可接受但唔平，Wi-Fi 優先；必須做航道預載＋本地 cache（Service Worker／Cache Storage 存 tile），重玩唔好重串。
- **幀率風險**：真機 GPU 渲染 photomesh 本身冇難度（Open3Dhk 喺手機瀏覽器行得順係現成證據），真正風險係 **tile 處理嘅 CPU 開支**（Draco 解碼、KTX2 轉碼）同 LOD 抖動（飛太快會見前方 tiles 由糊變清嘅 pop-in）。中階手機建議 SSE 24–32＋限制同時處理數；旗艦可以 SSE 16。headless 嘅 ≈0 fps 純粹係 SwiftShader＋弱 CPU，唔好攞嚟推論真機。
- **官方 API 直供風險**：100 並發＋Fair Usage 上限 — 試點／demo 可以直打，**正式公開俾玩家就一定要自己 host**（見第 8 節），唔好賭官方唔限流。

## 7. 單體化紋理模型 vs Photomesh（任務指定對照）

| | 單體化模型（Individualised） | 方格形式模型（Tile-based / Photomesh） |
|---|---|---|
| 內容 | 幾何＋**相片紋理**，**逐幢獨立模型**；類別齊：建築（22 萬幢+）、基建、植被、場地、水體、地形 | 傾斜航空影像生成嘅**成幅連續網格**，冇物件概念 |
| 格式／攞法 | 下載：glTF／FBX／MAX，按 1:1000 圖幅經 Download API（格式代號 `GLTF`）；**冇專屬 Cesium 串流 API 文件頁**（串流三寶係 photomesh、無紋理、3D Spatial Data），要睇就經 Open3Dhk | 串流：Cesium 3D Tiles API（今次實測嗰條）；下載：CESIUM／OBJ／OSGB 按圖幅 |
| 單幅大小 | 郊區幅 `1-SE-19D` glTF zip ≈ **21.5 MB**（研究報告實測）；市區幅紋理多，預大好幾倍 | 同幅 CESIUM zip ≈ **242 MB**（串流唔使成幅下載，但總量最巨） |
| 逐幢碰撞 | ✅ **得** — 每幢係獨立 glTF，離線可逐幢計 AABB／OBB（同 V2a 無紋理版同一條 pipeline），仲可以逐幢 pick／高亮／換地標 | ❌ **唔得** — 成幅一塊 mesh，冇建築身份；碰撞要另配一套數據 |
| 畫質 | 立面紋理係逐幢相片貼圖，近睇比 photomesh 更「正」，但冇 photomesh 嗰種連續地景感；屋頂／地形要靠其他類別拼 | 連續實景最像真（Google Earth 感），但近距溶化、冇動態光影 |
| 上網頁難度 | 要自己做 tiling／壓縮先串流得（社群已有成功例子：逐幅轉 3D Tiles 1.1＋KTX2＋meshopt，證明可行但係工程） | 開箱即串流（今次驗證），零轉換 |

**結論**：兩套唔係二揀一 — **photomesh 做畫面、單體化（或無紋理）做碰撞同遊戲邏輯**，正係佢哋各自唯一做得好嗰瓣。

## 8. 正式版建議路線

1. **畫面層**：photomesh 串流做「實景模式」主畫面。正式版唔好直打官方 API：按研究報告第 6 節思路，將維港走廊（約 50–70 幅）嘅 photomesh 離線攞落嚟、按航道切 segment 自己 host（或放 CDN），避開 Fair Usage／100 並發上限；試點期可繼續直打官方端點驗證手感。
2. **碰撞／邏輯層**：沿用 V2a 已驗證嘅無紋理 glTF pipeline 抽逐幢 AABB；想要「撞中邊幢有名有姓」就改用單體化模型抽（同一 pipeline，兼得建築身份）。碰撞層同 photomesh 畫面層共用同一走廊座標，互不依賴。
3. **LOD 策略**：按裝置分級 — 桌面／旗艦 SSE 16、中階手機 SSE 24–32、弱機退回 V1 風格化（無紋理＋自家光影）模式；航道前方預載、後方卸載，tile 入 Cache Storage 俾重玩。
4. **取捨提示**：photomesh 冇時段光影（相片釘死拍攝光線）— V1 嗰套五段時段（尤其 Starlight 窗光）喺實景模式做唔返，要保留時段玩法就要雙模式並存（實景模式＝日間像真、風格化模式＝時段光影），俾玩家揀。
5. **署名**：任何模式都要保留資料來源聲明（地政總署／CSDI），呢個係條款硬性條件，唔係禮貌。

## 9. 檔案清單

- `index.html` — 試點頁（CesiumJS＋航道飛行＋HUD＋署名）
- `server.js` — 本地 server＋`/__stats` 串流計數（`node server.js`，port 8765；喺普通網絡環境可以直接開 `index.html` 用官方端點，唔經代理）
- `test-headless.js` / `test-cdp-shot.js` — 兩套 headless 量測腳本
- `logs/metrics.json`、`logs/cdp-run.log`、`logs/headless-run*.log` — 原始量測紀錄
- `assets/sample-tile.glb`、`assets/fine-tile.glb` — 串流 b3dm 抽出嘅 glTF 樣本（離線分析用）
- `shots/shot-tile-offline-render.png` — 離線幾何渲染圖（無紋理，原因見第 5 節）；`shots/shot-3-final.png` — 早期失敗輪次嘅空白畫面，保留作紀錄
- `tile-view.html` — 離線 tile 檢視頁
