---
name: fluent-review
description: "Fluent 今日复习队列：取出 SM-2 算法排到期的词与表达，逐条快问快答；忘了就重排，记住就推后下次复习时间。用户说「今天复习什么」时用。"
metadata:
  version: "today.1"
  today:
    category: learning
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Bash"
---

# fluent-review（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。本版脚本在 `scripts/`。

## 何时用 / 何时不用

- **用**：「今天该复习什么」「把到期的词过一遍」
- **不用**：新词学习（用 fluent-vocab）
- **不用**：改间隔算法本身

## 怎么做

1. `python3 scripts/read-db.py` 取到期队列（due）。
2. 逐条问，答后立刻判。
3. 会话结束用 `scripts/update-db.py` 批量回写下次时间。

## 规则

- 只取到期的条目，不多加。
- 复习结果要回写，不然下次还是同样的。
