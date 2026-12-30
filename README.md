# today-fluent-review

```yaml
skill: fluent-review
repo: https://github.com/AlibabaDamo888/today-fluent-review
for: Today (todayai.cn) local skill
category: learning
what: "Fluent 今日复习队列：取出 SM-2 算法排到期的词与表达，逐条快问快答；忘了就重排，记住就推后下次复习时间。"
use_when:
  - "「今天该复习什么」「把到期的词过一遍」"
not_for:
  - "新词学习（用 fluent-vocab）"
  - "改间隔算法本身"
triggers:
  - "今天复习什么"
  - "把到期的词过一遍"
  - "到期复习"
skill_path: ~/.today/skills/user/fluent-review/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-fluent-review.git ~/.today/skills/user/fluent-review
commands:
  - "读 references/upstream-skill.md 的完整流程（m98/fluent）"
input: "无"
output: "今日复习 + 回写"
runtime: "纯提示词 + 脚本"
upstream: https://github.com/m98/fluent
upstream_stars: "536"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [m98/fluent](https://github.com/m98/fluent)（2026-12-28：536 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-fluent-review.git ~/.today/skills/user/fluent-review
```

说「把今天到期的词过一遍」。

## 实测（2026-12-28，Today Linux 沙箱）

脚本同 fluent-vocab 一套（scripts/read-db.py 实测可跑）。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
scripts/read-db.py
scripts/update-db.py
```

## 致谢

- 上游：[m98/fluent](https://github.com/m98/fluent)

## 许可证

MIT，见 `LICENSE`。
