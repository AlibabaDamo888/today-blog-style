# today-blog-style

```yaml
skill: blog-style
repo: https://github.com/AlibabaDamo888/today-blog-style
for: Today (todayai.cn) local skill
category: writing
what: "从你或客户写的 5–10 篇文章里量出写作习惯（句长、词汇、过渡词、常用说法），生成一份可复用的声音档案，让后续 AI 写稿像本人。"
use_when:
  - "想让 AI 用你的口吻写博客"
  - "要建一个写风基线"
  - "感觉 AI 写的和你的文章一眼两样"
not_for:
  - "判断作者是谁（不是鉴定工具）"
  - "润色单篇文章"
triggers:
  - "学我写文章的风格"
  - "建个写作声音档案"
  - "让我口吻的博客"
  - "分析下他们文章的文风"
skill_path: ~/.today/skills/user/blog-style/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-blog-style.git ~/.today/skills/user/blog-style
commands:
  - "读 references/upstream-skill.md 的完整流程（AgriciDaniel/claude-blog）"
input: "5–10 篇文章"
output: "写作声音档案（含示例与规则）"
runtime: "纯提示词"
upstream: https://github.com/AgriciDaniel/claude-blog
upstream_stars: "3251"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [AgriciDaniel/claude-blog](https://github.com/AgriciDaniel/claude-blog)（2026-12-28：3251 ★ · MIT · 最近更新 2026-12-15）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-blog-style.git ~/.today/skills/user/blog-style
```

「拿我这几篇文章，整理一份写作风格档案」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[AgriciDaniel/claude-blog](https://github.com/AgriciDaniel/claude-blog)

## 许可证

MIT，见 `LICENSE`。
