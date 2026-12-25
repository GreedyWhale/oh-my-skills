# oh-my-skills

个人维护的 AI skills 集合。每个技能独立存放在 `skills/<skill-name>/`，包含自己的 `SKILL.md`、`README.md` 和所需资源，可以单独安装、使用和维护。

## 技能目录

| 技能 | 用途 | 版本 |
|---|---|---|
| [project-rules-init](skills/project-rules-init/README.md) | 为新项目或已有项目初始化通用 AI 总则与项目专项规则，保留已有约束，区分已配置、不适用和尚未配置的要求 | 1.1.0 |
| [delegated-collaboration](skills/delegated-collaboration-mode/README.md) | 让协调模型把需求写成可转交给执行模型的指令，并根据执行报告验收 | 1.0 |
| [say-it-plainly](skills/say-it-plainly/README.md) | 把绕口的回答、文档和界面文案改成读者一遍能懂的表达 | 1.0.0 |
| [interactive-visual-director](skills/interactive-visual-director/README.md) | 为品牌官网、产品官网和交互体验构思原创视觉，用可观看的作品验证方向，并在开发中保留已获认可的创意 | R2 |
| [spatial-experience-director](skills/spatial-experience-director/README.md) | 为产品或品牌官网构思、验证和制作具有主动视角与实时空间交互的体验，覆盖空间探索、视觉资产、艺术指导及整站交付 | 未标注 |
| [project-navigator](skills/project-navigator/README.md) | 跨平台项目启动装配、防臃肿选型与轻量进度导航：理清模糊需求、对重型套件拆包体检、开局配齐刚需底座并维护单文件进度状态，随时可查进度或在卡壳时防冲突救场 | 1.1.0 |

每个技能的安装、调用方式和注意事项见对应 `README.md`。

## 安装与使用

选择需要的技能，将对应的整个目录安装到工具的技能目录；不要把仓库根目录作为一个技能安装。

例如，使用 Codex 的 skill-installer：

```text
使用 $skill-installer，从 GreedyWhale/oh-my-skills 安装 skills/project-rules-init。
```

也可以克隆本仓库后，将 `skills/project-rules-init/` 完整复制到个人技能目录，例如 `~/.agents/skills/project-rules-init/`。保留技能自带的所有子目录；如果目标已存在，先检查版本和本地修改，不要直接覆盖。

安装后，在目标项目中调用对应技能。具体安装要求、调用方式和运行边界以各技能的 `README.md` 为准。安装技能与在项目中执行技能是两个步骤。

## 集合维护

- 新技能放入独立的 `skills/<skill-name>/` 目录，并更新上方目录表。
- 每个技能的使用说明写在自身 `README.md` 中，目录表只保留一行摘要，不在本文件展开单个技能的细节。
- 技能的脚本、模板、参考资料和界面元数据随技能存放，不将单个技能的内容展开到仓库根目录。
- 每个技能自行说明依赖和验证入口；集合不预设所有技能使用相同技术栈或规则。
- 更新已有技能时保留其版本、用户定制及兼容性边界，不自动影响其他技能或已安装副本。
