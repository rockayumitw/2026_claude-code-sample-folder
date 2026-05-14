---
name: commit
description: 當使用者要求產生 commit message、commit 訊息、git commit 時使用。會讀取 git diff，依團隊格式產生繁體中文的 conventional commit。
---

# Commit Message 產生器

當使用者要求 commit 時，請依照以下步驟：

## 執行步驟

1. 跑 `git diff --staged`（沒有 staged 就跑 `git diff`）讀取修改內容
2. 分析這次修改的「主要意圖」（新功能 / 修 bug / 重構 / 文件 / 測試）
3. 依下列格式產出**繁體中文** commit message
4. 如果改動涵蓋多個範圍，列出主要那一個就好

## 格式

```
類型(範圍)：簡述
```

## 類型對照

- `feat`：新功能
- `fix`：修 bug
- `refactor`：重構，不改變行為
- `docs`：文件
- `test`：測試

## 範例

- `feat(bmi)：新增歷史紀錄功能`
- `fix(login)：修正 token 過期未重新登入`
- `refactor(api)：抽出共用 fetch 包裝`
