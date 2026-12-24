# 鐵路風景駕駛模擬 3D — Google Antigravity 素材包 (`railway-3d`)

此壓縮檔已將最新可運行嘅雙路線 3D 網頁遊戲、目標渲染圖、兩款列車正側面設定圖、實車相片及 4 張 1:1 材質貼圖整理好，解壓縮後即可直接用 **Google Antigravity** 打開 `railway-3d/` 資料夾開工。

## 資料夾結構與素材清單

```text
railway-3d/
├── index.html                        # 最新修正版雙路線主程式（原 ultimate_fixed_5.html）
├── README.md                         # 本說明檔
├── ANTIGRAVITY_PROMPT.md             # 可直接複製貼入 Antigravity 嘅 /grill-me 同 /goal 指令
├── refs/
│   ├── target_look.jpg               # 目標畫面渲染參考（左右對比：香港輕鐵／日本江之電）
│   ├── lrt_turnaround.jpg            # 香港輕鐵一期經典橙白（正側面＋車尾，純白底無字）
│   ├── enoden_turnaround.jpg         # 日本江之電雙卡連結電車（正側面＋車頭，純白底無字）
│   └── real_photos/                  # 實車參考相（已去重，保留最高解像度版本）
│       ├── hk_lrt_1028_front.jpg     # 輕鐵 1028 車頭與側面比例
│       ├── hk_lrt_1026_front.jpg     # 輕鐵 1026 斜面擋風玻璃與車頂牌箱
│       ├── hk_lrt_1074_rear.jpg      # 輕鐵 1074 車尾結構
│       ├── hk_lrt_1028_rear_side.jpg # 輕鐵 1028 車尾與波紋金屬裙邊
│       ├── jp_enoden_305.jpg         # 江之電 305 雙卡過彎與貫通連接
│       ├── jp_enoden_355.jpg         # 江之電 355 近距離車頭細節與舊化
│       └── jp_enoden_station.jpg     # 江之電車站與架空龍門架參考
├── textures/                         # 1:1 正俯視／正射貼圖（1024x1024）
│   ├── ballast.jpg                   # 鐵路道碴碎石路床貼圖
│   ├── platform.jpg                  # 淺灰色舊化混凝土月台地磚貼圖
│   ├── asphalt.jpg                   # 城市柏油路面貼圖
│   └── hk_facade.jpg                 # 香港住宅大廈外牆磁磚、鋁窗與冷氣機貼圖
└── models/                           # 預留畀 Blender 匯出 .glb 3D 模型
```

## 色彩與風格基準

* 典雅墨綠（主色）：`#3E6E4E`（江之電復古綠塗裝）
* 溫潤米白（輔助色）：`#E8D5A3`（江之電米白窗帶／輕鐵暖白基底）
* 復古暖橙（點綴色）：`#D95A2B`（香港輕鐵一期橙色塗裝）
* 碎石暖灰（環境底色）：`#6E6A63`（道碴、混凝土與舊化金屬）
* 字幕／註腳字體參考：`Noto Sans TC`（字重 400）
* 整體氛圍：柔和均勻日光、低飽和度紀實寫實質感，避免過度高飽和 HDR 或塑膠反光。

## 必須留意事項

1. **忽略參考圖雜訊與浮水印：** `refs/target_look.jpg` 底部標題文字及車頭牌雜訊（如 `3038`、`專車`），以及 `real_photos/` 上的舊水印／日期印均僅作參考用途，**切勿烤入 3D 模型或貼圖**；車頭 LED 路線牌請保留由 Three.js 動態繪製。
2. **江之電實車相範圍：** `jp_enoden_station.jpg` 只參考左側墨綠米白電車、架空龍門架與月台氛圍，忽略右側藍黃列車及右下角字幕。
3. **貼圖無縫接邊檢查：** `textures/` 四張貼圖平鋪前建議先檢查四邊接縫（可在 Three.js 使用 `MirroredRepeatWrapping` 或在 Blender／腳本做 offset seam blend 處理）。
4. **CORS 與手機測試：** 目前純單檔 `index.html` 可用 `file://` 開啟；一旦改為讀取外部 `models/*.glb` 或 `textures/*.jpg`，瀏覽器會因安全性限制阻擋 `file://`，屆時請改用本機伺服器（`python -m http.server 8000`）或部署至 **GitHub Pages（HTTPS）** 喺電腦同手機 Chrome 測試。
