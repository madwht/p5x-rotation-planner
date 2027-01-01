# Agent Skill 版

> [!WARNING]
> **已录入大部分数据，部分技能等级、倍率和触发机制仍待核实。** 目前收录 70 名同伴、490 档意识、143 件同伴武器和 156 张面具。收录数量按图鉴条目统计。部分关卡计分和装备联动还需要实战核对，模拟分数与排名可能有偏差。

[下载 Skill](https://github.com/madwht/p5x-rotation-planner/releases/latest/download/P5X-Agent-Skill.zip) · [反馈 Skill 问题](https://github.com/madwht/p5x-rotation-planner/issues/new?template=skill.yml) · [返回首页](../)

**B 站 · Taylan有点懒**


## v7.1.6 新命令

在完整解压的 Skill 根目录执行。workbench 打开图形界面，需要本机 Tk。history 只读，edit-example 生成新轴，retest 批量复测并输出失败清单。

```powershell
python -B -X utf8 scripts/p5x.py history -i examples/kasumi-46.json
python -B -X utf8 scripts/p5x.py workbench -i examples/kasumi-46.json
python -B -X utf8 scripts/p5x.py edit-example -i examples -o my-axis.json
python -B -X utf8 scripts/p5x.py retest -i examples/kasumi-retest.json -o my-report
```

[完整说明及面板字段](../WORKFLOW.md)。先冻结预测，再检查同一击的面板、增益、伤害和自动追加。通过记录留在本地，只把差异交给 Agent。侧栏实战模式不保存战斗记录，旧设备复核脚本属于核对流程。

## V7 · 先提出打法，再用程序验证

将完整 Skill 目录交给能在本地运行程序的 Agent，附上自己的档案或已核对回放。没有原轴也可以从档案开始。

> 请用 $p5x-rotation-planner 优化我的双队总分。先看关卡、配速、关键技能与资源冲突，提出几种有理由的分配。短测后用相同手牌和计分条件复查关键改动。告诉我哪几步最值得改、另一队损失多少、哪些高分依赖待核机制。不要操作游戏。

### V7 改了哪些决策

1. **排前先选候选。** 从真实档案和爆发窗口推导技能顺序与资源门槛。区分不合法、模型不支持和推测收益偏低。给有区别的备选保留试探机会。
2. **算整组机会成本。** 双队争面具、公会战换协战时，补齐被挤占的一方，比较所有场次的加权合计。
3. **根据证据迭代。** 先用小池短测，按第一处差异决定改目标、换装备、调时点、重新配对或精算。高分异常就检查漏触发和计分条件。达到目标、预算耗尽或没有值得追查的方向时停止。
4. **给玩家能照着打的方案。** 说明主要动作、前提、替代方案和分差，附回放。区分实际成绩、模拟候选与有利牌序下的结果。

包内 `references/commands.md` 附双队争用面具、三场协战、琴音增益目标、绫香关锁交接和万象自动触发等脱敏案例。案例帮助设计对照，不给特定角色设通用优先权。V7 沿用 v6.561.12 的战斗规则，未改动旧模型的触发判定。运行 `version` 时查看「发行版本」v7.0.0。标识 V6-561-Layers.12 用于追溯计算核心。

### 新指令「重建后台操作」

把下面这句话发给已加载 Skill 的 Agent 即可。

> 重建后台操作

如果需要指定 Skill，可以说“用 $p5x-rotation-planner 重建后台操作”。也可追加“仅离线演练”或“继续上次校准”。这是自然语言指令，不需要在命令行输入。Agent 先检查依赖、准备模板并完成合成画面演练，再根据玩家授权与本机资料校准。详见[重建指令与界面适配步骤](rebuild.md)。

读取设备、导航与战斗确认分别授权。普通排轴不需要模拟器。玩家仍要自行进入战斗、选择技能与目标。程序仅对匹配的已校准确认页提供操作配套，不能直接无人值守完成战斗。

## 安装与试用

解压并保留整个 `p5x-rotation-planner` 文件夹。在支持本地 Skill 的 Agent 中加载该目录，或直接让 Agent 阅读 `SKILL.md` 并按说明运行随包程序。计算需要 Python 3.10 或更高版本。识图和设备控制均为可选功能。

在解压的 Skill 目录里可运行以下演示。最后一行只会打印反馈地址。

```text
python -B -X utf8 scripts/p5x.py version
python -B -X utf8 scripts/p5x.py validate -i examples/demo.json
python -B -X utf8 scripts/p5x.py layered -i examples/demo.json --seconds 30 --replay-out demo-replay.json --html demo.html
python -B -X utf8 scripts/p5x.py feedback-link
```

## 优化已有出手

`limits` 读取循环与行动范围。`adjust` 使用原轴或已核对回放，保留实战前缀、手牌和锁定步骤。Agent 负责整理输入和解释结果，计算由随包离线程序执行。下面是可在解压目录内运行的短局示例，输出文件请用新文件名。

```text
python -B -X utf8 scripts/p5x.py limits -i examples/demo.json
python -B -X utf8 scripts/p5x.py adjust -i examples/demo.json --axis examples/adjust.json --seconds 30 --html direct.html -o direct.json
python -B -X utf8 scripts/p5x.py adjust -i examples/demo.json --axis examples/linked.json --seconds 30 --html linked.html --replay-out linked-replay.json -o linked.json
```

- **只换招**是默认模式。可变角色按场次指定，未选人物、出手时点及手牌保持原样。行首加 `!` 可锁住单步。
- **允许联动**需由玩家明确选择。在 `--axis` 文件中按场次指定「自动定位」「移动支援」「关联换招」「交换高光」「移动高光」「锁定角色」「候选刀」和预算。**检查与修复**模式只给出最早冲突及建议，不改写原轴。
- 查看 `结果.方案对照` 的名次、模拟分差和修改处数。「建议尝试」优先保留本次最高增益的 80%，再比较改动处数和跨位高光。相同名次代表同一方案。
- `layered` 可重复传入 `--seed-replay` 导入多份参考回放，旧分不会直接参与新排名。可用 `--workers` 选择并行进程数。循环、手牌代码、断点和复算示例见包内 `references/commands.md`。

原轴优化和分层结果是候选。只有在固定阵容与完整配置下，且 `求解.最优已证` 为真，才可报告限定条件下的模型最优。未知手牌择优不保证实战发牌。

## 核对个人档案、面具和药品

在“配置 → 自由排轴 → 技能面具”填写每个技能允许加入的面具，例如 `{"反叛":["虹蛇","马卡布"]}`。只有玩家指定的面具参与新增技能试排。请核对未登记搭配。

```text
python -B -X utf8 scripts/p5x.py check-inputs -i examples/demo.json
python -B -X utf8 scripts/p5x.py mask-skills -i examples/masks.json --mask 加百列
python -B -X utf8 scripts/p5x.py mask-skills -i examples/highlights.json
python -B -X utf8 scripts/p5x.py medicines -i examples/demo.json
```

把演示文件替换为自己的本地 JSON 路径即可核对现有数据。实装技能在“面具技能”字段，“技能面具”只指定新增候选的目标。效果相同的主角高光共用冷却。普通药品按场次设置库存，夏日美波有两朵花时可在同一回合连续开两次处方。用药步骤由玩家手动操作。

档案校验通过仅表示输入结构有效。部分角色的技能等级仍按基础等级和意识推算，面具 Lv.9 数值只覆盖已核入口。详见包内 `references/mask-skills.md`、`references/medicines.md` 和模型核查清单。旧搜索断点请用原版继续。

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
