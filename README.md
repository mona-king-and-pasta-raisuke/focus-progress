# Focus Progress

一個用於 Codex 的 ADHD 友善進度管理技能，將人的理解、決策與批准進度，和 Agent 的執行工作分開記錄。

## 功能

- 用 `ROADMAP.md` 保存大型任務的順序與依賴。
- 用 `PROGRESS.md` 追蹤一個當前 Human review 任務及五個證據檢查點。
- 分開顯示待決策事項、最後批准關卡與 Agent 工作。
- 明確指出使用者現在需要做什麼，或目前不需要行動。
- 支援閱讀書籤與恢復工作，並在授權範圍內先完成 Agent 可執行的準備。

## 安裝

將本 repository 複製到 `~/.codex/skills/focus-progress`。若該目錄已存在，請先備份，避免覆蓋自訂內容。

## 使用

在 Codex 中輸入：

```text
Use $focus-progress to track this task.
```

也可以要求「書籤到這裡」或「從 Review 書籤繼續」。

## 檔案

- `SKILL.md`：技能指令。
- `agents/openai.yaml`：顯示名稱與預設提示。

`ROADMAP.md` 和 `PROGRESS.md` 是使用技能時產生的專案狀態，不包含在此技能套件內。
