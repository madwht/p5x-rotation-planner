# Agent Skill 版

> [!WARNING]
> **数据尚未完整录入。** 部分角色、武器、面具技能和关卡机制仍待补录或实战核对。模拟分数和方案排名都可能与实战不同，请结合游戏内结果判断。

[下载 Skill](https://github.com/madwht/p5x-rotation-planner/releases/latest/download/P5X-Agent-Skill.zip) · [反馈 Skill 问题](https://github.com/madwht/p5x-rotation-planner/issues/new?template=skill.yml) · [返回首页](../)

**B 站 · Taylan有点懒**

在“配置 → 自由排轴 → 技能面具”填写每个技能允许加入的面具，例如 `{"反叛":["虹蛇","马卡布"]}`。只有玩家指定的面具参与新增技能试排。请核对未登记搭配。

已发布的 v6.561.7 沿用验收包，部分位置仍显示“本地试用”或“预览”。

解压并保留整个 `p5x-rotation-planner` 文件夹。在支持本地 Skill 的 Agent 中加载该目录，或直接让 Agent 阅读 `SKILL.md` 并按说明运行随包程序。计算需要 Python 3.10 或更高版本。识图和设备控制均为可选功能。

在解压的 Skill 目录里可运行以下演示。最后一行只会打印反馈地址。

```text
python -B -X utf8 scripts/p5x.py version
python -B -X utf8 scripts/p5x.py validate -i examples/demo.json
python -B -X utf8 scripts/p5x.py layered -i examples/demo.json --seconds 30 --replay-out demo-replay.json --html demo.html
python -B -X utf8 scripts/p5x.py feedback-link
```

## 按人物选择启示

默认读取每个角色当前穿的套装。每人只勾一套就固定使用，勾多套才比较。示例中 R002 比较两套，R015 固定一套。确认后将本次选择另存到新文件，角色原装保持不变。

```text
python -B -X utf8 scripts/p5x.py revelations -i examples/revelations.json
python -B -X utf8 scripts/p5x.py revelations -i examples/revelations.json --trace examples/choose-sets.json --confirm -o trial.json
python -B -X utf8 scripts/p5x.py validate -i trial.json
```

[Windows 八步流程](../offline/)与 Skill 使用相同的计算程序。随包的小型验证样例保留原长度。当前关卡排轴按整场总分排名。

## 更新与公会战

```text
python -B -X utf8 scripts/p5x.py check-update
python -B -X utf8 scripts/p5x.py catalog --kind 启示
python -B -X utf8 scripts/p5x.py guild-template -o guild.json
python -B -X utf8 scripts/p5x.py guild-validate -i guild.json
python -B -X utf8 scripts/p5x.py guild -i guild.json --seconds 60 --html guild.html --replay-out guild-replay.json -o guild-result.json
python -B -X utf8 scripts/p5x.py guild-replay -i guild-replay.json
```

无配置的 `guild-template` 生成演示数据。实际借用角色和首领条件详见包内 `references/guild.md`。版本检查会返回本机标签、当前最新稳定版、[默认下载链接](https://github.com/madwht/p5x-rotation-planner/releases/latest/download/P5X-Agent-Skill.zip)和可用的校验值。无需提供任何登录凭据。网络不通时跳过检查。

个人排轴时，请先与 Agent 核对资料来源、角色、关卡、半场和计分目标。可用现有档案、手填表格或已遮挡个人信息的截图。设备读取需单独许可，战斗操作另行确认。模拟器适配只完成了离线测试。

反馈可按 `references/feedback.md` 生成本地预览。请检查脱敏内容，使用本页顶部的表单自行提交。即使移除了昵称和 UID，整套数值仍可能暴露个人配置。
