# project-rules-init

为新项目或已有项目初始化通用 AI 总则与项目专项规则，保留已有约束，区分已配置、不适用和尚未配置的要求。

- 版本：1.1.0
- 技能目录：`skills/project-rules-init/`

## 安装

选择 `skills/project-rules-init`，保留 `SKILL.md`、`assets/`、`references/` 和 `scripts/`。

```text
使用 $skill-installer，从 GreedyWhale/oh-my-skills 安装 skills/project-rules-init。
```

也可以克隆本仓库后，将 `skills/project-rules-init/` 完整复制到个人技能目录，例如 `~/.agents/skills/project-rules-init/`。目标已存在时先检查版本和本地修改，不要直接覆盖。

## 调用

安装后在目标项目中调用：

```text
使用 $project-rules-init，为当前项目初始化总则与项目专项规则，按现有项目证据完成适用项配置。
```

## 验证

受控验证命令（在仓库根目录执行，要求 POSIX 环境和 Python 3.10+）：

```sh
python3 skills/project-rules-init/scripts/validate.py
```

该命令仅验证本技能，需监督运行，不通过力覆盖或暂存工作区绕过。它检查初始化、重复使用、保留修改、冲突和符号链接边界，以及包内链接与发布哈希；这些结构性检查不代表推断出的项目绑定或策略选择已经正确。维护源仓库时可加 `--source-general /absolute/path/to/docs/engineering/project-rules.md` 检测打包基线是否过期。
