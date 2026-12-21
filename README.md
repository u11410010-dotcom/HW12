# 重力測勘資料處理與實驗心得

地球物理通論 · 2026.12.02 相對重力觀測（Scintrex CG-6）

## 內容

- 實驗過程（閉合迴路 0 → 26 → 0′）
- 儀器介紹（相對 vs 絕對重力儀）
- 資料處理（單站統計、閉合差、線性漂移改正、剖面圖）
- 實驗心得
- 與 AI 的完整討論過程

## 資料

- `assets/data/1202_readings.csv` — 75 筆原始讀值
- `assets/data/1202_station_means.csv` — 15 站統計

## 部署到 GitHub Pages

1. 在 GitHub 建立新 repository（例如 `gravity-survey-report`）
2. 將本資料夾全部內容推上去（`index.html` 需在根目錄或 `docs/`）
3. 到 **Settings → Pages**
4. Source 選 **Deploy from a branch**
5. Branch 選 `main`（或 `master`），資料夾選 `/ (root)`
6. 儲存後約 1–2 分鐘即可用  
   `https://<你的帳號>.github.io/gravity-survey-report/` 開啟

若希望網址更短，也可把內容放到帳號的 `<username>.github.io` repository 根目錄。

## 本地預覽

用瀏覽器直接開啟 `index.html`，或在本目錄執行：

```bash
python3 -m http.server 8080
```

然後開啟 http://localhost:8080
