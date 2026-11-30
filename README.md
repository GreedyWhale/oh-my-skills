# oh-my-skills

个人维护的 AI skills 集合。每个技能独立存放在 `skills/<skill-name>/`，包含自己的 `SKILL.md` 和所需资源，可以单独安装、使用和维护。

## 技能目录

| 技能 | 用途 | 版本 |
|---|---|---|
| [project-rules-init](skills/project-rules-init/SKILL.md) | 为新项目或已有项目初始化通用 AI 总则与项目专项规则，保留已有约束，区分已配置、不适用和尚未配置的要求 | 1.1.0 |
| [delegated-collaboration](skills/delegated-collaboration-mode/SKILL.md) | 让协调模型把需求写成可转交给执行模型的指令，并根据执行报告验收 | 1.0 |
| [say-it-plainly](skills/say-it-plainly/SKILL.md) | 把绕口的回答、文档和界面文案改成读者一遍能懂的表达 | 1.0.0 |
| [interactive-visual-director](skills/interactive-visual-director/SKILL.md) | 为品牌官网、产品官网和交互体验构思原创视觉，用可观看的作品验证方向，并在开发中保留已获认可的创意 | R2 |
| [spatial-experience-director](skills/spatial-experience-director/SKILL.md) | 为产品或品牌官网构思、验证和制作具有主动视角与实时空间交互的体验，覆盖空间探索、视觉资产、艺术指导及整站交付 | 未标注 |

## 安装与使用

选择需要的技能，将对应的整个目录安装到工具的技能目录；不要把仓库根目录作为一个技能安装。

例如，使用 Codex 的 skill-installer：

```text
使用 $skill-installer，从 GreedyWhale/oh-my-skills 安装 skills/project-rules-init。
```

也可以克隆本仓库后，将 `skills/project-rules-init/` 完整复制到个人技能目录，例如 `~/.agents/skills/project-rules-init/`。保留技能自带的所有子目录；如果目标已存在，先检查版本和本地修改，不要直接覆盖。

安装后，在目标项目中调用：

```text
使用 $project-rules-init，为当前项目初始化总则与项目专项规则，按现有项目证据完成适用项配置。
```

具体运行要求、边界和验证方式以各技能的 `SKILL.md` 为准。安装技能与在项目中执行技能是两个步骤。

### spatial-experience-director

安装时选择 `skills/spatial-experience-director`，保留 `SKILL.md` 和整个 `references/` 目录。该技能未声明版本号，目录表按原文件标注。

```text
使用 $skill-installer，从 GreedyWhale/oh-my-skills 安装 skills/spatial-experience-director。
```

安装后，可在目标项目中调用：

```text
使用 $spatial-experience-director，为当前产品官网构思空间体验，先制作可操作片段，验证主动视角与实时反馈，再根据认可的方向完成整站。
```

适用于需要主动观察、空间探索、感官氛围和艺术指导的官网新作，以及已有此类作品的制作、审核与迭代。普通界面和仅需滚动动效的页面采用常规工作方式；更广泛的原创网页视觉构思可参阅 [interactive-visual-director](skills/interactive-visual-director/SKILL.md)。

新建完整空间体验时，初期同时读取 [空间创作指导](skills/spatial-experience-director/references/spatial-creative-direction.md) 与 [视觉资产与艺术指导](skills/spatial-experience-director/references/visual-asset-direction.md)；局部维护按影响范围读取。技能不绑定固定技术栈或素材工具，执行时需核实目标项目可用的素材来源、许可、制作、运行和视觉观察能力。

该技能没有独立脚本或构建入口。维护技能文档时检查主文件的名称与描述、两份参考资料是否完整、本地相对链接是否可解析，并运行 `git diff --check`。实际作品须按技能要求使用目标项目的构建与检查方式，核验主动视角、实时反馈、整站路径、代表性设备及降级状态；文档检查不代表作品已经通过体验或视觉验收。

## 集合维护

- 新技能放入独立的 `skills/<skill-name>/` 目录，并更新上方目录表。
- 技能的脚本、模板、参考资料和界面元数据随技能存放，不将单个技能的内容展开到仓库根目录。
- 每个技能自行说明依赖和验证入口；集合不预设所有技能使用相同技术栈或规则。
- 更新已有技能时保留其版本、用户定制及兼容性边界，不自动影响其他技能或已安装副本。

当前 `project-rules-init` 的受控验证命令（在仓库根目录执行，要求 POSIX 环境和 Python 3.10+）：

```sh
python3 skills/project-rules-init/scripts/validate.py
```

该命令仅验证此技能，不代表整个集合未来新增的技能都已验证。
