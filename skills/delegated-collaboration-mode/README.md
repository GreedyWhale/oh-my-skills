# delegated-collaboration

让协调模型把需求写成可转交给执行模型的指令，并根据执行报告验收。

- 版本：1.0
- 技能目录：`skills/delegated-collaboration-mode/`

## 安装

选择 `skills/delegated-collaboration-mode`，保留 `SKILL.md` 和 `DELEGATED_COLLABORATION_PROMPT.md`。

```text
使用 $skill-installer，从 GreedyWhale/oh-my-skills 安装 skills/delegated-collaboration-mode。
```

本技能用于**协调模型**（例如与用户对话的 ChatGPT），不要安装到负责实际编码的执行模型（如 Codex）上，以免混淆执行职责。

## 调用

安装后在与用户协作的模型中调用：

```text
使用 $delegated-collaboration，进入委派协作模式，把以下需求转成可直接交给执行模型的指令。
```

常见触发场景还包括「给我 Codex 指令」「审核执行报告」等。
