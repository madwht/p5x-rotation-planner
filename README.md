# P5X 心之海排轴器

为《女神异闻录：夜幕魅影》心之海准备出手顺序。可分别排上半、下半，或让两队共用一个角色与装备池。两版使用同一套离线计算引擎和模型数据。

**公开测试版**　国服 5.6.1 数据快照。角色和装备仍有未核实的触发条件，适合比较同一配置下的方案。模拟值与游戏结算分开看。

## 选一个版本下载

| 版本 | 适合谁 | 打开方法 |
| --- | --- | --- |
| **[下载 Windows 离线版 · x64](https://github.com/madwht/p5x-rotation-planner/releases/latest/download/P5X-Windows-Offline-x64.zip)** | 想直接选队、填面板、看出手表 | 完整解压，双击 `P5X_V6.exe`，保留旁边的 `_internal`。无需 Python 或 Agent。[操作说明](offline/) |
| **[下载 Agent Skill 版](https://github.com/madwht/p5x-rotation-planner/releases/latest/download/P5X-Agent-Skill.zip)** | 有能运行本地程序的 Agent | 解压，将整个 `p5x-rotation-planner` 文件夹交给 Agent，从 `SKILL.md` 开始。需要 Python 3.10 以上。[接入说明](skill/) |

[版本记录与全部附件](https://github.com/madwht/p5x-rotation-planner/releases) · [最新包 SHA-256 校验值](https://github.com/madwht/p5x-rotation-planner/releases/latest/download/SHA256SUMS.txt)

请选上表中的玩家包。GitHub 自动生成的 Source code 压缩包只包含此仓库中的说明和反馈模板。

## 怎么排一条轴

1. 新手先用基础试排。个人排轴请核对角色面板、装备、手牌、关卡和目标。示例数值仅供演示。
2. 选择“双队”“仅上半”或“仅下半”。自由排轴可点“套用本期上半”或“套用本期下半”设置这期的轮数、敌人数、弱点和回能。
3. 用分层排轴挑候选。先比较阵容，再比较面具、武器和顺位，最后搜索动作。选中候选可转为固定配置精算。
4. 在第 4 页点选名次，按轮次查看动作。S01 模板的“高光与触发”列出插入时机、刀效和脆弱层数。导出 HTML 可离线逐动勾选。

**只有限定阵容与配置的动作轴可以标为已证明最优。** 角色、装备、面具及首发、顺位、关卡、面板和手牌条件确定后，还须穷尽当前模型的合法行动，或得到有效证明。分层搜索、快速试排和超时未完成的结果均为候选。未知牌序择优代表可达情景，实战发牌没有保证。

## 反馈问题

[Windows 离线版反馈](https://github.com/madwht/p5x-rotation-planner/issues/new?template=offline.yml)　·　[Agent Skill 版反馈](https://github.com/madwht/p5x-rotation-planner/issues/new?template=skill.yml)　·　[查看已有问题](https://github.com/madwht/p5x-rotation-planner/issues)

请写明版本、上半或下半、复现操作、实际与预期，尽量定位到第几轮和哪次行动。GitHub Issues 公开可见。请先移除 UID、账号、设备标识、私人路径和未遮挡的截图。完整个人档案请留在本机。程序与 Skill 均不会自动投递问题。

本项目由玩家制作，与游戏官方无隶属关系。模型参考国服客户端、[国服版本公告](https://p5x.wanmei.com/m/news/gamenews/20261224/265813.html)和[路菲尔网](https://lufel.net/)。资料版本、已建模范围和未核实项见包内说明。Skill 可选设备控制仅做过离线模拟测试，实际兼容性待验证。
