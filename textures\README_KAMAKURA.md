# 鎌倉海濱電車線環境貼圖 (`textures/`)

此套 4 張 1:1（1024×1024 JPEG）環境貼圖專用於日本鎌倉海濱電車線（`state.routeId === "jp"`），不影響香港輕鐵線原本嘅 `hk_facade.jpg`。

| 檔名 | 用途（僅限鎌倉線 `jp`） | 解像度 / 體積 | UV 與平鋪備註 |
| :--- | :--- | :--- | :--- |
| `jp_house_wall.jpg` | 鎌倉民居／老街低層建築外牆 | 1024×1024 JPEG (~801 KB) | 橫直重複較自然；長牆可配合 `MirroredRepeatWrapping` |
| `jp_roof_tile.jpg` | 民居斜屋頂、長谷古都寺社屋頂 | 1024×1024 JPEG (~746 KB) | 上下接邊對比稍高，建議使用 `MirroredRepeatWrapping` 或微調邊緣融合 |
| `jp_seawall.jpg` | 湘南海岸石砌海堤／護土牆 | 1024×1024 JPEG (~1.14 MB) | 建議低矮設計（高度勿遮擋七里濱望向藍海同富士山視線），可配合 `MirroredRepeatWrapping` |
| `jp_wood_plank.jpg` | 舊式木板圍欄、海岸木柵、月台木飾面 | 1024×1024 JPEG (~902 KB) | 垂直木紋接邊清晰均勻，適合重複平鋪 |

同資料夾亦已附上 `icon-192.png` 與 `icon-512.png`，直接對應 `manifest.json` 嘅 PWA 主畫面圖示設定（避免 Console 404）。
