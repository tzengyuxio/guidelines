# Repo 分類標示（topics）

個人 repo 的 topic 規範，GitHub、GitLab、Forgejo 共用同一套詞彙。與 [naming.md](naming.md) 搭配使用。

topic 要回答兩個問題：**這個 repo 是什麼，以及它和哪些 repo 屬於同一個題目。**
每個 repo 的 topic 本身就是正本，不另外維護對照表；要看全貌時直接向各平台查詢（見 §5）。

## 1. 原則

1. **只標平台沒提供的資訊**。語言、fork、封存、公開與否、最後活動時間都有原生欄位，不用 topic 重複。
   所以沒有語言 topic，也沒有「進行中／休眠」這類狀態 topic；不再維護的 repo 直接封存。
2. **topic 分三個維度**：類型（恰一個，必填）、主題（0–2 個）、角色（選填）。
3. **下表列出的詞保留給分類用**，意思固定。其他 topic 可以自由加，例如公開 repo 為了讓別人搜到而加的
   `rust`、`cli`，但不能拿保留詞當別的意思用。
4. fork 不貼 topic。

## 2. 類型（恰一個）

判斷方式只有一個問題：**這個 repo 主要的產出是什麼？**

| topic | 主要產出 | 例子 |
|---|---|---|
| `software` | 會執行的程式：工具、函式庫、外掛、應用程式 | `panimg`、`claude-statusline`、`hanjify` |
| `game` | 遊戲開發：遊戲本體、引擎、做遊戲用的工具 | `cartile` |
| `research` | 資料與考據，程式只是手段 | `tocr`、`cdosgame`、`koei-wiki` |
| `book` | 書稿 | — |
| `site` | 網站、部落格、公開文章 | `pages`、`my-digital-garden` |
| `notes` | 寫給自己的筆記、日誌、帳本、規範 | `guidelines` |
| `infra` | 環境設定、主機、備份 | `comfyui-workflows` |
| `lab` | 實驗、練習、一次性或留存性質的程式 | `quick-scrapers`、`euler`、`bitburner` |

容易混淆的邊界：

- **`game` 看用途，不看是不是遊戲本體**：做遊戲用的工具（如 tilemap 編輯器）算 `game`。
- **`game` 是做遊戲，`research` 是研究舊遊戲**。遊戲資料庫、逆向工程都算 `research`。
- **`research` 看存在的目的**：有完整網站程式的資料庫（如 `tocr`、`cdosgame`），存在是為了資料，仍算 `research`。
- **`site` 寫給別人讀，`notes` 寫給自己**。
- **玩遊戲時寫的腳本**不是做遊戲，算 `lab`。

## 3. 主題（0–2 個）

把跨類型的同一個題目串起來。**至少兩個 repo 會用到才開新詞**，新詞開了就補進下表。

| topic | 範圍 |
|---|---|
| `retro-gaming` | 老遊戲相關：資料庫、考據、逆向、出版 |
| `koei` | 光榮（KOEI）遊戲相關，通常同時貼 `retro-gaming` |
| `simagame` | 以「司馬Game」品牌對外的作品 |
| `claude-code` | Claude Code 的工具、skill、設定 |
| `ai-agent` | 由 AI agent 營運的專案 |
| `obsidian` | Obsidian 外掛、筆記庫、數位花園 |

## 4. 角色（選填）

| topic | 意思 | 另外要做的事 |
|---|---|---|
| `mirror` | 這裡不是正本，只是鏡像或備份 | 描述欄寫明正本在哪，例如「（Forgejo 為正本，此處為異地副本）」 |

鏡像和正本貼相同的類型與主題，再加 `mirror`。

## 5. 平台限制與查詢

三個平台的 topic 都是扁平字串，沒有 `key:value`，也沒有 namespace，所以靠固定詞彙區分維度，不加前綴。

| 平台 | 格式限制 | 查詢某個 topic |
|---|---|---|
| GitHub | 小寫英數與 `-`，最長 50 字，最多 20 個 | `gh search repos --owner <user> topic:book` |
| GitLab | 較寬鬆 | `GET /api/v4/projects?topic=book&owned=true` |
| Forgejo | 英數、`-`、`.`，最長 35 字，最多 25 個 | `GET /api/v1/repos/search?q=book&topic=true` |

詞彙取三者的交集：**小寫英文、單字之間用 `-`、盡量短**。

公開 repo 的 topic 會出現在平台的全站 topic 頁，別人也看得到；私有 repo 的 topic 只有自己看得到。
