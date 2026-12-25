# project-navigator

跨平台项目启动装配、防臃肿选型与轻量进度导航：用大白话帮用户理清需求、过滤常见 AI 开发坑点与重型套件膨胀风险，一次配齐刚需专业底座并落盘单文件进度状态，随时可查进度、验收切片或在卡壳时做防冲突定向救场。

- 版本：1.2.0
- 技能目录：`skills/project-navigator/`

## 安装

选择 `skills/project-navigator`，保留 `SKILL.md` 和 `references/`。

```text
使用 $skill-installer，从 GreedyWhale/oh-my-skills 安装 skills/project-navigator。
```

也可以克隆本仓库后，将 `skills/project-navigator/` 完整复制到个人技能目录，例如 `~/.agents/skills/project-navigator/`、`~/.gemini/config/skills/project-navigator/`、`~/.claude/skills/project-navigator/` 或 `~/.cursor/skills/project-navigator/`。目标已存在时先检查版本和本地修改，不要直接覆盖。

## 调用

### 1. 启动新项目或接手已有项目

**想法还很模糊（0→0.1，直接丢原始念头即可）**：

```text
使用 $project-navigator，我想做一个 [大方向，如游戏 / 效率小工具]，但具体玩法和形态还没定。
```

**方向已大致明确（0.1→1）**：

```text
使用 $project-navigator，启动这个项目：[一句话描述产品与目标用户]。
```

### 2. 跨会话或跨工具查进度与下一步

```text
使用 $project-navigator，看看当前进度和下一步。
```

### 3. 当前功能阶段收口与验收

```text
使用 $project-navigator，验收当前切片。
```

### 4. 开发中途遇到专业卡点（防冲突定向救场）

```text
使用 $project-navigator，这块做出来的效果不行（或卡住了），帮我排查并给个不冲突的解决或补位方案。
```

## 适用边界与配合说明

- 适用于需要**清晰进度掌控感、动态拼装多 Skill、避免重文档和形式主义复盘**的新项目启动与迭代开发；不要求使用者提前写清专业规格或自行判断该装什么插件。
- **职责边界**：本技能只负责选型、防臃肿体检、环境装配、进度导航与中途救场，**不会越权替专业 Skill 亲自做需求深挖或创意策划**；若开局连产品形态都尚未确定（0→0.1 创意空白），会先仅装配探索期 Skill，等形态收敛后再配开发与验收底座。
- 本技能不绑定任何具体框架、组件库或编程平台；若项目已通过 [project-rules-init](../project-rules-init/README.md) 初始化两层规则，本技能会保留并复用已有规则，不覆写用户定制。
- 涉及大胆原创品牌/产品官网创意视觉时，可在装配插槽 B 中搭配 [interactive-visual-director](../interactive-visual-director/README.md) 或 [spatial-experience-director](../spatial-experience-director/README.md)。

## 参考资料

- [多 Skill 组合最佳实践蓝图（三层解耦模式、垂直切片与重型套件拆包样本）](references/multi-skill-best-practice.md)
