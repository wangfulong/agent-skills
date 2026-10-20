# agent-skills

wangfulong 的个人 [Agent Skills](https://github.com/vercel-labs/skills) 仓库：通用、跨项目的技能，装到 user scope 后所有项目生效。

## 安装

```bash
# 全部安装到 user scope（~/.claude/skills，所有项目生效）
npx skills add wangfulong/agent-skills -g -y

# 只装某一个
npx skills add wangfulong/agent-skills -g -s plain-tech-zh -y

# 更新到最新版本
npx skills update -g
```

去掉 `-g` 则只装到当前项目（`.claude/skills/`）。

## Skills

| Skill | 触发场景 | 说明 |
|-------|---------|------|
| [`plain-tech-zh`](plain-tech-zh/SKILL.md) | debug（为什么会 X）、流程（X 之后发生了什么）、意图（为什么这样设计），以及讲解技术概念或写说明文档 | 先认出问题类型、第一段回答它；用代码原名；调用链上每个函数标 `path:line`；「为什么」写出处或标推断；句间因果用连接词写出来；每段第一句是答案 |

## 添加新 skill

1. 新建目录 `<skill-name>/SKILL.md`。frontmatter 需要 `name` 和 `description` 两个字段；**description 是唯一的触发依据**——写清楚"什么时候用 + 做什么"，宁可写得主动一点。
2. 正文给规则时顺带解释为什么，模型遵守得更好；保持精简（500 行以内）。
3. push 之后在本地 `npx skills update -g` 生效。
