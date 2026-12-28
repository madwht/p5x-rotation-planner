# V7 · 重建后台操作

[下载最新 Agent Skill](https://github.com/madwht/p5x-rotation-planner/releases/latest/download/P5X-Agent-Skill.zip) · [回到使用说明](README.md)

下文路径均相对于解压后的 Skill 目录。完整命令、配置和模拟数据在下载包内。

如果只需要配队、算分或查看跟轴页，运行 `p5x.py` 即可，无需模拟器。以下内容供希望在本机重建界面识别与操作的玩家和 Agent 使用。

## 玩家只需发一句指令

> 重建后台操作

需要点名 Skill 时可说“用 $p5x-rotation-planner 重建后台操作”。也可以加“仅离线演练”或“继续上次校准”。这是自然语言指令，不在 PowerShell 里输入。Agent 应主动执行以下流程，玩家只需提供缺少的界面资料、选择实例并决定授权范围。

**Agent 收到指令后**，先找到本 Skill 的实际安装目录，在单独的本机工作目录完成合成演练和空白配置准备。已有配置时保留原件，先核实哪些资料可以继续使用。完成后报告产物路径、通过的步骤和还缺的资料。仅当接入真实实例需要确认时再询问玩家。不要把整篇教程作为任务结果交回。

## 先分清哪些部分可以直接复用

- `scripts/controls.py` 负责设备选择、校准、前台核验、截图、模板匹配、受限页面输入和紧急停止。`scripts/legacy_ui.py` 提供截图、裁剪、模板匹配和互斥工具。使用模拟器的普通 ADB 接口时无须占用电脑鼠标，游戏仍需处于安卓实例前台。
- **玩家需要自己提供**该实例的参考图、内容区、每个页面的识别区域和要跟的回放。不要套用其他机型的坐标、实例号、DPI、游戏包名或玩家数据。
- 当前控件能核实资料页、在允许的资料页面之间导航，或确认玩家已选定的战斗动作。它不会自动选技能、决定目标、处理弹窗、识别所有手牌、开始或重开战斗。只读控件不等于自动录入，图片中的数值要再识别并核对。公会战可离线排轴，当前 `step` 和 `follow` 只接收心之海自由排轴回放。
- 包内没有作者的私人实战脚本、账号档案、参考截图或设备配置。下文给出的操作顺序可以直接作为本机适配清单。

## 一次离线演练

以下供 Agent 在独立可写的 Skill 副本中执行，熟悉命令行的玩家也可在该目录打开 PowerShell。界面控件依赖 Python 3.10+、NumPy 和 OpenCV。先运行 `python -B -X utf8 -c "import cv2,numpy; print(cv2.__version__,numpy.__version__)"`。如模块缺失，可在自己的虚拟环境中安装 `numpy` 与 `opencv-python`。只做排轴无需安装它们。没有 ADB 也能演练。

整段复制运行。它在当前目录新建 `my-p5x-demo`，用四张随机纹理作占位画面，生成一条随包短局回放和对应校验值。不要在已有同名目录中重复运行。可以在干净的解压副本中重试。此处没有真实截图或游戏按钮。

```powershell
python -B -X utf8 -c "from pathlib import Path; import cv2, numpy as np, shutil; p=Path('my-p5x-demo'); p.mkdir(); shutil.copyfile('examples/controls/simulated.json',p/'mock.json'); rng=np.random.default_rng(561); [(p/(n+'.png')).write_bytes(cv2.imencode('.png',rng.integers(0,255,(360,640,3),dtype=np.uint8))[1].tobytes()) for n in ['role','panel','confirm','state']]"
if ($LASTEXITCODE -ne 0) { throw 'Check OpenCV, NumPy and output directory' }
$common = @('--dry-run','--serial','demo-C','--config','my-p5x-demo/mock.json','--dump','examples/controls/devices.txt','--stop','my-p5x-demo/STOP')
python -B -X utf8 scripts/controls.py devices --dry-run --dump examples/controls/devices.txt
python -B -X utf8 scripts/controls.py read @common --page panel --image my-p5x-demo/panel.png
python -B -X utf8 scripts/controls.py navigate @common --page role --image my-p5x-demo/role.png
python -B -X utf8 scripts/p5x.py adjust -i examples/demo.json --axis examples/adjust.json --replay-out my-p5x-demo/replay.json -o my-p5x-demo/rank.json
if ($LASTEXITCODE -ne 0) { throw 'Check the demo replay' }
python -B -X utf8 -c "from pathlib import Path; import hashlib; p=Path('my-p5x-demo'); (p/'plan.json').write_bytes(Path('examples/controls/plan.json').read_bytes().replace(b'__SHA256__',hashlib.sha256((p/'replay.json').read_bytes()).hexdigest().encode()))"
$turn = @('--image','my-p5x-demo/confirm.png','--replay','my-p5x-demo/replay.json','--rank','1','--side','下半','--step','1')
python -B -X utf8 scripts/controls.py step @common @turn --page confirm
python -B -X utf8 scripts/controls.py follow @common @turn --plan my-p5x-demo/plan.json --count 1 --goal '演示' --end '一步'
```

**看结果。** 设备列表会同时列出离线、未授权与可用模拟实例。读取面板应返回「页面匹配，字段仍需逐项核实」。模拟导航、单步和跟轴确认都应返回「模拟」为真、「真实操作」为 0。合成图只验证命令和配置能够对接，无法证明游戏识别正确。单个 `--dry-run` 也无法观察真实点击后的页面。

可在同一终端试下面两项拒绝检查。第一条故意把战况图当成确认页，第二组先创建停止标记再尝试确认。应全部拒绝输入，停止命令本身应返回成功。不要把演示停止文件用于实机。

```powershell
python -B -X utf8 scripts/controls.py read @common --page confirm --image my-p5x-demo/state.png
python -B -X utf8 scripts/controls.py stop --stop my-p5x-demo/STOP
python -B -X utf8 scripts/controls.py step @common @turn --page confirm
```

## 换成自己的设备

**另建本机工作目录**，把参考图、回放和临时输出留在该处。演练目录的 `examples/controls/simulated.json` 带“测试样本”标记，真实模式会拒绝。不要移除标记或复制示范矩形去操作游戏。使用 `examples/controls/device-draft.json` 作为新配置的字段示例。草稿的空值与未确认状态是有意保留的。

| 要做的事 | 玩家提供 | Agent 应交付 |
| --- | --- | --- |
| 选择实例 | 设备类型、模拟器与客户端版本、已启用的合法 ADB、手选实例和游戏包名 | 仅在允许检测后列出实例。多实例必须逐一核对，离线、重复或未授权时停下。不同实例独立建档。 |
| 测量画面 | 自己保存的无隐私完整截图及 DPI | 用 `calibrate` 生成尺寸、旋转与内容区草稿，合并空模板中的页面表。输出是终端 JSON，需另存 UTF-8。 |
| 先做只读面板 | 同一页两张不同时间的原图，另加一张相似错误页 | 标出稳定的页面和标题锚点、待识别数值区域。拿第二张图验证命中，错误页必须拒绝。数值变化不应导致整页误判。 |
| 再做资料导航 | 点击前清晰画面、预期后页和按钮范围 | 为一条路径配齐前后页，再增加下一条。先离线核验，玩家核对页面、按钮及用途后才启用相应标记。 |
| 单步战斗确认 | 已核对的本机回放、名次、半场、动作编号、确认前后画面 | 核对角色、技能、目标、资源、轮次、确认按钮及后页。玩家选招、选目标并另行确认操作范围。先单步，不能可靠判断的动作交回玩家。 |

**画面标注方法。** 原始截图中内容区为像素矩形 `[左,上,右,下]`，右下边界不包含在内。先去黑边，再按校准角度转正。正向内容区宽高为 W、H，参考区域为 `[x1/W, y1/H, x2/W, y2/H]`。每个锚点至少 8×8 像素且有清晰纹理。页面、标题、目标标记和按钮分别圈定，不用背景或一整块大图代替。字段区域只提示数值裁剪，不把变化的数值当作永久页面特征。截图与配置尺寸不同时为参考图单列“参考校准”。画面比例变化需要重新校准。

**确认链。** 每次只重建一个页面转换。先通过独立的页面、标题核对，再检查本动人物与目标提示，核实可用状态和剩余资源，最后授权单次确认，并用新截图验证后页。动作完成以后才推进回放编号。帧未稳定、自动追击、强制行动、弹窗、重连、资源不符或无法判断是否生效时，暂停并核对真实画面。不要用固定秒数推断动作已成功，禁止补点或自动重试。

## 回放如何对应到画面

1. 从引擎复算后的名次和半场读取记录。动作编号从 1 开始，取对应的角色名及原始“动作”字段，保留面具和目标后缀。没有箭头时，控件的目标字符串为“默认目标”，仍要核对游戏实际选中标记。带多个目标、终幕或复合箭头时，单纯分割文字不能证明选对了人，无法明确匹配就手动操作。
2. `examples/controls/plan.json` 用于填入回放文件的 SHA-256、名次、半场、连续步骤和确认页标签。文件哪怕只改过换行也要重算摘要。用 `Get-FileHash -Algorithm SHA256 -LiteralPath '回放.json'` 取得摘要，填入小写十六进制。不能用排名 JSON 或 HTML 代替回放。
3. 页面表中的“预期后页”必须是另一个已标注的页面标签。每一步都重新识别，不能沿用上一步的目标、面具或手牌。伊莉莎白两张连牌只占回放一行，游戏里仍可能有多次选择。药品、处方、自动动作和未建模页面由玩家处理。
4. `follow` 只确认逐项预先校准的连续确认页。离线一次只支持一个静态步骤，实际操作还需核实步数、目标和停止条件。中途需要手工换招或选人时拆回单步。用文字描述的停止条件需由玩家核对，脚本不会自动识别。

## 出错时保留什么

记录最后核实完成的动作、当前待动角色、槽值、SP、手牌、倒地值和当前界面。已执行动作与原回放一致时可用 `refit` 从该前缀重排。不一致时先按实际发生的动作修正记录，不能把计划写成实战。发现 `pending.json` 时停止操作，先由玩家核实最后一次点击的结果。

真实检测、截图、导航和战斗确认的具体命令与授权条件见`references/controls.md`。本地可随时按 Ctrl+C 或用另一终端执行 `python -B -X utf8 scripts/controls.py stop --stop "本次共用的停止文件绝对路径"`。同一会话所有命令使用同一个路径。停止不会撤销已经发出的输入。所有识别材料保留在本地，分享适配经验时只提供去标识的结构和失败现象。
