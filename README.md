<div align="center">

# 宏接控

**把重复的键鼠操作，写成一串步骤，用一个热键跑完。**

![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4)
![python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![license](https://img.shields.io/badge/license-MIT-green)
![single exe](https://img.shields.io/badge/安装-免安装%20单文件-success)

</div>

---

## 这是什么

**MacroPilot（宏接控）** 是一款 Windows 桌面键鼠宏工具。

它不是"自动录制"，而是让你在界面里把每一步操作——点击、移动、滚轮、按键、输入文字、等待——**一条一条加到列表里**，存成一个 `.he` 脚本。运行时按一下开始键，它就按顺序把这些动作原样重放到屏幕上。

适合这些场景：

- 软件里重复几十遍的固定点击流程；
- 需要精确定点、精确计时的操作演示；
- 把一套手工流程固化成可复用、可分享、可版本管理的脚本；
- 给不熟悉电脑的同事/家人做"一键完成"的按钮。

## 特性

- **16 种步骤**：左/右键单击、双击、连击、移动、按住拖动、滚轮、单键/连击/长按、输入内容、快捷键、等待。
- **屏幕取点**：点【读取】之后在屏幕上任意位置点一下就能捕获坐标，按 `Esc` 取消；编辑条目时还会用彩色圆圈把坐标标在屏幕上。
- **全局热键**：自定义【开始键】和【结束键】，进入待命后切到任何窗口都能一键开始 / 一键停止。
- **运行反馈**：开始前 3-2-1 倒数（可关）、结束时"结束"提示（可关）、等待步骤在右上角显示倒计时（可关）、当前执行行高亮、日志框实时进度。
- **不挡自己的操作**：点【运行】后主窗口自动沉到所有窗口的最下层，宏要点的坐标不会被自己的窗口挡住；停止或跑完后自动回到前台。
- **高 DPI 友好**：声明 DPI 感知，并通过显示模式读取**真实物理分辨率**，避免 1920×1080 被系统缩放成 1536×864 导致自动配置不准。
- **多显示器**：坐标允许负值，覆盖层（坐标圈、倒数、结束提示、倒计时）按整个虚拟桌面定位。
- **文件即脚本**：`.he` 是 UTF-8 JSON，可读、可 diff、可放进 Git；改完自动保存，支持拖拽打开、把文件拖到程序图标上启动。
- **中文输入**：通过剪贴板粘贴输入，中文、emoji 都能打（运行期间会临时占用剪贴板）。

## 界面

> 截图占位：把主界面 / 添加界面的截图放到 `docs/images/` 后，取消下面两行注释即可显示。

<!--
![主界面](docs/images/main.png)
![添加步骤](docs/images/add.png)
-->

主界面只有三块：**步骤列表**（左侧）、**操作按钮**（添加 / 编辑 / 删除 / 运行）、**日志框**（右下，平时显示选中步骤的参数，运行时显示进度）。菜单栏里是【文件】【分辨率】【配置】。

## 快速开始

1. 到 [Releases](https://github.com/EUWHK/MacroPilot/releases) 下载 `MacroPilot.exe`（免安装，不需要 Python）。
2. 双击运行。点【＋ 添加】选一种步骤，填参数或点【读取】在屏幕上取点，【确认】。
3. 菜单【配置 → 开始键 / 结束键】设置热键，例如 `F9` / `F10`（设置时按 `Esc` 可清除）。
4. 点【▶ 运行】进入待命，窗口自动沉到最下层。
5. 切到目标窗口，按【开始键】开始执行；按【结束键】或点【■ 停止】随时停止。
6. 【文件 → 保存】存成 `.he`，下次双击文件、拖进窗口、或把文件拖到 exe 图标上都能直接打开。

> 第一次启动会慢一两秒：单文件版需要先把运行库解压到临时目录。

## 步骤类型

| 步骤 | 参数 | 说明 |
| --- | --- | --- |
| 左键单击 | 坐标 | 在 (x, y) 按一下左键 |
| 右键单击 | 坐标 | 在 (x, y) 按一下右键 |
| 左键双击 | 坐标 | 快速点两下左键 |
| 右键双击 | 坐标 | 同上，右键 |
| 左键连击 | 坐标、次数、间隔（毫秒） | 自定义点几下、每下隔多久 |
| 右键连击 | 坐标、次数、间隔（毫秒） | 同上，右键 |
| 移动 | 起点、终点、时长（毫秒） | 从起点平滑移动到终点，按距离插值，不是瞬移 |
| 按住移动 | 起点、终点、时长（毫秒） | 按住左键拖动，用来拖选、拖文件 |
| 滚轮往上 | 坐标、次数 | 1 = 滚一格 |
| 滚轮往下 | 坐标、次数 | 1 = 滚一格 |
| 单击按键 | 按键 | 按下并松开一个键 |
| 连击按键 | 按键、次数、间隔（毫秒） | 按 N 次同一个键 |
| 长按按键 | 按键、时长（毫秒） | 按住指定时长再松开 |
| 输入内容 | 内容 | 走剪贴板 + `Ctrl+V`，支持中文；内容为空时不会输入 |
| 等待 | 时长 | 支持毫秒 / 秒 / 分写法，可被结束键随时打断 |
| 快捷键 | 组合 | 如 `Ctrl+Shift+Esc`、`Win+r`、`Alt+Tab` |

按键名支持 `Ctrl`、`Alt`、`Shift`、`Win`、`Enter`、`Esc`、`Space`、`Tab`、`BkSp`、`Del`、`Ins`、`Home`、`End`、`PgUp`、`PgDn`、`Caps`、`Num`、`ScrLk`、`PrtSc`、`↑ ↓ ← →`、字母、数字、`F1`–`F12`。

时长写法：

- `500 毫秒`、`0.5 秒`、`1 分` 都认；
- 只写数字时按**毫秒**处理；
- 中文/英文单位、大小写都能识别。

## 运行时的几个细节

- **待命**：点【运行】后不是立刻执行，而是进入待命——这样你有时间切到目标窗口。待命时按【开始键】才真正开始，按【结束键】或【停止】退出待命。
- **窗口沉底**：待命和运行期间主窗口沉到最下层，避免"宏点到工具自己"。
- **停止是即时的**：停止会打断正在进行的"等待"，正在移动的鼠标也会停下；不会等当前步骤跑完。
- **热键唯一**：开始键和结束键不能重复，设置时会直接拒绝并提示冲突。
- **坐标是屏幕绝对像素**：换分辨率、换缩放、换显示器后，旧脚本的坐标会偏移，需要重新取点。`.he` 里记录的【分辨率】就是给你核对用的，可以在【分辨率】菜单里一键填入当前真实分辨率。
- **自动保存**：已经保存过的文件，编辑后会自动写回；没保存过的新文件不会偷偷创建，关窗前会问你要不要保存。

## `.he` 脚本格式

一个脚本就是三段：分辨率、设置、步骤。

```json
{
  "分辨率": "1920x1080",
  "设置": {
    "开始键": "F9",
    "结束键": "F10",
    "倒数": true,
    "结束提示": true,
    "显示等待时间": true
  },
  "步骤": [
    { "名字": "快捷键", "参数": { "组合": "Win+r" } },
    { "名字": "等待", "参数": { "时长": "0.5 秒" } },
    { "名字": "输入内容", "参数": { "内容": "notepad" } },
    { "名字": "单击按键", "参数": { "按键": "Enter" } }
  ]
}
```

完整字段说明、兼容写法和示例见 **[docs/脚本格式.md](docs/脚本格式.md)**，可以直接打开的示例见 **[examples/hello-notepad.he](examples/hello-notepad.he)**。

> ⚠️ 脚本里可能包含账号、密码、聊天内容等隐私（尤其是"输入内容"步骤），**分享前请先删掉**。

## 常见问题

<details>
<summary><b>杀毒软件报毒 / 打不开</b></summary>

单文件版是用 PyInstaller 打包的自解压程序，这类"运行时解压 exe"的行为常被误判。Release 里提供了文件校验值，确认来源可信后加入白名单即可。
</details>

<details>
<summary><b>点击 / 按键在目标程序里没反应</b></summary>

如果目标程序是**以管理员权限**运行的，Windows 会阻止普通权限程序向它发送输入。请右键本程序 → **以管理员身份运行**。UAC 的安全桌面（弹窗那一刻）本身也无法模拟。
</details>

<details>
<summary><b>输入中文变成乱码或没输入</b></summary>

"输入内容"是通过剪贴板 `Ctrl+V` 实现的。少数程序禁用了 `Ctrl+V`，或使用了自己绘制的输入框，就会出现粘贴无效。可以改用"单击按键"逐字输入（只适合英文/数字）。
</details>

<details>
<summary><b>热键没生效</b></summary>

- 确认已经点了【运行】进入待命——热键只在待命/运行期间注册；
- 热键可能被其他软件占用，换一个组合试试；
- 少数全屏独占游戏会屏蔽全局热键，这种情况只能窗口化运行。
</details>

<details>
<summary><b>坐标对不上 / 点偏了</b></summary>

坐标记录的是**屏幕绝对像素**。系统缩放、分辨率、显示器排列任何一项变了，坐标都会偏。改了设置后请在【分辨率】里点【自动配置】核对，并重新取点。
</details>

<details>
<summary><b>为什么不能自动录制？</b></summary>

目前是手动编排 + 屏幕取点的模式：每一步都明确写出来，好处是可控、可读、可改。自动录制在计划中。
</details>

<details>
<summary><b>支持 macOS / Linux 吗？</b></summary>

不支持。程序大量使用 Windows API（DPI 感知、DEVMODE、窗口置底、`WS_EX_NOACTIVATE` 穿透窗口），目前只面向 Windows 10/11 x64。
</details>

## 从源码运行 / 打包

发布版是单文件 exe，仓库本身以文档、示例脚本和 Issue 模板为主。如果你想自己维护源码并打包，程序是单文件 `main.py`，依赖如下（Python 3.13）：

```bash
pip install customtkinter tkinterdnd2 keyboard pynput pyperclip pillow numpy
python main.py
```

打包成单文件 exe：

```bash
pyinstaller -F -w -n MacroPilot --icon 宏接控.ico main.py
```

- `-F` 单文件、`-w` 不带控制台窗口；
- `customtkinter` 的 `assets` 和 `tkinterdnd2` 的 `tkdnd` 需要一起打进去（PyInstaller 的 hook 会自动处理，若提示缺文件，用 `--collect-all customtkinter --collect-all tkinterdnd2`）。

## 项目结构

```
.
├─ README.md
├─ LICENSE
├─ CHANGELOG.md
├─ CONTRIBUTING.md
├─ docs/
│  ├─ 脚本格式.md          # .he 字段说明
│  ├─ GitHub仓库设置.md     # 仓库简介 / topics / Release 文案
│  └─ images/              # 截图放这里
├─ examples/
│  └─ hello-notepad.he     # 一个能直接打开的示例脚本
└─ .github/ISSUE_TEMPLATE/ # Issue 模板
```

## 贡献

欢迎提 Issue 和 PR。提交前请先看 [CONTRIBUTING.md](CONTRIBUTING.md)，尤其是**不要在 Issue 里贴真实账号密码或含隐私的脚本**。

## 免责声明

本工具仅用于自动化**你自己有权操作**的软件与流程。请遵守目标软件的服务条款和所在地法律法规；因使用本工具造成的账号风险、数据丢失或其它后果，由使用者自行承担。**不要**用它绕过验证码、刷课、刷量或进行其它违规操作。

## License

[MIT](LICENSE)

---

<details>
<summary>English</summary>

**HongJieKong** is a Windows macro tool: compose mouse/keyboard actions as a list of steps, save them as a `.he` (JSON) script, then replay them with a global hotkey. It supports 16 step types, on-screen coordinate picking, multi-monitor setups, high-DPI displays, countdown / progress overlays, and drag-and-drop script loading. Single-file, no installation, Windows 10/11 x64 only.

</details>
