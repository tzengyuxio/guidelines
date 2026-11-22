# 書籍掃描後製規範

一套可重複套用於各類書籍掃描的後製規範：影像處理、EXIF、封裝。
檔名規則另見 [naming.md](naming.md)。NostaLib 的實例與工具見 nostalib-toolkit（各書參數在 `docs/books/`，批次腳本在 `scripts/`）。

- 建立日：2026-08-02
- 適用工具：ImageMagick 7、rimage 0.12.3（`~/.cargo/bin/rimage`）、exiftool 13.x

---

## 1. 目標

1. 讓文字更清晰、降低背面透頁，同時**保留套色與淺灰層次**（雙色印刷、彩色地圖、圖底灰網）
2. 解析度統一為 **100 dpcm（=254 dpi）**
3. 以 rimage 瘦身
4. 寫入 EXIF（含 100 dpcm 密度與書目）
5. 依 [naming.md](naming.md) 改名，打包為 `<書名>.cbz`

---

## 2. 影像處理管線

來源皆為 sRGB JPG。中繼一律輸出 **PNG（無損）**，最後才用 rimage 壓成 JPG，避免二次 JPEG 損失。
rimage 會清掉密度資訊（重設 72dpi）→ 密度於 EXIF 階段（第 3 節）用 exiftool 補回。

### 2.1 內文管線（D3）— 米色紙文字頁

適用：一般內文、含黑白照片/彩色地圖/雙色框的內頁（來源 300 dpi）。

```sh
magick <in>.jpg \
  -colorspace LAB -channel B -evaluate subtract 5.1% +channel -colorspace sRGB \
  -modulate 100,115,100 \
  -level 8%,92% \
  -resize 84.67% \
  -unsharp 0x0.6+0.4+0.01 \
  <tmp>.png
rimage mozjpeg -q 74 -d <outdir> <tmp>.png
```

| 步驟 | 作用 |
|---|---|
| `LAB -channel B -evaluate subtract 5.1%` | 只把 b 通道減 13，中和暖米色紙底的黃偏（141→128），**完全保留亮度 L** → 淺灰層次不受損 |
| `-modulate 100,115,100` | 彩色 +15% 飽和，套色/地圖更鮮明；中性的紙底/文字/黑白照不受影響 |
| `-level 8%,92%` | 黑點 8% 壓實文字；白點 92% 把紙底提亮到 L≈218（近米白、不純白，故不吃掉極淡灰底） |
| `-resize 84.67%` | 300→254 dpi（100 dpcm）|
| `-unsharp 0x0.6+0.4+0.01` | 縮圖後補銳，門檻 0.01 只作用文字邊緣、不動照片平滑區 |
| `rimage mozjpeg -q 74` | 瘦身，文字無可見方塊雜訊 |

> **換書必調**：`subtract 5.1%` 是依米色紙的 LAB b≈141 推算（`(141−128)/255≈5.1%`）。
> 換別的書務必**重新量紙底 LAB b 值**再換算。`-level` 白點 92% 為「紙底偏白 vs 極淡灰底保留」的折衷（D3 定案值）；
> 若當保存母片、要資訊零損失，改白點 100%（紙底 L≈201 中性灰）。

量紙底 b 值：

```sh
magick <in>.jpg -crop 200x200+800+800 +repage -colorspace LAB -format "%[fx:mean.b*255]" info:
```

### 2.2 封面／書脊管線（CV1）— 彩色裝幀（來源 600 dpi）

適用：封面、封底、書脊等彩色裝幀照（材質紋路、燙金字）。

```sh
magick <in>.jpg \
  -channel RGB -contrast-stretch 0.5%x0.5% +channel \
  -resize 42.33% \
  -unsharp 0x0.6+0.4+0.005 \
  <tmp>.png
rimage mozjpeg -q 74 -d <outdir> <tmp>.png
```

| 步驟 | 作用 |
|---|---|
| `-channel RGB -contrast-stretch 0.5%x0.5% +channel` | 等同 macOS 預覽「自動色階」：逐通道直方圖裁 0.5% 兩端再拉伸 → 提升對比、中和色偏、**讓燙金字凸顯**（暗紅皮革封面直接變鮮活）|
| `-resize 42.33%` | 600→254 dpi（100 dpcm）|
| `-unsharp 0x0.6+0.4+0.005` | 補回縮圖銳利度 |

- **不套 D3**（D3 的減黃/黑點/加飽和為米色文字紙設計，套到彩色封面會扭曲顏色）
- 已用樣張確認採 **CV1**（自動色階、不加飽和）。備選 CV2（再加飽和+12% + 局部對比銳化）較濃、未採用

### 2.3 管線選用原則

| 來源 | 管線 | 減黃 |
|---|---|---|
| 米色紙文字頁（單色／雙色印刷為主）| D3 | 依實測紙底 LAB b 換算 `(b−128)/255` |
| 彩色裝幀（封面／書脊／封底）| CV1 | 不減黃 |
| **全彩雜誌內頁** | **CV1** | **不減黃** |

- **全彩印刷品不做特別減黃**。減黃是為米色文字紙的黃偏而設；全彩頁面的色彩本身就是內容，
  動 b 通道等於改動印刷色。保留原樣或只做自動色階（CV1 的 `-contrast-stretch 0.5%x0.5%`）即可
- **紙底 LAB b 若已接近中性**（約 128±3），減黃步驟可直接省略——換算出來的幅度不到 1.2%，
  幾乎不動色，卻多一道 LAB 往返
- D3 的 `-level 8%,92%` 與 `-modulate 100,115,100` 同樣是為文字紙設計：
  前者壓黑文字、提亮紙底，後者補足套色的飽和。全彩頁面套用會壓縮階調並過飽和

> 實例：`0531 星際遊樂快報`（600 dpi 全彩雜誌）初版採 D3 變體，後依本節原則改用 CV1。
> 兩版並排比對後確認：**CV1 的紙底比 D3 更乾淨**——逐通道 `-contrast-stretch` 的提亮效果
> 勝過 `-level 8%,92%`，文字對比不遜色，且完全不動印刷色。
> 見 nostalib-toolkit `docs/books/xingji-yulekuaibao-001.md`。
>
> 比樣張的教訓：**要比就比最終成品**。當時用未經 rimage 壓縮的中繼 PNG 縮圖比較，
> 得出的結論與看成品時相反。

### 2.4 縮放比換算

| 來源 dpi | 縮放比 |
|---|---|
| 300 | 84.67% |
| 400 | 63.50% |
| 600 | 42.33% |

公式：`254 / 來源dpi`。

---

## 3. EXIF 規範

rimage 壓完後，用 exiftool 補寫（rimage 會清掉密度）。

**A. 密度（必填，全部圖檔）** — 100 dots/cm（Preview 會顯示 254 DPI，屬正常換算）

```
ResolutionUnit=cm, XResolution=100, YResolution=100   （JFIF + EXIF IFD0 都寫）
```

**B. 書目（整批相同）**

| 標籤 | 值 |
|---|---|
| `ImageDescription` | 書名 + 冊次 + 版本 |
| `Software` | 使用的處理管線，如 `ImageMagick + mozjpeg（本體D3／封面另製）` |
| `DateTimeOriginal` | 處理日期 |

**C. 逐頁（每張不同）**

| 標籤 | 值 |
|---|---|
| `PageName` | 該張的結構標籤（`FrontCover`、`Spine`、`Unpaged_扉頁`、`p001`…、`BackCover`）|

**D. 留空**：`Artist`、`Copyright`

> 實作註：exiftool 的 JFIF `ResolutionUnit` 若不吃 `cm` 則用數值 `2`；EXIF IFD0 用 `cm`。

---

## 4. 輸出與封裝

- 處理＋改名後的圖檔輸出到**另一資料夾**（與原始掃描檔分開，原檔保留）
- 附一份給讀者的說明檔為 **`README.txt`** 一併打包（NostaLib 的範本在 nostalib-toolkit `templates/release-readme.md`）
  （內容保持 markdown 寫法，副檔名用 `.txt`：cbz 內非圖片檔越普通越不易被閱讀器誤判，
  下載者在平板／手機上解壓也保證能開；IA item 根目錄那份同理，`.txt` 可在瀏覽器直接顯示，`.md` 只能下載）
- 打包成 `<書名>.cbz`（zip）
- **cbz 內部扁平**：所有圖檔直接置於壓縮檔根目錄，**不包書名子資料夾**
  （多數 cbz 閱讀器 Komga/YACReader/Kavita/mihon 預期圖檔在根目錄，子資料夾易被誤判成章節/分冊）
- cbz 檔名空格換 `_`（自己掃描的成品；外來書籍保留空白，見 [acquired-books.md](acquired-books.md)）
- **打包須設 UTF-8 檔名旗標**：檔名含中文（如 `NNN_Unpaged_扉頁.jpg`）時，Info-ZIP `zip` 預設**不設** UTF-8 旗標（bit 0x800），嚴格閱讀器會亂碼。用 **Python `zipfile`**（自動設旗標）或 `zip -UN=UTF8` 打包。建議 `ZIP_STORED`（JPG 已壓縮，免二次壓縮）

---

## 5. 翻頁方向（page progression）

**判準是書脊在封面的哪一側**，不是內文直排或橫排——1990 年代的中文雜誌內頁常直橫混排，
拿排版判斷會猜錯（2026-09-07 實際踩過一次）。

| 書脊位置 | 翻法 | 值 |
|---|---|---|
| 封面**左**側 | 左翻（從右向左翻，閱讀順序由左至右）| `lr` |
| 封面**右**側 | 右翻（從左向右翻，閱讀順序由右至左）| `rl` |

- 掃描時若拍了 `NNN_FrontCover-Spine`（封面連書脊），**那張就是最直接的證據**
- 沒有書脊照時靠版式判斷並不可靠，**寧可標未確認，也不要猜**
- **同一刊物不同期可能不同**：《星際遊樂快報》創刊號是左翻、創刊 1 號改右翻，
  兩期只差一週發行（見 nostalib-toolkit `docs/books/xingji-yulekuaibao-002.md`），
  所以不能拿同刊的其他期反推

記在該書 meta 檔的技術區（NostaLib 是 `docs/books/meta/<冊名>.yaml`；書目區要對齊自炊清單的欄位，不放這個）：

```yaml
page_progression: lr             # 左翻（由左至右）。對應 IA metadata 的 page-progression
```

未確認就把值留空、註解留著當標記。**cbz 格式本身不帶方向資訊**——
下載後用一般漫畫閱讀器開啟仍需讀者自行切換；IA 那邊則有
`page-progression` 欄位可設（NostaLib 的 IA 上傳規範見 nostalib-toolkit `docs/ia-upload.md`）。

---

## 6. 環境踩坑

- 本機互動 shell 為 fish，對 unquoted 變數**不做 word-split**；ImageMagick 選項需直接內嵌，勿用變數展開。腳本本身用 bash 執行則無此問題
- macOS 的 `rm` 不吃某些 alias 設定 → 腳本內用 `/bin/rm`
- rimage 輸出會把密度重設為 72 dpi → 密度靠 exiftool 補
- 掃描來源若有跳號/缺號，nostalib-toolkit 的 `batch_book.sh` 會在前置檢查擋下（張數 ≠ 最大編號）
