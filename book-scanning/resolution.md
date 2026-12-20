# 解析度規範

書籍掃描時用多少 dpi 掃、閱讀版縮到多少、密度怎麼寫進圖檔，以及這樣選的理由。
後製流程見 [scan-spec.md](scan-spec.md)，檔名見 [naming.md](naming.md)。

- 建立日：2026-12-21

---

## 1. 規定

| 階段 | 對象 | 解析度 |
|---|---|---|
| 掃描 | 全部頁面 | **300 dpi 以上**（常用 300 或 600 dpi）|
| 閱讀版 | 全部圖檔 | **100 dpcm（= 254 dpi）** |

- 同一本書的每一張圖都縮到同一個密度，各頁用不同 dpi 掃描也一樣。這樣縮完的相對大小和實物一致
- 掃描原檔不縮放、不後製，另行保存
- **來源低於 254 dpi 時不放大**：維持原尺寸，密度如實寫入來源的 dpi（例如 200 dpi 的圖就寫 200 dpi，不寫 100 dpcm）。放大不會增加細節，只會讓檔案變大，還會讓密度標示和實際資訊量不符
- 閱讀版要寫入密度（§4），讓日後能從像素換算回實體尺寸

本文件的用詞：**保存母片**是未縮放、未後製的掃描原檔；**閱讀版**是後製、縮到 100 dpcm、打包給人分享與閱讀的版本。

---

## 2. 閱讀版為什麼是 100 dpcm

### 2.1 接近人眼能分辨的極限

視力 1.0（20/20）的定義是能分辨 **1 角分**（1/60 度）的細節。
一個像素在閱讀距離 d 下剛好張開 1 角分時，再細的像素肉眼就分不出來了：

```
像素間距 = d × tan(1′) ≈ d × 0.000291
ppi      = 25.4 mm ÷ 像素間距
```

| 閱讀距離 | 1 角分對應的密度 |
|---|---|
| 25 cm | 349 ppi |
| 30 cm | 291 ppi |
| **34.4 cm** | **254 ppi（100 dpcm）** |
| 35 cm | 250 ppi |
| 40 cm | 218 ppi |

一項手機閱讀距離的研究量到，看網頁時的平均距離是 32.2 cm，看紙本的一般距離則約 40 cm（Bababekova 等，2011）。
平板拿在手上大約落在這個範圍內，不過目前沒找到專門量平板閱讀距離的研究。
100 dpcm 在 34 cm 左右剛好是 1 角分；再提高密度，正常閱讀距離下幾乎看不出差別，檔案卻按面積倍數變大。

Apple 2010 年推出 Retina 時也用同樣的論點：Steve Jobs 在發表會上說，拿在眼前 10–12 英吋時，
約 300 ppi 就是人眼分辨像素的極限（Gizmodo 報導；Apple 新聞稿本身只寫 326 ppi「正常距離下人眼無法分辨單一像素」）。

### 2.2 在 iPad 上接近原寸、一對一

| 機型 | 螢幕解析度 | 密度 |
|---|---|---|
| iPad 11"、iPad Air 11" | 2360 × 1640 | 264 ppi |
| iPad Air 13" | 2732 × 2048 | 264 ppi |
| iPad Pro 11" | 2420 × 1668 | 264 ppi |
| iPad Pro 13" | 2752 × 2064 | 264 ppi |
| iPad mini | 2316 × 1512 | 326 ppi |

（Apple 規格頁，2026-12 查詢。）

除了 mini，各型 iPad 都是 264 ppi，約 104 px/cm，和 100 dpcm 只差 4%。
所以閱讀版以實物大小顯示時，**圖檔的一個像素幾乎就對到螢幕的一個像素**：不必放大補像素，也沒有浪費掉的像素。
例：A5（14.8 × 21.0 cm）的頁面是 1480 × 2100 px，11 吋 iPad 直放是 1640 × 2360，整頁放得下，而且接近原寸。

### 2.3 小字也清楚

Cornell 大學的數位化教材用 Quality Index（QI）評估印刷文字掃描後是否清楚：

```
QI = dpi × 0.039 × h ÷ 2     （灰階／彩色）
QI = dpi × 0.039 × h ÷ 3     （黑白二值）
```

h 是最小的重要字元高度（mm）。QI 8 為極佳、5 為良好、3.6 為勉強。
中文字幾乎佔滿整個字身，h 可取全字高度，約為字身的九成，即點數 × 0.32 mm。

| 字級 | 字高 h | 254 dpi 彩色的 QI |
|---|---|---|
| 5 pt（圖說、註腳）| ≈ 1.6 mm | ≈ 7.9 |
| 7 pt（小字）| ≈ 2.2 mm | ≈ 10.9 |
| 10 pt（一般內文）| ≈ 3.2 mm | ≈ 15.8 |

在 254 dpi 彩色下，字高約 1.6 mm（5 pt）以上就到「極佳」，1.0 mm（約 3 pt）以上算「良好」。
本規範的閱讀版一律存彩色 JPG，不轉黑白二值。二值要多 1.5 倍的 dpi 才能達到同樣的 QI。
Cornell 的公式是為拉丁字母設計的，套到中文是本規範的推論；中文筆畫較密，實際門檻可能更高。

### 2.4 公制好換算

- 100 dpcm 寫進 EXIF 剛好是整數 100，沒有換算誤差
- **像素數 = 實體公釐數 × 10**：21.0 cm 寬的雜誌就是 2100 px，反過來從像素也能直接讀出實體尺寸
- 以 dpi 為單位顯示的軟體會顯示 254 DPI，屬正常換算

### 2.5 閱讀版不是保存母片

對照 FADGI（美國聯邦機構數位化指引）的分級，254 ppi 只到書籍類的 2 星（≥ 242.5 ppi）。
閱讀版是給人分享、下載閱讀的版本，以「看得清楚、檔案不大」為準；
要保存資訊的是掃描原檔（300 dpi 以上，達到 FADGI 3 星與以上），兩者分開存放。
放上網頁瀏覽的圖另行縮小，見 [web-images/tiers.md](../web-images/tiers.md)。

---

## 3. 掃描為什麼要 300 dpi 以上

- **掃描密度要高於閱讀版，再縮下來**。縮圖時多個像素平均成一個，能壓低掃描器雜訊；調色、補銳也都在較高密度下進行，
  縮完再補銳，比直接用 254 dpi 掃描來得清楚（此為本規範的經驗判斷，未做系統比較）
- **下限 300 dpi**：與各國圖書館保存用影像的下限一致（見 §5），原檔本身就能當保存母片
- **要不要更高，看內容和用途**。一般文字頁 300 dpi 就夠，縮到 254 dpi 只損失約 15% 的線性解析度；
  封面、全彩印刷這類由網點組成、或有布紋、皮革、燙金等材質的頁面，可以掃到 600 dpi，
  把網點和紋理掃清楚，縮圖時網點被平均掉，比較不容易出現摩爾紋
  （此為本規範的判斷；日本自炊社群的常見建議是彩色頁 300 dpi，見 §5）

### 3.1 縮放比

縮放比 = 254 ÷ 來源 dpi；來源低於 254 dpi 時不縮放（見 §1）。

| 來源 dpi | 縮放比 |
|---|---|
| 300 | 84.67% |
| 400 | 63.50% |
| 600 | 42.33% |

---

## 4. 密度寫入

閱讀版的 JFIF 與 EXIF IFD0 **都要寫**，兩邊都是 100 dots/cm（來源低於 254 dpi 而未縮放的圖，寫實際密度，見 §1）：

| 容器 | 單位欄位 | 值 | 密度 |
|---|---|---|---|
| JFIF（APP0）| `units` | `2`（dots per cm）| 100 × 100 |
| EXIF IFD0 | `ResolutionUnit` | `3`（centimeters）| 100 × 100 |

- **兩個容器的單位代碼不同**：JFIF 用 1 = inch、2 = cm；EXIF 用 2 = inch、3 = cm。手動寫數值時不要混用
- **壓縮完才寫**。不少壓縮工具會清掉密度、重設成 72 dpi；72 與 96 dpi 是工具的預設值，不代表實際密度
- 寫完要讀回確認：兩個容器的密度都是 100 dots/cm

---

## 5. 其他規範怎麼選

依參考價值排序：正式規範在前，大型數位化專案的實務其次，個人自炊社群最後；
同一類裡，越新、越常被引用、和中文印刷品越相關的排越前面。

| 來源 | 類型 | 文字頁 | 圖片、彩色頁 |
|---|---|---|---|
| FADGI 第 3 版（美國，2023）| 規範 | 書籍：1 星 200／2 星 250／**3 星 300**／4 星 400 ppi | 照片、版畫另表：3 星 400／4 星 600 ppi |
| 日本國立國會圖書館（NDL），數位化手引 2017 | 規範 | 保存用影像 300–400 dpi | 彩色可略低於黑白 |
| DLF 專書與期刊數位化基準（美國，2002）| 規範 | 黑白二值 600 dpi | 灰階、彩色 300 dpi，多數情況偏好 400 |
| 臺灣國家圖書館，資料數位化與命名原則規範（2001）| 規範 | 一般印刷品 300 dpi（保存用 300–600 以上）| 美術品：印刷出版用 350、複製畫用 600 dpi |
| Internet Archive 數位化服務 | 實務 | 最低 350 ppi，通常 450–500 | 同左；拉頁約 172 ppi |
| Google Books（2005–2006）| 實務 | 600 dpi 黑白二值 | 有插圖的頁面 300 dpi |
| 日本自炊社群（ITmedia，2010）| 社群 | 黑白 600 dpi | 插圖頁灰階 300、彩色頁與封面 300 dpi |

- **FADGI** 是美國聯邦機構（國會圖書館、國家檔案館等）共同制定的數位化指引。共分四級，最高 4 星，沒有 5 星。
  上表是一般館藏書籍（表 3.2），珍善本（表 3.1）數值相同但不設 1 星：

  | 等級 | 對應 ISO 19264 | FADGI 的描述 |
  |---|---|---|
  | 4 星 | Level A（best）| 目前實務上做得到的最佳品質 |
  | 3 星 | Level B（good）| 很好的專業影像，適合大多數用途 |
  | 2 星 | Level C（acceptable）| 多數專業數位化可接受的最低等級 |
  | 1 星 | 無對應，不符合 ISO 19264 | 僅供參考用途：作為找到原件的索引，或無法做到更高等級時使用 |

- **NDL** 另依最小字級訂了黑白二值的下限：10 pt 以上 150、8 pt 以上 200、6 pt 以上 300、4 pt 以下 400 dpi
- **臺灣國家圖書館**的規範是 2001 年版，瀏覽用影像另訂 150–300 dpi
- **Google Books** 沒有公開規格。文字頁 600 dpi 二值出自 Google 工程師的論文；插圖頁 300 dpi 出自密西根大學 2005 年的合作 FAQ（轉引自 Leetaru 2008）

這些多半是**保存母片**的標準，對應本規範的掃描原檔（300 dpi 以上），而不是 100 dpcm 的閱讀版。
NDL 也規定網路提供的影像從保存用影像壓縮產生，和本規範「保存母片、閱讀版分開」的分法相同。

---

## 參考資料

- EyeWiki（美國眼科學會），[Visual Acuity Testing in Adults](https://eyewiki.aao.org/Visual_Acuity_Testing_in_Adults)：視力以最小分辨角（角分）定義
- Bababekova Y. 等，Font size and viewing distance of handheld smart phones，*Optometry and Vision Science* 2011，[doi:10.1097/OPX.0b013e3182198792](https://doi.org/10.1097/OPX.0b013e3182198792)
- Apple，[Apple Presents iPhone 4](https://www.apple.com/newsroom/2010/06/07Apple-Presents-iPhone-4/)（2010-06-07）；Gizmodo，[What Is the iPhone's Retina Display?](https://gizmodo.com/what-is-the-iphones-retina-display-5557210)
- Apple 規格頁：[iPad 11"](https://www.apple.com/ipad-11/specs/)、[iPad Air](https://www.apple.com/ipad-air/specs/)、[iPad Pro](https://www.apple.com/ipad-pro/specs/)、[iPad mini](https://www.apple.com/ipad-mini/specs/)
- Kenney & Rieger，Moving Theory into Practice 數位影像教材，[Conversion: Quality Index](https://web.archive.org/web/2016/https://www.library.cornell.edu/preservation/tutorial/conversion/conversion-04.html)（Cornell University Library）
- FADGI，[Technical Guidelines for Digitizing Cultural Heritage Materials, 3rd Edition](https://www.digitizationguidelines.gov/guidelines/FADGITechnicalGuidelinesforDigitizingCulturalHeritageMaterials_ThirdEdition_05092023.pdf)（2023）
- DLF，[Benchmark for Faithful Digital Reproductions of Monographs and Serials](https://old.diglib.org/standards/bmarkfin.htm)（2002）
- 国立国会図書館，[国立国会図書館資料デジタル化の手引 2017年版](https://dl.ndl.go.jp/view/download/digidepo_10341525_po_digitalguide170428.pdf?contentNo=1&alternativeNo=)，§2.2.3
- 國家圖書館，[資料數位化與命名原則規範](https://catweb.ncl.edu.tw/sites/default/files/upload/standard/資料數位化與命名原則規範.pdf)（民國 90 年）
- Internet Archive，[Digitization Services FAQ](https://digitization.archive.org/faq/)
- Langley A. & Bloomberg D. S.，[Google Books: Making the public domain universally accessible](https://www.imperialviolet.org/binary/google-books-pdf.pdf)，Document Recognition and Retrieval XIV（SPIE，2006 預印本）
- Leetaru K.，[Mass book digitization: The deeper story of Google Books and the Open Content Alliance](https://firstmonday.org/ojs/index.php/fm/article/view/2101)，*First Monday* 13(10)，2008
- ITmedia Biz.ID，[電子書籍「自炊」完全マニュアル](https://www.itmedia.co.jp/bizid/articles/1006/28/news071_2.html)（2010）
- CIPA，[Exif 2.3（DC-008-2012）](https://www.cipa.jp/std/documents/e/DC-008-2012_E.pdf)，ResolutionUnit；W3C 存檔，[JFIF 1.02](https://www.w3.org/Graphics/JPEG/jfif3.pdf)，APP0 units
