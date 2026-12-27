# P5X 排轴器 · 心之海与公会战

**B 站 · Taylan有点懒**

同一个窗口切换心之海试炼与公会战，角色、武器、整套启示和面具共用。两个发行包使用同一套离线计算引擎和模型数据。

**公开测试版**　国服 5.6.1 数据快照。角色和装备仍有未核实的触发条件，适合比较同一配置下的方案。模拟值与游戏结算分开看。

## 下载最新稳定版

| 版本 | 适合谁 | 打开方法 |
| --- | --- | --- |
| **[下载 Windows 离线版 · x64](https://github.com/madwht/p5x-rotation-planner/releases/latest/download/P5X-Windows-Offline-x64.zip)** | 想直接选队、填面板、看出手表 | 完整解压，双击 `P5X_V6.exe`，保留旁边的 `_internal`。无需 Python 或 Agent。[操作说明](offline/) |
| **[下载 Agent Skill 版](https://github.com/madwht/p5x-rotation-planner/releases/latest/download/P5X-Agent-Skill.zip)** | 有能运行本地程序的 Agent | 解压，将整个 `p5x-rotation-planner` 文件夹交给 Agent，从 `SKILL.md` 开始。需要 Python 3.10 以上。[接入说明](skill/) |

[版本记录与全部附件](https://github.com/madwht/p5x-rotation-planner/releases) · [最新包 SHA-256 校验值](https://github.com/madwht/p5x-rotation-planner/releases/latest/download/SHA256SUMS.txt)

请选上表中的玩家包。GitHub 自动生成的 Source code 压缩包只包含此仓库中的说明和反馈模板。

上表使用固定的 Latest 下载地址，发布新版本后会自动指向新附件。Windows 点“更多 → 检查更新”。Skill 首次使用时核对一次，也可运行 `python -B -X utf8 scripts/p5x.py check-update`。检查失败不影响本地排轴，程序不会自动覆盖安装。

## 本次改动让排轴操作更方便

- 同一窗口分八步选环境、人物、面具、主角刀、技能、启示、搜索方式和搜索要求。详细设置按用途分组。旧档案载入后保留新版流程。
- 人物、面具和刀可一键或筛选后批量添加。人物表格内直接改意识、武器、改造、心象和启示。点角色姓名可展开面板。
- 默认勾选录角色时已装备的一套启示。每人单独选择，勾一套固定使用，勾多套才比较。Skill 增加 `revelations` 查询和另存选择。只折算已登记的套装效果，换套导致的单卡词条差异需要自行核对。
- 新排轴按完整战斗总分排名。修复保留名次下拉框，支持 1 至 10 名。限时和分层结果是候选，限定配置还需要完成证明才能称最优。

本次集中调整操作和搜索范围。实战分数、伤害和触发条件仍在校对，模拟指标只适合比较同条件方案。Windows 请完整解压后运行 `P5X_V6.exe`，在顶部点“操作说明”。Skill 用户从 `SKILL.md` 开始。

[查看新版八步操作和批量选择说明](offline/)

## 公会战 · 阏凶梦之扉

2026 年 12 月 28 日关卡快照为噬魔梦境。巴力西卜、萨麦尔、斯尔特可选一至三场，支持独立协战输入、资源预留和跨场互斥。每个首领的设置页都会标出特殊机制、弱点与难度系数。

已知首领血量就填血量，只有实战观察时可以填“第几轮第几位前已剩 1 血”。锁血时保留 1 HP。关锁不扣血，打空血条后进入虚弱并跳过下一次首领行动，减益不掉层。虚弱默认持续 2 回合、3 倍计分，可调整。结果标出关锁、触发和跳过行动的时点。有可比方案时会列出同一组动作的关锁分差。未核实的阈值不能当成实测值。

## 心之海试炼 · 核心控制区

虹晶岩窟场地含稳定领域和虹辉交映。上半被操控的巴风特，下半被操控的主天使与四名随从。详情窗口会区分游戏计分系数与模拟条件。

**只有限定阵容与配置的动作轴可以标为已证明最优。** 角色、装备、面具及首发、顺位、关卡、面板和手牌条件确定后，还须穷尽当前模型的合法行动，或得到有效证明。分层搜索、快速试排和超时未完成的结果均为候选。未知牌序择优代表可达情景，实战发牌没有保证。

## 反馈问题

[Windows 离线版反馈](https://github.com/madwht/p5x-rotation-planner/issues/new?template=offline.yml)　·　[Agent Skill 版反馈](https://github.com/madwht/p5x-rotation-planner/issues/new?template=skill.yml)　·　[查看已有问题](https://github.com/madwht/p5x-rotation-planner/issues)

请写明版本、玩法、Boss 或半场、复现操作、实际与预期，尽量定位到第几轮和哪次行动。GitHub Issues 公开可见。请先移除 UID、账号、设备标识、私人路径和未遮挡的截图。完整个人档案请留在本机。程序与 Skill 均不会自动投递问题。

本项目由玩家制作，与游戏官方无隶属关系。模型参考国服客户端、[国服版本公告](https://p5x.wanmei.com/m/news/gamenews/20261224/265813.html)和[路菲尔网](https://lufel.net/)。资料版本、已建模范围和未核实项见包内说明。Skill 可选设备控制仅做过离线模拟测试，实际兼容性待验证。
