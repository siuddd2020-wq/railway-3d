請將對話中已生成嘅兩首背景音樂下載後，改名並放入本資料夾（railway-3d-antigravity-pack/railway-3d/audio/）：

- hk_lrt_bgm.mp3    ← 香港輕鐵路線 BGM
- jp_enoden_bgm.mp3 ← 日本江之電路線 BGM

建議：
1. 檔名必須全小寫、無空格（GitHub Pages 區分大小寫）。
2. 若下載原始檔係 .wav 或檔案較大，建議轉存為約 96–128 kbps 嘅 MP3（必要時截取最順耳嘅循環段，控制在約 1–3 MB），加快手機載入。
3. 保留 index.html 預設靜音（state.soundOn = false），由玩家撳右上角 #soundBtn 後先播放，避免撞 iOS / Android Chrome 自動播放限制。
4. 若音檔暫時未放入，程式只會 console.warn 而唔會彈出錯誤診斷框或影響遊戲運作。
