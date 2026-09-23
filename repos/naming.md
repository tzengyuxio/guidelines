# Repo 命名規範

個人 repo 的命名規範，GitHub、GitLab、Forgejo 共用。與 [topics.md](topics.md) 搭配使用。

## 1. 規則

1. **全小寫，單字之間用 `-`**。不用底線、大寫或點。
   例外只有平台規定的名稱，例如 `homebrew-tap`、`<user>.github.io`。
2. **有自己名字的作品，用一個詞的專名**。可以是英文造字（`panimg`、`cartile`），也可以是拼音。
   拼音不標聲調，整串連寫，不用 `-` 分字（`gongheli`、`fangcun`）。
3. **沒有專名的，用 `<對象>-<用途>`**，對象放前面。依字母排序時，同一個對象的 repo 會排在一起
   （`claude-cost`、`claude-statusline`）。同一個對象在不同 repo 裡要用同一種寫法。
4. **名稱只描述內容**，不放類型或狀態，例如 `-tool`、`-wip`、`-old`、`-v2`。
   類型交給 topic 標示，狀態交給平台的封存功能。同一個專案在不同平台上（正本和鏡像）用同一個名字。

## 2. 既有 repo

規範只約束新開的 repo。既有 repo 不因為這份規範改名，因為改名會讓舊網址和本機的 remote 失效。
