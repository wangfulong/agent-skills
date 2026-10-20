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
| [`plain-tech-zh`](plain-tech-zh/SKILL.md) | 对代码库提问、要求讲解技术概念 / 架构 / 机制，或写教学文档 | React 官方文档式教程文风：先定义再举例、概念用代码原名不用比喻、同一对象全文同名、描述性标题、只讲当前状态、前置条件留在动作之前、代码片段从文件原样引用并标 `path:line`、教学文档收尾加「检查你的理解」 |

## 添加新 skill

1. 新建目录 `<skill-name>/SKILL.md`。frontmatter 需要 `name` 和 `description` 两个字段；**description 是唯一的触发依据**——写清楚"什么时候用 + 做什么"，宁可写得主动一点。
2. 正文给规则时顺带解释为什么，模型遵守得更好；保持精简（500 行以内）。
3. push 之后在本地 `npx skills update -g` 生效。
