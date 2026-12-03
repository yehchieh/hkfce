# Crowde 網站：前台＋後台

## 檔案
| 檔案 | 用途 |
|---|---|
| `index.html` | 前台（訪客看到的網站） |
| `admin.html` | 後台（改文字、換照片） |
| `content.json` | 網站內容，後台發布時會覆寫這個檔 |
| `content-default.js` | 預設內容（讀不到 content.json 時的備案） |
| `images/` | 後台上傳的照片會放在這裡 |

## 第一次上線（GitHub Pages）
1. 在 GitHub 建一個新 repo（例如 `crowde-site`），把這個資料夾裡的檔案全部上傳。
2. repo → Settings → Pages → Source 選 `main` 分支、`/ (root)`，存檔。
3. 約 1 分鐘後網站會出現在 `https://你的帳號.github.io/crowde-site/`。
4. 後台網址：`https://你的帳號.github.io/crowde-site/admin.html`

## 設定後台發布
1. 到 GitHub → Settings → Developer settings → Fine-grained personal access tokens → Generate new token
2. Repository access：**Only select repositories** → 選這個網站的 repo
3. Permissions → Repository permissions → **Contents：Read and write**
4. 打開 `admin.html` → 右上「⚙ 發布設定」→ 填入帳號、repo、分支、token →「測試連線」→ 儲存

Token 只存在你這台電腦的瀏覽器裡，換電腦要重新填。不要在公用電腦上存。

## 日常使用
- 左邊選區塊 → 中間改文字、上傳照片 → 右邊即時預覽
- 修改會自動存成**草稿**（關掉瀏覽器也還在），按「**發布**」才會真的上線
- 用 `[[ ]]` 包住的字會變成強調色，例如 `we don’t do ordinary. [[neither should you.]]`
- 照片會自動壓縮到最長邊 1920px；不放照片就用原本的橘色漸層
- 「捨棄草稿」會回到網站目前的版本

## 不用 GitHub 的話
在「匯出 content.json」下載內容檔，手動替換伺服器上的 `content.json` 即可（照片會直接內嵌在 JSON 裡，檔案會比較大）。

## 注意
- 直接雙擊 `index.html` 打開時，瀏覽器不允許讀 `content.json`，會顯示預設內容。要看真正的內容請放上 GitHub Pages，或在資料夾內執行 `python3 -m http.server` 再開 `http://localhost:8000`。
- `admin.html` 網址是公開的，但沒有 token 的人無法發布任何修改。
