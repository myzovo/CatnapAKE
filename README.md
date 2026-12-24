# CatnapAKE

通用键鼠宏工具（Windows）。支持按键触发宏、图形化步骤编辑、纯文本 TOML 配置、按前台程序生效。不依赖外设驱动，不读写其他进程内存，仅使用 Windows 标准用户态接口（低级全局钩子 + `SendInput`）。

![启动页](docs/preview.png)

> **本仓库说明**：CatnapAKE 为闭源软件，本公开仓库仅提供使用文档、界面预览以及 Releases 中编译好的安装包，**不提供源代码**。第 9 节的源码编译说明仅供项目作者本地参考。

---

## 1. 功能特性

- **按键触发与拦截**：支持鼠标中键 / 侧键（X1、X2）/ 左右键 / 滚轮、键盘单键或组合键触发；可选择是否拦截触发键本身。
- **按程序生效**：可限定宏只在指定程序（按 exe 名称或完整路径）处于前台时生效。
- **图形化编辑 + 文本配置双模式**：既可在界面里增删宏与步骤、捕获按键，也可直接用编辑器修改 TOML 文件，保存后自动热重载。
- **富步骤类型**：支持鼠标点击/按下/松开、滚轮、键盘组合键、按住与松开、输入 Unicode 文字（含中文）、等待、打开程序/文件/网址、后台执行命令。
- **安全与可控**：宏运行中可一键取消或停止；自动释放宏按住的所有键与鼠标键；配置解析错误时隔离故障文件，并拒绝在界面覆盖写有语法错误的文件；保存时采用三方合并，避免覆盖外部新改动。
- **快捷键冲突检查**：自动检查已启用宏之间的触发键重叠（含 `any` 与指定程序范围交叠）以及与紧急停止键的冲突。
- **四种外观主题**：支持深色、深色磨砂、浅色、浅色磨砂，自动记忆上次选择。
- **托盘常驻与提权**：关闭窗口最小化到系统托盘继续生效；可一键以管理员权限重启以拦截管理员窗口（如部分游戏）的按键。
- **双入口**：提供图形界面版与命令行版，共用同一套核心引擎和配置目录。

---

## 2. 运行环境与文件

- **系统要求**：Windows 10 / 11（x64）。
- **运行库要求**：框架依赖版需要安装 [.NET 9 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/9.0)；自包含版无需安装运行库。
- **程序文件**：

| 文件 | 用途 |
| --- | --- |
| `CatnapAKE.exe` | 图形界面主程序（日常使用） |
| `CatnapAKE.Cli.exe` | 命令行程序（校验配置、列出宏、前台监听或单次执行测试） |

### 配置目录

| 优先级 | 位置 | 生效条件 |
| --- | --- | --- |
| 1（自定义） | 指定目录 | 命令行参数 `--home <目录>`，或环境变量 `ANYMACRO_HOME=<目录>` |
| 2（便携） | exe 同目录下的 `profiles\` | exe 同级存在 `profiles` 文件夹，或存在空文件 `portable.flag` |
| 3（默认） | `%APPDATA%\AnyMacro\profiles\` | 以上条件均不满足时 |

> 说明：默认配置路径、`ANYMACRO_HOME` 环境变量以及主题记忆文件（`%LOCALAPPDATA%\AnyMacro\theme.txt`）沿用了内部早期标识 `AnyMacro`，以保证旧配置兼容，属于正常现象。

---

## 3. 快速上手

1. 运行 `CatnapAKE.exe`，首次启动会在配置目录生成注释模板 `profiles\default.toml`。
2. 点左侧 **新建宏**，右侧进入详细配置页。注意：**在界面中新建或复制的宏默认处于停用状态**，需手动开启。
3. 在「触发键」栏点 **捕获按键**，按下目标按键或组合键（如鼠标侧键、`Ctrl+Alt+M`）；按 `Esc` 取消捕获。
4. 设置「生效范围」：`any` 表示所有程序；或填写 `app:程序名.exe`（也可点 **取前台程序**，3 秒内切换到目标窗口自动填入）。
5. 建议保持 **拦截触发键** 开启，避免目标程序同时收到侧键的后退/前进动作。
6. 在「步骤」栏点 **添加步骤**，按顺序配置动作，可用右侧 `↑` `↓` 调整顺序。
7. 修改会自动保存并立即生效。在概览页或详细配置页右上角打开 **启用这个宏**，再到目标程序里按下触发键测试。

**日常管理**：

- **概览页**：单击左侧宏卡片查看基本信息和只读步骤流程图，右上角可直接开关「启用这个宏」或进入详细配置；双击卡片直接进入详细配置。
- **排序与置顶**：在左侧列表拖动卡片调整顺序；右键卡片可固定到顶部、复制或删除。固定的宏带 `pinned = true` 标签置顶显示；最近运行过的宏会自动移到未置顶区域首位（停止触发约 3 秒后合并写入文件）。
- **全局开关与停止**：左侧 **启动** 页管理全局开关（关闭后所有宏暂停，触发键正常传递给程序）；宏运行中再次按同一触发键或按停止键（默认 `F12`）即可停止。
- **收起到托盘**：点击右上角系统关闭按钮或标题栏的倒三角按钮会最小化到托盘；双击托盘图标恢复窗口，右键菜单可彻底退出。
- **收起侧栏**：点击侧栏底部右下角的三角箭头收起左侧导航；收起后点击窗口左上角的三角箭头展开。

---

## 4. 配置文件说明

### 4.1 多文件与加载规则

`profiles\` 下的所有 `*.toml` 文件都会被加载：

- `default.toml` 排最前，其次是其余按文件名排序的文件。只有排在第一个的文件（优先 `default.toml`）里的 `[settings]` 生效。
- **同触发键冲突**：不同 `scope` 的相同触发键可并存；当两个宏的触发键和 `scope` 同时相同时，只加载先读取到的那个，并给出警告提示（可在「设置 → 快捷键冲突检查」或 CLI 诊断中查看）。
- **故障隔离**：某个文件解析出错时，该文件整体跳过，其余文件的宏正常工作。主配置文件（第一个文件）出错时，全局自动进入暂停状态以保证安全。
- **覆盖保护**：存在 TOML 语法错误或结构不完整的文件，界面会拒绝整体重写，防止丢失未解析的内容，需先在文本编辑器中修正语法。正常保存时会将界面改动合并到磁盘最新内容之上，减少与外部编辑冲突。

> 界面保存后会重新格式化该 TOML 文件（原有注释和未使用的自定义字段会被清理），并为没有 `id` 的宏自动补充 `id`。

### 4.2 完整示例

```toml
[settings]
enabled = true          # 全局开关：false 时暂停全部宏
stop_key = "f12"        # 紧急停止键，支持单键或组合键，如 "ctrl+f12"

[[macro]]
name = "侧键打开记事本"
enabled = true          # 是否启用
trigger = "mouse.back"  # 触发键
scope = "any"           # 生效范围：any 或 app:程序名.exe
block = true            # 是否拦截触发键
pinned = false          # 是否固定到列表顶部
steps = [
  "open notepad.exe",
  "wait 300",
]

[[macro]]
name = "指定游戏连招"
trigger = "mouse.forward"
scope = "app:YuanShen.exe"
block = true
steps = [
  "mousedown left",
  "wait 200",
  "key e",
  "mouseup left",
]
```

### 4.3 字段说明

| 字段 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `id` | 否 | 保存时自动生成 | 宏的内部稳定标识，用于界面保存与外部修改合并，通常无需手填 |
| `name` | 否 | `未命名宏 N` | 显示名称 |
| `enabled` | 否 | `true` | 是否启用；为 `false` 时不执行，步骤也不做语法校验。界面新建/复制时会显式写入 `false` |
| `trigger` | 是 | — | 触发键，见 4.4 |
| `scope` | 否 | `any` | 生效范围，见 4.5 |
| `block` | 否 | `true` | 是否拦截触发键 |
| `pinned` | 否 | `false` | 是否固定在列表顶部 |
| `steps` | 是 | — | 步骤字符串数组，见第 5 节 |

### 4.4 触发键 `trigger`

**鼠标触发**（不区分大小写）：

| 写法 | 含义 | 别名 |
| --- | --- | --- |
| `mouse.back` | 鼠标后退键（X1 / 侧键 1） | `mouse.x1`、`mouse.side1` |
| `mouse.forward` | 鼠标前进键（X2 / 侧键 2） | `mouse.x2`、`mouse.side2`、`mouse.fwd` |
| `mouse.middle` | 鼠标中键 | `mouse.mid`、`mouse.m` |
| `mouse.left` / `mouse.right` | 鼠标左键 / 右键 | `mouse.l` / `mouse.r` |
| `mouse.wheelup` / `mouse.wheeldown` | 滚轮向上 / 向下滚动一格 | `mouse.scrollup` / `mouse.scrolldown` |

**键盘触发**：可加 `key:` 前缀，也可省略直接写组合键（如 `f9`、`ctrl+alt+m`）。

| 类型 | 示例 |
| --- | --- |
| 功能键 | `f1`–`f24`、`esc`、`enter`、`space`、`tab`、`backspace`、`delete`、`insert`、`home`、`end`、`pgup`、`pgdn`、`up`、`down`、`left`、`right`、`capslock`、`numlock`、`pause` |
| 小键盘 | `numpad0`（或 `num0`）、`numpad+`、`numpad-`、`numpad*`、`numpad/` |
| 媒体键 | `volumeup`、`volumedown`、`volumemute`、`playpause`、`nexttrack`、`prevtrack` |
| 符号键 | `key:-`、`key:=`、`key:/`、`key:;`、`key:'`、`key:[`、`key:]`、<code>key:\</code>、`key:,`、`key:.`、<code>key:&#96;</code>（也可用 `minus`、`equals`、`slash`、`semicolon`、`quote`、`bracketleft`、`bracketright`、`backslash`、`comma`、`period`、`backtick` 等名称） |
| 组合键 | `ctrl+alt+m`、`ctrl+shift+f10` |

规则：

- 修饰键为 `Ctrl`、`Alt`、`Shift`、`Win`（兼容 `Control`、`Windows`、`Super` 等写法），顺序任意。
- 触发键不能只有修饰键（如单独写 `ctrl` 无效），必须带主键。
- **修饰键精确匹配**：例如 `ctrl+alt+m` 要求按下 M 时恰好只按住 Ctrl 和 Alt（多按 Shift 或 Win 不会触发）；单键触发如 `f9` 则更宽松，按住其他修饰键时不触发单键宏。

### 4.5 生效范围 `scope`

| 写法 | 说明 |
| --- | --- |
| `any`（或 `*`） | 所有程序生效（默认） |
| `app:YuanShen.exe` | 仅当前台程序的 exe 文件名为 `YuanShen.exe` 时生效（不区分大小写，不限路径） |
| `app:D:\Games\demo.exe` | 仅当前台程序完整路径与该值一致时生效（不区分大小写，路径中的 `/` 会自动转为 `\`） |

- 省略 `app:` 直接写 `YuanShen.exe` 也可以。
- 触发瞬间若无法读取前台程序路径，非 `any` 范围的宏不会触发。

---

## 5. 步骤指令（DSL）

每个步骤是 `steps` 数组中的一个字符串，格式为 `动词 参数`，动词不区分大小写。

| 指令 | 参数与行为 | 示例 |
| --- | --- | --- |
| `wait` | 等待毫秒数（0–3,600,000），期间可被取消 | `wait 200` |
| `mousedown` / `mouseup` | 按下 / 抬起鼠标左、右或中键（`left`/`right`/`middle`） | `mousedown left` |
| `click` | 单击鼠标，可选次数 1–1000（默认 1） | `click left 2` |
| `wheel` | 滚轮 `up`/`down` 滚动指定格数，可选 1–100（默认 1） | `wheel down 3` |
| `key` | 按一下组合键（按下修饰键 → 按下主键约 15ms → 逆序松开） | `key ctrl+alt+m` |
| `keydown` / `keyup` | 按住 / 松开组合键，单独写 `ctrl`、`alt`、`shift`、`win` 代表对应物理左修饰键 | `keydown shift`、`keyup ctrl` |
| `text` | 逐字输入 Unicode 文本，支持中文和 `\n` 换行、`\t` 制表符 | `text "Hello 你好"` |
| `open` | 打开程序、文件、文件夹或网址（调用系统 Shell，不等待结束） | `open "https://example.com"` |
| `run` | 通过 `cmd.exe /d /c` 后台执行命令（无窗口，不等待结束） | `run "echo hi > a.txt"` |

**引号与转义规则**：

- `text`、`open`、`run` 的参数如果以 `"` 开头，必须用双引号完整包住，支持 `\"`（引号）、`\\`（反斜杠）、`\n`（换行）、`\r`、`\t`（制表符）及 `\uXXXX` 转义。
- 参数不以 `"` 开头时，该行剩余部分原样作为参数（首尾空白会被去除），例如 `run echo hello > a.txt`。

**按住与释放规则**：

- `keydown` / `mousedown` 若中途取消或宏结束，引擎会自动释放尚未松开的按键和鼠标键，避免卡键。
- 同一个键多次 `keydown` 需要对应次数的 `keyup` 才会真正松开。正常结束时仍未配对的 `keydown` 保持到宏结束才释放，请按需编写 `keyup` 配对。

---

## 6. 运行与安全机制

### 6.1 触发、拦截与取消

- **防回环**：钩子自动忽略所有带注入标志的合成事件，宏自身发出的键鼠动作不会再次触发其他宏。
- **串行执行**：同一时间只运行一个宏，新触发的其他宏不会排队打断当前宏。
- **拦截规则**：`block = true` 时，触发键按下及对应抬起都会被拦截，目标程序收不到这次触发键；滚轮触发则拦截该次滚动。
- **执行中按键行为**（仅在全局开关开启时生效）：
  - **停止键**（默认 `F12`）：立即取消当前宏并吞掉这次按键。停止键写单键时，即使同时按住 Ctrl/Alt 等修饰键也能触发停止。
  - **再次按当前宏触发键**：取消当前宏；当该宏 `block = true` 时同时吞掉这次按键及其抬起。
  - **其他宏的触发键**：不执行新宏；若该宏 `block = true` 且范围匹配，则吞掉这次按下与对应抬起。

### 6.2 管理员权限与 UIPI 限制

Windows 的 UIPI 机制限制普通权限程序拦截或发送输入到管理员权限窗口（如部分游戏）。当目标程序权限更高时，宏可能无响应且触发键直接漏给目标程序。

- 权限状态和 **以管理员身份重启** 按钮位于 **启动页 → 管理员权限** 卡片。
- 点击提权后弹出 UAC 确认框。原实例保持运行并继续占用单实例锁，提权后的新实例（带 `--elevated` 参数）等待旧实例退出后自动接管，避免双开；取消 UAC 则原实例继续正常运行。
- 提权后 `open` 或 `run` 启动的子进程同样继承管理员权限，请只执行可信命令。

### 6.3 使用边界

- **窗口切换**：宏执行过程中不校验前台窗口是否变化，若中途切换窗口，后续按键会发送给新窗口。
- **游戏兼容性**：键盘发送使用扫描码（`KEYEVENTF_SCANCODE`）并为扩展键附带 `EXTENDEDKEY` 标志，兼容多数 DirectInput 游戏；少数读取 Raw Input 或带反作弊拦截 `SendInput` 的游戏可能不响应。`Pause` 与 `PrintScreen` 自动回退为虚拟键方式发送。
- **文字输入**：`text` 通过 Unicode 注入输入中文等字符，适合普通文本框和聊天框；部分游戏内输入框不支持 Unicode 注入，需改用字母数字 `key` 步骤。
- **功能范围**：当前支持按键序列宏，不支持录制键鼠操作生成宏，也不支持鼠标相对/绝对坐标移动指令。
- **第三方依赖与封号风险**：软件本身只做标准键鼠模拟，但使用宏可能违反部分在线游戏的服务条款，请自行判断并承担风险。
- **杀毒误报**：未数字签名的可执行文件可能触发 SmartScreen 或杀软提示（因使用全局钩子、`SendInput` 和启动子进程接口）。可从源码自行编译或按需放行。

---

## 7. 界面与主题说明

主界面由「标题栏 + 左侧导航栏 + 右侧内容区 + 底部状态区」组成：

| 视图 / 区域 | 说明 |
| --- | --- |
| 启动页（默认首页） | 显示运行状态、全局「启用宏」开关、紧急停止键、管理员权限状态与提权入口、配置文件路径 |
| 概览页 | 单击左侧宏卡片进入。显示触发键、范围、步数、预计耗时、一句话说明及蛇形流程图（按窗口宽度自动排布步骤方块，只读预览） |
| 详细配置（二级视图） | 双击宏卡片或点概览页右上角按钮进入。可修改名称、捕获触发键、设置范围与拦截开关、增删改步骤；底部实时显示配置检查结果与行号 |
| 设置（二级视图） | 左侧「设置」进入。可修改紧急停止键、打开配置目录、编辑 TOML，以及执行「快捷键冲突检查」（检查结果弹窗汇总显示） |
| 快捷键状态指示 | 位于左侧底部状态区。实时显示「快捷键无冲突」或琥珀色「快捷键冲突 N 处」，随配置修改自动更新 |
| 标题栏右侧按钮 | 倒三角按钮：最小化到托盘；月亮/太阳图标按钮：切换主题外观 |

![宏概览页](docs/preview-overview.png)

![详细配置页](docs/preview-editor.png)

![设置页](docs/preview-settings.png)

**主题与外观**：

- 点击标题栏的月亮/太阳按钮，按顺序循环切换：**深色模式 → 深色磨砂（Acrylic 亚克力背景）→ 浅色模式 → 浅色磨砂 → 深色模式**。
- 磨砂模式下窗口空白处呈现毛玻璃半透明效果，实色模式下为不透明背景。
- 选择结果保存在 `%LOCALAPPDATA%\AnyMacro\theme.txt`，下次启动自动恢复；图标颜色、按钮填充和卡片边框会随主题同步切换。

**步骤编辑弹窗**：支持等待、鼠标按键、滚轮、键盘按键（支持录制组合键）、输入文字、打开目标、运行命令共 7 类动作。底部实时预览写入 TOML 的最终指令文本，参数有误时给出提示并禁止确定。

**捕获按键弹窗**：弹出后延迟 220ms 再启用临时钩子，避免把打开弹窗的那次点击录进去。录制期间吞掉外部键鼠操作；点击弹窗内部的按钮（如取消、关闭）正常生效，按 `Esc` 取消录制。

---

## 8. 命令行说明

```text
CatnapAKE.Cli.exe [--home <目录>] [--list]
CatnapAKE.Cli.exe [--home <目录>] --validate [文件] [--json]
CatnapAKE.Cli.exe [--home <目录>] --run
CatnapAKE.Cli.exe [--home <目录>] --run --once <宏名>
CatnapAKE.Cli.exe --version | --help
```

| 参数 | 说明 |
| --- | --- |
| `--list`（默认） | 打印配置路径、全局开关、停止键、所有宏及诊断信息（含跨文件冲突警告） |
| `--validate [文件]` | 检查指定文件，不指定时检查配置目录下全部 `.toml`；`--json` 输出结构化 JSON 数组（便于脚本调用） |
| `--run` | 前台常驻监听触发键，支持配置热重载，按 `Ctrl+C` 退出 |
| `--run --once <宏名>` | 立即执行一次名称匹配（优先精确、其次包含）的宏并退出；最多等待 2 分钟，超时也按失败退出（退出码 1） |
| `--home <目录>` | 临时指定配置主目录，优先级高于环境变量 `ANYMACRO_HOME` |

**退出码**：`0` = 正常完成（允许存在警告）；`1` = 存在配置错误、找不到目标宏、宏执行失败/被取消/超时；`2` = 命令行参数错误或指定文件不存在。

> 注意：`--run --once` 与真实触发一样会实际发送键鼠输入，测试前请先确保目标窗口处于前台。命令行常驻监听与图形界面不要同时运行在同一份配置上（两者会各自安装钩子并重复执行宏）。

---

## 9. 编译、测试与打包

> 本节源码构建命令仅供项目作者本地使用；公开仓库不提供源代码，普通使用者请直接使用 Releases 中的安装包。

### 9.1 构建环境

- Windows 10 / 11（x64）
- .NET 9 SDK（编译与打包源码用）

### 9.2 编译与测试

```powershell
# 编译解决方案
dotnet build AnyMacro.sln -c Release

# 运行主单元测试项目
dotnet test tests\AnyMacro.Tests\AnyMacro.Tests.csproj -c Release

# 可选：运行合并与引擎的独立回归测试项目（未加入 sln，单独运行）
dotnet test tests\AnyMacro.AuditTests\AnyMacro.AuditTests.csproj
```

### 9.3 发布产物

最终可执行文件名为 **`CatnapAKE.exe`**（界面版）和 **`CatnapAKE.Cli.exe`**（命令行版），不依赖项目目录结构，可单目录独立放置。

```powershell
# Debug 目录式发布（保留 DLL 与 PDB 调试符号，适合调试）
dotnet publish src\AnyMacro.App\AnyMacro.App.csproj -c Debug -r win-x64 --self-contained false -o publish\Debug
dotnet publish src\AnyMacro.Cli\AnyMacro.Cli.csproj -c Debug -r win-x64 --self-contained false -o publish\Debug

# Release 单文件发布（框架依赖，体积小，需要目标机器有 .NET 9 Desktop Runtime x64）
dotnet publish src\AnyMacro.App\AnyMacro.App.csproj -c Release -r win-x64 --self-contained false -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:DebugType=none -o publish\Release
dotnet publish src\AnyMacro.Cli\AnyMacro.Cli.csproj -c Release -r win-x64 --self-contained false -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:DebugType=none -o publish\Release

# 可选：Release 自包含单文件（无需目标机器安装 .NET 运行时，体积约 150MB）
dotnet publish src\AnyMacro.App\AnyMacro.App.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:DebugType=none -o publish\Release-selfcontained
dotnet publish src\AnyMacro.Cli\AnyMacro.Cli.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:DebugType=none -o publish\Release-selfcontained
```

### 9.4 代码结构

```text
├─ AnyMacro.sln
├─ README.md
├─ THIRD-PARTY-NOTICES.txt           # 随二进制一起分发的第三方许可声明
├─ docs/                            # README 引用的界面预览图
├─ src/
│  ├─ AnyMacro.Core/                # 核心库（模型、键位解析、步骤 DSL、TOML 读写与合并、热重载、冲突检测、钩子与引擎）
│  ├─ AnyMacro.Cli/                 # 命令行程序（程序集名 CatnapAKE.Cli）
│  └─ AnyMacro.App/                 # WPF 图形界面（程序集名 CatnapAKE；含 ThemeManager / DwmChrome 等）
└─ tests/
   ├─ AnyMacro.Tests/               # 主 xUnit 单元测试
   └─ AnyMacro.AuditTests/          # 独立回归测试（未加入 sln）
```

> 项目文件、解决方案和命名空间目前仍保留 `AnyMacro` 名称，发布后的 exe 与产品名使用 `CatnapAKE`。修改内部命名空间不影响外部运行行为。

---

## 10. 常见问题（FAQ）

**Q：新建或复制了宏，按触发键为什么没反应？**  
界面里新建或复制的宏默认是停用状态（TOML 中 `enabled = false`）。请打开该宏的概览页或详细配置页，在右上角把「启用这个宏」开关推开。同时确认左侧「启动」页的全局「启用宏」开关也是开启状态。

**Q：按下触发键宏没有执行，怎么排查？**  
1. 确认全局「启用宏」和单个宏的「启用这个宏」都已开启；  
2. 检查 `scope` 是否写对（比如只在 `app:xxx.exe` 生效，而当前前台程序不是它）；  
3. 如果目标软件（如游戏）是管理员权限运行，而 CatnapAKE 显示未提权，请到启动页点「以管理员身份重启」；  
4. 运行 `CatnapAKE.Cli.exe --validate` 检查配置文件是否有语法错误；  
5. 查看左侧底部状态栏是否提示「快捷键冲突」，或到「设置 → 快捷键冲突检查」查看详情。

**Q：宏执行到一半停了或没执行完？**  
- 手动按了停止键（默认 `F12`）或再次按了触发键（被取消）；  
- 某一步执行失败（例如 `open` 的路径不存在、或 `SendInput` 被 Windows 权限机制拒绝），引擎会中止后续步骤、自动释放所有按住的键并在状态栏显示错误原因；  
- 执行中切换了前台窗口，导致后续按键发到了别的程序里。

**Q：两个宏用了同一个触发键，为什么只有一个生效？**  
相同触发键在 `scope` 重叠时按加载顺序只生效先匹配到的那个。`any`（所有程序）与 `app:某程序.exe` 同时绑定同一个触发键也会发生重叠。可使用界面左下角的快捷键状态指示或「设置 → 快捷键冲突检查」查看，或者为不同软件设置不同范围/不同触发键。

**Q：改了 TOML 文件后界面没有立刻更新？**  
热重载有约 0.25 秒防抖延迟（合计约 0.3 秒）。若文件存在语法错误，该文件会被隔离并在「配置检查」中显示错误行号，修正保存后自动恢复。不要在界面和记事本里同时频繁写同一文件，以免最后一次写入互相覆盖。

**Q：想自己发给别人用，对方没装 .NET 怎么办？**  
用第 9.3 节的「自包含单文件」命令打包（`--self-contained true`），对方无需安装任何 .NET 运行库即可直接运行；或者让对方先安装 .NET 9 Desktop Runtime (x64)。

---

## 版权与许可证

**CatnapAKE 是非开源的闭源软件。**

Copyright © 2026 CatnapAKE. 保留所有权利（All Rights Reserved）。

除在 GitHub 公开发布的页面/文档与通过 Releases 明确分发的编译二进制外，本项目的源代码不对外授权。未经作者书面许可，任何人不得复制、修改、反向工程、再分发或以任何形式再许可本项目的源代码。

软件中包含的第三方开源组件遵循其各自许可证（本项目的闭源性质不影响这些第三方许可证在组件上的效力）：

| 组件 | 版本 | 许可证 | 说明 |
| --- | --- | --- | --- |
| WPF-UI | 4.3.0 | MIT | 提供 Fluent 风格控件与界面框架（内嵌图标/面板组件的许可声明见附带的声明文件） |
| Tomlyn | 2.11.6 | BSD-2-Clause | 用于读写 TOML 配置文件 |
| .NET Runtime | 9.0 | MIT | 运行时基础库（自包含发布时随程序分发） |

完整的第三方版权声明与许可证原文见项目根目录及各发布包中的 `THIRD-PARTY-NOTICES.txt`。
