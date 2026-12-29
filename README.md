# 地址數字橫向排列工具

**中文** | [English](README.en.md)

把 Word（.docx）表格中橫式書寫的地址，轉成中式直式排版：表格版面方向完全不變（0° 旋轉），僅格內文字轉為直排，數字與符號保持水平「縱中橫」。

線上使用：<https://horizontal-to-vertical-address.ylcia32.workers.dev>

## 功能特點

- 轉換前後範例對照（同一表格，格位不變、僅文字轉向）
- 地址中的數字（門牌、番地、郵遞區號）與樓層數字皆橫向排列
- 可選「郵遞區號接到地址前面（刪除斷行）」
- 處理結果清單：【 】內為已橫向排列的數字
- 純瀏覽器內處理，檔案不會上傳、不會儲存，關閉頁面即清除

## 使用方式

1. 在上方頁面選擇你的 `.docx` Word 檔。
2. 需要時勾選「郵遞區號接到地址前面（刪除斷行）」。
3. 確認「處理結果」清單無誤後，按「下載處理後的 DOCX」。

下載檔名會自動加上 `_橫向` 後綴。處理前請先保留原檔備份。

## 隱私與安全

- 所有處理都在你的瀏覽器內完成（使用內嵌的 JSZip 解開 .docx、改寫後重新打包）。
- 網頁套用嚴格的 Content-Security-Policy（`default-src 'none'`），不連外、不蒐集任何檔案。

## 自行部署到 Cloudflare

本專案為純靜態網站（`index.html` + `demo.jpeg` + `_headers`），根目錄已附 `wrangler.jsonc`，可直接以 Workers 靜態資產部署：

```powershell
npm install -g wrangler   # 或使用 npx wrangler
wrangler login
wrangler deploy
```

也可將整個目錄上傳到 Cloudflare Pages 部署。`_headers` 已設定 CSP、`Referrer-Policy`、`X-Content-Type-Options`，請保留。

## 專案結構

| 檔案 | 說明 |
| --- | --- |
| `index.html` | 單頁工具（含內嵌 JSZip v3.10.1 與轉換邏輯） |
| `demo.jpeg` | 轉換前後示意圖 |
| `_headers` | Cloudflare 安全標頭設定 |
| `wrangler.jsonc` | Cloudflare Workers 部署設定範例 |
| `.assetsignore` | 部署時排除的檔案清單 |

## 注意事項

- 僅支援 `.docx` 格式（不支援舊版 `.doc` 或 PDF）。
- 轉換邏輯僅處理地址段落中的數字段（`【 】` 標示處），不改變表格格線與欄位位置。
- 若處理失敗，請確認檔案確為 `.docx`，並以 Microsoft Word 重新存檔後再試。

## 授權

MIT License（見 [LICENSE](LICENSE)）。內嵌的 JSZip 採 MIT / GPLv3 雙重授權，詳見 `index.html` 內註解。
