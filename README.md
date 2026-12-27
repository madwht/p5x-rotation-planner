# P5X 排轴器 · 心之海与公会战

同一个窗口切换心之海试炼与公会战，角色、武器、整套启示和面具共用。两个发行包使用同一套离线计算引擎和模型数据。

**公开测试版**　国服 5.6.1 数据快照。角色和装备仍有未核实的触发条件，适合比较同一配置下的方案。模拟值与游戏结算分开看。

## 下载最新稳定版

| 版本 | 适合谁 | 打开方法 |
| --- | --- | --- |
| **[下载 Windows 离线版 · x64](https://github.com/madwht/p5x-rotation-planner/releases/latest/download/P5X-Windows-Offline-x64.zip)** | 想直接选队、填面板、看出手表 | 完整解压，双击 `P5X_V6.exe`，保留旁边的 `_internal`。无需 Python 或 Agent。[操作说明](offline/) |
| **[下载 Agent Skill 版](https://github.com/madwht/p5x-rotation-planner/releases/latest/download/P5X-Agent-Skill.zip)** | 有能运行本地程序的 Agent | 解压，将整个 `p5x-rotation-planner` 文件夹交给 Agent，从 `SKILL.md` 开始。需要 Python 3.10 以上。[接入说明](skill/) |

[版本记录与全部附件](https://github.com/madwht/p5x-rotation-planner/releases) · [最新包 SHA-256 校验值](https://github.com/madwht/p5x-rotation-planner/releases/latest/download/SHA256SUMS.txt)

请选上表中的玩家包。GitHub 自动生成的 Source code 压缩包只包含此仓库中的说明和反馈模板。

上表使用固定的 Latest 下载地址，发布新版本后会自动指向新附件。Windows 右上角可点“检查更新”。Skill 首次使用时核对一次，也可运行 `python -B -X utf8 scripts/p5x.py check-update`。检查失败不影响本地排轴，程序不会自动覆盖安装。

## 公会战 · 阏凶梦之扉

2026 年 12 月 28 日关卡快照为噬魔梦境。巴力西卜、萨麦尔、斯尔特可选一至三场，支持独立协战输入、资源预留和跨场互斥。每个首领的设置页都会标出特殊机制、弱点与难度系数。

已知首领血量就填血量，只有实战观察时可以填“第几轮第几位前已剩 1 血”。锁血时保留 1 HP。关锁不扣血，打空血条后进入虚弱并跳过下一次首领行动，减益不掉层。虚弱默认持续 2 回合、3 倍计分，可调整。结果标出关锁、触发和跳过行动的时点。有可比方案时会列出同一组动作的关锁分差。未核实的阈值不能当成实测值。

## 心之海试炼 · 核心控制区

虹晶岩窟场地含稳定领域和虹辉交映。上半被操控的巴风特，下半被操控的主天使与四名随从。详情窗口会区分游戏计分系数与模拟条件。

1. 新手先用基础试排。个人排轴请核对角色面板、装备、手牌、关卡和目标。示例数值仅供演示。
2. 选择“双队”“仅上半”或“仅下半”。自由排轴可点“套用本期上半”或“套用本期下半”设置这期的轮数、敌人数、弱点和回能。
3. 用五层排轴挑候选。按完整轮次比较阵容、面具技能和装备顺位，重组后深搜行动并重新配对。各角色按统一规则比较，启示固定使用本人选择的整套。选中候选可转为固定配置精算。
4. 在第 4 页点选名次，按轮次查看动作。S01 模板的“高光与触发”列出插入时机、刀效和脆弱层数。导出 HTML 可离线逐动勾选。

**只有限定阵容与配置的动作轴可以标为已证明最优。** 角色、装备、面具及首发、顺位、关卡、面板和手牌条件确定后，还须穷尽当前模型的合法行动，或得到有效证明。分层搜索、快速试排和超时未完成的结果均为候选。未知牌序择优代表可达情景，实战发牌没有保证。

## 反馈问题

[Windows 离线版反馈](https://github.com/madwht/p5x-rotation-planner/issues/new?template=offline.yml)　·　[Agent Skill 版反馈](https://github.com/madwht/p5x-rotation-planner/issues/new?template=skill.yml)　·　[查看已有问题](https://github.com/madwht/p5x-rotation-planner/issues)

请写明版本、玩法、Boss 或半场、复现操作、实际与预期，尽量定位到第几轮和哪次行动。GitHub Issues 公开可见。请先移除 UID、账号、设备标识、私人路径和未遮挡的截图。完整个人档案请留在本机。程序与 Skill 均不会自动投递问题。

本项目由玩家制作，与游戏官方无隶属关系。模型参考国服客户端、[国服版本公告](https://p5x.wanmei.com/m/news/gamenews/20261224/265813.html)和[路菲尔网](https://lufel.net/)。资料版本、已建模范围和未核实项见包内说明。Skill 可选设备控制仅做过离线模拟测试，实际兼容性待验证。
