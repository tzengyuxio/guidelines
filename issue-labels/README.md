# Issue 標籤規範

適用於一個人加上 AI 協作開發的個人專案，GitHub、GitLab、Forgejo 共用同一套標籤。
標籤定義（名稱、顏色、說明）的正本是 [labels.yaml](labels.yaml)，各平台的同步工具都讀這份。

這套標籤要回答兩個問題：**現在 AI 可以接手哪些 issue，以及哪些 issue 在等我處理。**
所以標籤要少，規則要讓 AI 能照著執行。

## 1. 原則

1. **標籤要少**。必填的只有 `handling`，`status` 在 issue 整理好之後才貼，其他維度都可以不貼。
2. **Open 的 issue 預設都算要追蹤**，不是任務的用 `note` 排除。
   忘了貼標的 issue 會出現在待整理清單裡，不會悄悄從所有清單消失。
3. **`handling` 只看下一步由誰做**，不描述整件工作的性質。同一張 issue 可以在 `ai` 和 `human` 之間來回切換。
4. **被其他 issue 擋住時，用平台原生的依賴關係表示**。`status/blocked` 只用在等外部事件，
   或是擋住它的 issue 在另一個平台、無法用依賴連結的情況。
5. **完成就關閉 issue**，不設 `done` 標籤。不做的也直接關閉並留言說明原因；GitHub 可選 close reason「not planned」。
6. 同一維度在一張 issue 上最多一個值。repo 可以另加自己的標籤，但不能改變核心標籤的意思。

## 2. 標籤集

| 維度 | 值 | 適用判準 |
|---|---|---|
| `handling`（必填） | `ai` | 下一步 AI 可以在現有授權內完成，並交出可審查的成果。 |
| | `human` | 下一步要我做：做判斷、提供資訊、驗收，或是只有我能做的操作。 |
| `status` | 不貼 | 待整理：需求、範圍或完成條件還沒釐清。 |
| | `ready` | 內文有明確的 `## 完成條件`，可以開始。 |
| | `doing` | 有人在做，AI 或我都算。也當作「已被接手」的標記，避免兩個 AI session 撿到同一張。 |
| | `blocked` | 在等外部事件，例如下一批資料、第三方回覆或某個日期。要寫明在等什麼。 |
| `priority`（選填） | `high` | 目前的目標被它卡住，或是近期已經答應別人要做。 |
| | 不貼 | 一般。 |
| | `low` | 有價值但可以延後，碰到相關程式時再順手處理。 |
| `type`（選填） | `feature` | 新增或擴充使用者看得到的功能。 |
| | `bug` | 原本該有的行為壞掉了。 |
| | `chore` | 重構、維護、建置、更新依賴等例行工作。 |
| | `docs` | 主要成果是文件。 |
| | `research` | 先蒐集證據或做實驗，再決定後續要做什麼。 |
| 不是任務 | `note` | 參考資料、會議紀錄、長期清單這類只用來放資訊的 issue。所有工作清單都排除它。 |

- 沒有「待驗收」狀態：AI 交出成果後，下一步就是我驗收，所以改成 `handling/human`。
- `type` 的分類以軟體開發為主，寫書、整理資料這類 repo 可以只貼 `research` 或完全不貼。

## 3. 平台命名與單選

| 平台 | 寫法 | 同一維度只留一個值的方式 |
|---|---|---|
| GitHub | `handling/ai` | 沒有內建機制，靠 §6 的「換值時一併移除舊值」維持。 |
| GitLab | `handling::ai` | scoped label，貼上同一 scope 的新值時，舊值自動被取代。 |
| Forgejo | `handling/ai` | 標籤設為 exclusive，`/` 前面的部分就是 scope，效果同 GitLab。 |

`note` 在三個平台都不帶前綴。

參考：[GitLab scoped labels](https://docs.gitlab.com/user/project/labels/)、[Forgejo label 設定](https://forgejo.org/docs/v15.0/contributor/customization/)。

## 4. 顏色

### 4.1 規則

1. **一個維度一個色系**：`handling` 藍、`status` 綠、`type` 紫。
2. **同一維度內，越需要人注意的值，顏色越深、越飽和**。不需要注意的值用淡色。
3. **紅色和琥珀色保留給警示**：紅色只用在 `priority/high`，琥珀色只用在 `status/blocked`。
   只有這兩個標籤可以不照所屬維度的色系；其他標籤（包括 repo 自己加的）都不能用這兩種顏色。
4. **選填或輔助用的標籤用低彩度的顏色**：`type` 所有值同一個淡紫，`note` 用近白色。
5. **顏色只是輔助**：名稱已帶前綴，不靠顏色也能分辨，色盲也能從文字判斷。文字顏色交給平台依背景自動決定。
6. **repo 自己加的標籤**用棕色或灰色系，不用藍、綠、紫。

### 4.2 色票

| 標籤 | 色碼 | 說明 |
|---|---|---|
| `handling/human` | `#1D4ED8` | 深藍：我的待辦 |
| `handling/ai` | `#93C5FD` | 淺藍 |
| `status/ready` | `#2DA44E` | 深綠：可以開始 |
| `status/doing` | `#A7F3D0` | 淺綠 |
| `status/blocked` | `#F59E0B` | 琥珀：警示 |
| `priority/high` | `#D73A4A` | 紅：警示 |
| `priority/low` | `#C9CED6` | 灰 |
| `type/*` | `#D8CCF5` | 淡紫，所有值同一色 |
| `note` | `#F3F4F6` | 近白 |
| repo 專屬標籤 | 例如 `#D9C6A5`、`#8B949E` | 棕、灰色系 |

`labels.yaml` 用 `"#RRGGBB"` 格式存色碼（要加引號，YAML 會把 `#` 開頭當成註解）。
GitHub API 要求色碼不帶 `#`；Forgejo 回傳的色碼也不帶 `#`，同步工具比對時要先去掉。

## 5. 工作清單

| 清單 | 條件 | 排序 |
|---|---|---|
| AI 可接手 | Open ＋ `handling/ai` ＋ `status/ready`，且沒有被其他 issue 擋住 | `high` → 一般 → `low`，同級內舊的優先 |
| 我要處理 | Open ＋ `handling/human`，排除 `status/blocked` | 同上 |
| 待整理 | Open，沒有 `status`，也沒有 `note` | 舊的優先 |
| 卡住 | Open ＋ `status/blocked` | 定期檢查等待條件是否已解除 |

## 6. AI 操作規範

| 時機 | 標籤變化 | 另外要做的事 |
|---|---|---|
| 接手 | `status/ready` → `status/doing` | 先確認內文有 `## 完成條件`。沒有就不接，改成 `handling/human` 並留言說明缺什麼。 |
| 碰到需要我判斷的地方 | `handling/ai` → `handling/human`，`status/doing` 不變 | 留言寫明要我決定什麼、有哪些選項、AI 傾向哪一個。 |
| 交出成果 | `handling/ai` → `handling/human` | 附上 PR/MR 或結論的連結。 |
| 被外部事件擋住 | → `status/blocked` | 留言寫明在等什麼，以及等到之後要做什麼。 |
| 被其他 issue 擋住 | 標籤不變 | 用平台的依賴功能連到擋住它的 issue。 |

- 改同一維度的值時，一律同時移除舊值，例如 `gh issue edit --add-label status/doing --remove-label status/ready`。
- AI 不自行關閉 issue、不 merge，也不做需要額外授權的操作，例如發布、付款、對外發言。

## 7. Issue 範本

在網頁上開 issue 時，用範本確保內文有 `## 完成條件`，並預先貼上 `handling/human`。
範本只在網頁生效，AI 透過 API 開 issue 時不會套用，所以 AI 仍以 §6 為準。

| 平台 | 範本位置 |
|---|---|
| GitHub | `.github/ISSUE_TEMPLATE/` |
| GitLab | `.gitlab/issue_templates/` |
| Forgejo | `.forgejo/ISSUE_TEMPLATE/`（也讀 `.gitea/`、`.github/`） |
