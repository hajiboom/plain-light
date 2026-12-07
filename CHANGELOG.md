# Change Log

All notable changes to the "julia" extension will be documented in this file.

Check [Keep a Changelog](http://keepachangelog.com/) for recommendations on how to structure this file.

## [1.2.17] - 2026-11-16
### 修复 VS Code Explorer 的 git 状态配色
- 问题：资源管理器里"新文件（untracked）"和"被 .gitignore 忽略"的文件一样是灰色。根因是 1.2.14 换配色时把 `gitDecoration.untrackedResourceForeground` 一并替换成了注释绿 `#5C8A70`，之后注释两次降档（→`#8792A2`→`#9F9F99`）把它带到了灰色，与 `ignoredResourceForeground` 的 `#9e9e9e` 只差 ΔE 3.3，肉眼不可分
- 浅色修复：新文件恢复绿色，并与"已暂存新增"拉开层次
  - 新文件（未暂存）`#2E7D4A`（4.76:1）
  - 已暂存新增 `#1F6B3E`（6.11:1，与未暂存 ΔE 7.4）
  - 已修改 `#22599D`、已删除 / 冲突 `#B3261E`、被忽略 `#9e9e9e`（2.52:1，刻意最暗）
- 补齐缺失的键：`renamedResourceForeground`(蓝)、`conflictingResourceForeground`(红)、`submoduleResourceForeground`(蓝)、`stageModified`/`stageDeleted`
- Zed 同步：`modified` / `modified.background` / `modified.border` 早前被替换误伤成绛红，改回蓝 `#22599D`；`ignored` / `version_control.ignored` 对齐到 `#9e9e9e`
- 暗色：补上缺失的 `renamed`/`conflicting`/`submodule`/`stage*` 键，并把 `conflicting` 的 VS Code 默认紫 `#6c6cc4`、`submodule` 的默认蓝 `#8db9e2` 换成本主题的 `#e35d64` / `#95a2c9`
- bump: package.json 1.2.17、zed-extension 0.2.17

## [1.2.16] - 2026-11-16
### 注释降到 2.50:1，底色微暖一档
- 注释：`#8792A2`（3.04:1，灰蓝）→ `#9F9F99`（**2.50:1**，暖灰）。与代码（关键字 6.61 / 类型 6.74 / 字符串 5.72）差 2.3–2.7 倍，扫读时注释退成纸纹，只有主动看时才浮现；斜体保留作为"这是注释"的结构信号
- 底色微暖：`#F9FBFC`（R-B −3，偏冷）→ `#F8F8F5`（R-B +3）。介于 LeanUI 实测冷白与 1.2.14 暖米白之间，去掉纯冷感但不过暖
- 整条中性阶随之暖化：侧栏 `#EEEEE9`、标签栏 `#EAEAE4`、活动栏 `#E8E8E2`、浮层 `#FDFDFB`、柔和分隔 `#E3E3DD`、边框 `#D4D4CE` / 强边框 `#C7C7C0`、行号 `#B5B5AF`、当前行 `#F1F1EB`、标尺 `#E5E5DF`
- 选区保留冷蓝 `#DEE8F2`：暖底上冷色选区更醒目，不与行高亮混淆
- 正文 `#1D1E1B`（15.74:1）、操作符 `#2F302C`（12.49:1）；关键字/字符串/类型三色不动
- 同步重新生成 Zed（Simple Light / Hazy）、OpenCode、Codex CLI、Claude Code 与 Pi；**暗色主题未改动**
- bump: package.json 1.2.16、zed-extension 0.2.16

## [1.2.15] - 2026-11-16
### 浅色改用 LeanUI 截图实测值（冷白 + 更淡的注释）
- 上一版 1.2.14 按 AI 提取稿做成暖米白 `#F7F6F2`，但截图像素实测底色是 `#F9FBFC`（偏蓝的近白，占 60%）、侧栏 `#EDEFF3`、浮层纯白 `#FFFFFF`。本版回到实测值，把整条中性阶从暖调换成冷调
- 界面层：背景 `#F9FBFC`、侧栏/标签栏/面板 `#EDEFF3`、浮层 `#FFFFFF`、活动栏 `#E7EAEF`、行号 `#B3B5BA`（1.98:1）、当前行 `#F1F4F9`、选区 `#E0EAF8`（截图里的浅蓝）、边框 `#D3D5DA` / 强边框 `#C9CCD2`
- 语法：关键字/函数/标签/标题 `#1A4E8A` → `#22599D`（截图里实际出现的蓝，6.78:1）；字符串 `#246B78`（5.87:1）、类型常量 `#99334A`（6.91:1）不变；正文 `#2C2C2C` → `#1A1E23`（截图取样，16.14:1）；操作符 `#333333` → `#2E343B`
- 注释进一步降档：抹茶绿 `#5C8A70`（3.65:1）→ 灰蓝 `#8792A2`（**3.04:1**）。冷白底上灰蓝与背景同族、比代码低两档，扫读代码时几乎不构成干扰；与代码最近 ΔE 25.3
- 同步重新生成 Zed（Simple Light / Hazy）、OpenCode、Codex CLI、Claude Code 与 Pi；**暗色主题未改动**
- bump: package.json 1.2.15、zed-extension 0.2.15

## [1.2.14] - 2026-11-16
### 浅色换成 "Matcha Ivory"（抹茶象牙）配色
- 来源：LeanUI 截图 + AI 提取的配色方案。**附带一个核对结论**：我把截图 PNG 解出来做了像素统计，实际底色是 `#F9FBFC`（偏蓝的近白）而不是提取稿里的 `#F7F6F2`（偏暖的米白），且提取稿里的常量红 `#99334A` 在截图中**一个像素都没有**、字符串青 `#246B78` 只有 0.02%。也就是说"Matcha Ivory"是 AI 生成的暖色版，不是截图原色。这里按你给的暖色版实现——它与本主题的暖纸方向一致
- 界面层：编辑区 `#F7F6F2`、侧栏/标签栏/面板 `#EEECE6`、浮层 `#FBFAF7`、行号 `#B4B0A5`（2.00:1，刻意极淡）、当前行 `#E8E6E1`、选区/内联高亮 `#DFDDD6`、边框 `#D5D2CA`
- 语法层收敛到**四个彩色角色**（参考配色把 function 归入关键字、type 与 constant 同族）：
  - 关键字 / 函数 / 标签 / 标题 / 预处理 深蓝 `#1A4E8A`（7.77:1）
  - 字符串 / 字符 / 属性 / 键名 / 链接 深青 `#246B78`（5.63:1）
  - 类型 / 常量 / 数字 / 布尔 绛红 `#99334A`（6.63:1）
  - 注释 抹茶绿 `#5C8A70`（3.65:1，斜体）——代码区唯一的低浓度色
  - 正文 / 变量 `#2C2C2C`（12.91:1）；操作符与标点 `#333333`（11.68:1）
- 校验：四色最小 ΔE 26（注释↔字符串），其余 ≥34.8；错误色改 `#B3261E`（与常量红 ΔE 32.7）；git 新增/删除随之为 `#2F7D4F` / `#B3261E`
- 同步重新生成 Zed（Simple Light / Hazy）、OpenCode、Codex CLI、Claude Code 与 Pi；**暗色主题未改动**
- bump: package.json 1.2.14、zed-extension 0.2.14

## [1.2.13] - 2026-11-16
### 注释再压一档：从"能读"改为"不打断"
- 反馈：在 Iosevka 这类细体下，注释即使已是中性灰（4.80:1）依旧抢注意力；去掉注释干扰时代码本身观感很好
- 浅色注释 `#6b6b6b`（4.80:1）→ `#888888`（3.19:1），暗色注释 `#9b9078`（5.15:1）→ `#7d7568`（3.57:1）
- 这是**刻意低于 WCAG AA** 的取舍：注释角色从"可与代码同等阅读"改为"纸面上的淡痕"。真需要读注释时仍可读，但扫读代码时不会再被拉走
- 同步好处：注释与代码的 ΔE 从 29.8 → 35.9（浅）/ 25.9 → 31.4（暗），层级更开
- 斜体保留（低对比下它仍是"这是注释"的唯一结构信号）；文档注释、Markdown 引用与强调跟随
- 同步重新生成 Zed（4 套）、OpenCode、Codex CLI、Claude Code 与 Pi 主题
- bump: package.json 1.2.13、zed-extension 0.2.13

## [1.2.12] - 2026-11-16
### 浅色代码配色推倒重来：改用现代开源主题的语义映射
- 先回答"是不是暖纸底偏黄"：`#f5f3ed` 的 RGB 极差只有 8/255（3% 着色），Solarized 是 26、Gruvbox 是 52，所以底色本身并不黄。看着发旧的真正原因是旧配色**色相分布偏暖**——五个代码色里关键字 H45（与纸底同色相）、预处理 H20、字符串 H355 三个都挤在暖区，等于在暖纸上再铺暖墨
- 因此不再在 vim 的色相上微调，改用现代开源主题（GitHub Light / One Light / Latte 一类）的映射，色相全部重新分配：
  - 关键字 靛蓝 `#50501d` H60 → `#444498` H240（7.49:1）
  - 字符串 绯红 `#8e2636` H351 → `#8b2e35` H356（7.45:1）
  - 函数/属性/键名/链接 钢蓝 `#0d584e` H172 → `#23527a` H208（7.39:1）
  - 类型/类名 叶绿 `#1a5a1c` H122 → `#25592c` H128（7.44:1）
  - 数字/常量/布尔 从正文色改为赭石 `#66491b` H37（7.47:1）；预处理与转义同族
  - 注释 冷板岩灰 `#586978` → 中性灰 `#6b6b6b`（4.80:1，无彩）
- 求解方法：纸底与"注释最浅且无彩"作为硬约束，五个代码色对比度等重到 7.4±0.1（视觉重量一致，只靠色相区分），再在语义窗口内最大化两两 ΔE
- 效果：任意两色 ΔE 25.9 → **29.8**，对比度区间 7.26–7.63 → **7.39–7.49**；冷色系承担高频 token，暖色只留给字符串与数字，暖纸底不再"发旧"
- success / git added / diff.plus 跟随类型绿 `#25592c`；终端 ANSI 与 Windows Terminal 方案不受影响
- 同步重新生成 Zed（Simple Light / Hazy）、OpenCode、Codex CLI、Claude Code 与 Pi 的浅色主题；暗色主题未改动
- bump: package.json 1.2.12、zed-extension 0.2.12

## [1.2.11] - 2026-11-16
### 浅色代码带按新底色/注释反解（不再沿用 vim 微调值）
- 前情：代码色是从 vim 浅色映射一路微调过来的，但底色换过三次（纯白 → 暖白 → 暖纸）、注释换过两次，原来的色相分配已经不匹配当前约束。这一版把底色 `#f5f3ed` 和注释 `#586978` 当固定锚点，重新解代码带
- 诊断（色相拥挤）：关键字 H45 与纸底色相 H45 重合（等于"同色系深色"），预处理 H20↔关键字 H45 只差 25°、字符串 H355↔预处理 H20 差 25°、函数 H188↔注释 H211 差 23°；关键字还是唯一 100% 饱和度的颜色
- 解法：五个代码色的对比度统一锁在 7.2–7.7:1（保持"第二层墨"），色相在避开紫色（H270–330）的可用弧段里均分
  - 关键字 `#694e00` H45 → `#50501d` H60（离开纸底色相，饱和度 100% → 47%）
  - 字符串 `#8f1d26` H355 → `#8e2636` H351
  - 类型 `#12622a` H138 → `#1a5a1c` H122
  - 函数 `#07545f` H188 → `#0d584e` H172
  - 预处理 `#75391a` H20 → `#7a4121` H22
  - 注释 `#5f6b78` → `#586978`（5.11:1，与代码最近 ΔE 26）
- 效果：最小两两 ΔE 20.1 → **25.9**，色相最小间隔 23° → **31°**，五个色对比度从 6.74–8.03 收拢到 7.26–7.63（视觉重量一致，靠色相区分而非明度）
- success / git added / diff.plus 跟随类型绿 `#1a5a1c`；终端 ANSI 与 Windows Terminal 方案不受影响
- 同步重新生成 Zed（Simple Light / Hazy）、OpenCode、Codex CLI、Claude Code 与 Pi 的浅色主题；暗色主题未改动
- bump: package.json 1.2.11、zed-extension 0.2.11

## [1.2.10] - 2026-11-16
### 浅色改三层墨色：代码加重、注释下沉并转冷
- 问题：注释 `#6b655a` 的对比度 5.21 正好落在代码带 4.58–6.91 的正中间，加上它是暖灰、底色是暖纸，色温相同，所以视觉上和代码属于同一图层，代码量一大就分不清区域
- 代码带整体加重，从 4.6–6.9:1 提到 6.7–8.0:1：关键字 `#694e00`（7.03）、字符串 `#8f1d26`（7.98）、类型 `#12622a`（6.74）、函数/属性/键名 `#07545f`（7.75）、预处理/转义 `#75391a`（8.03）
- 注释下沉并转冷：`#6b655a`（暖灰，5.21）→ `#5f6b78`（冷板岩灰，4.90），成为全主题唯一比代码更浅的墨色，也是唯一的冷色中性色
  - 与代码最近 ΔE 20.1（函数青）、与正文 ΔE 36.5；文档注释、Markdown 引用/强调跟随
- 分层的物理依据：暖纸底上暖灰会同时与纸面（同色温）和代码（同明度）相撞，必须"更浅 + 更冷"两重同时拉开；只调明度或只调色相都还不够
- 状态色随之加深（success / git added / diff.plus `#1a7f37` → `#12622a`），终端 ANSI 绿保持 `#1A7F37` 与 Windows Terminal 方案一致
- 同步重新生成 Zed（Simple Light / Hazy）、OpenCode、Codex CLI、Claude Code 与 Pi 的浅色主题；暗色主题本轮未改动
- bump: package.json 1.2.10、zed-extension 0.2.10

## [1.2.9] - 2026-11-16
### 终端 ANSI 微调（配合 1.2.8 的暖纸/苔绿底色）
- 换底后三处终端色跌破 AA，同步修正 Zed / VS Code 的终端调色板：
  浅色 brightGreen `#22863a` → `#1f7d35`（4.17 → 4.68:1）、brightCyan `#1a8a99` → `#15707d`（3.68 → 5.19:1），暗色 red `#d05f61` → `#d76a6c`（4.25 → 4.78:1）
- 同步给出 Windows Terminal 的 Warm Light / Warm Dark 方案（背景、前景、16 色 ANSI、选区、光标全部对齐主题）
- bump: package.json 1.2.9、zed-extension 0.2.9

## [1.2.8] - 2026-11-16
### 背景族换成 Proof Theme 的暖纸 / 苔绿
- 反编译 `proof-theme-0.1.0.vsix`（`ports/vscode/proof-light|dark-color-theme.json`）后取它的中性底色族，替换掉原来的纯灰阶
- 浅色：编辑区 `#f5f5f5` → `#f5f3ed`（暖纸），界面 `#ededed` → `#efede6`，浮层 `#fafafa` → `#faf9f5`，标签栏 `#ebebeb` → `#eae8e0`，活动栏 `#e7e7e7` → `#e8e6de`，行高亮 `#ededed` → `#efede6`，边框 `#dcdcdc` → `#e0ddd4` / `#d4d4d4` → `#d8d5ca`，缩进参考线 `#e6e6e6` → `#e6e3da`
- 暗色：编辑区 `#181818` → `#1e211e`（苔绿炭黑），状态栏 `#141414` → `#171a17`，面板 `#151515` → `#191c19`，浮层 `#282828` → `#282c27`，非激活标签 `#1c1c1c` → `#232620`，边框 `#444444` → `#3f473f`
- 选区换成苔绿：浅色 `#cce4ff`（浅蓝）→ `#dce5da`，暗色 `#504945`（暖褐）→ `#3e4f3b`；暗色选区对比从 2.0 收到 1.9，仍清晰可辨
- 藏蓝标题栏、终端底色（跟随编辑区）、语法配色不变，只重算受影响的部分：暗色注释随新底 `#8d8266` → `#9b9078`（4.27 → 5.15:1，新底色下原值跌破 AA），暗色非激活标签前景透明度 50% → 85%（4.24 → 6.0:1）
- 重新生成 Zed（4 套）、OpenCode、Codex CLI、Claude Code、Pi；diff 底色同步改为暖色/苔绿系
- 校验：两套主题所有语法色在新底色上仍 ≥4.5:1（浅 4.57–15.7、暗 4.66–9.5），ΔE 分布不变
- bump: package.json 1.2.8、zed-extension 0.2.8

## [1.2.7] - 2026-11-16
### 注释改用无彩色暖灰，与代码彻底分开
- 问题：注释原本是 vim 蓝的降饱和版（浅 `#4b6577` / 暗 `#7893a5`），而函数/属性/键名占着青蓝族（`#0b6a78` / `#5cb0bc`），两者色相只差十几度、亮度几乎相同——按 CIE76 计算 ΔE 仅 15.0（浅）/ 18.7（暗），代码量大且注释混排时确实难分辨
- 方案：注释改为无彩色暖灰，浅色 `#6b655a`（5.30:1，与最接近的语法色 ΔE 23）、暗色 `#8d8266`（4.67:1，ΔE 17）。语法色全部有彩度，唯二的无彩色是正文与注释，靠明度阶梯区分；斜体保留作为第二信号
- 连带清理：`tag.delimiter`（`<` `>`）原本也是无彩色灰，会与注释在同明度上撞车，并入正文色；浅色 `primary` 的暖灰 `#6b6252` 与注释灰近乎同色，并入正文色；暗色 `hint` 由 `#8c8c8c` 降到 `#6f6f6f`，与注释拉开明度差
- 文档注释、Markdown 引用与强调跟随注释色
- 同步重新生成 Zed（4 套）、OpenCode、Codex CLI、Claude Code 与 Pi 主题
- bump: package.json 1.2.7、zed-extension 0.2.7

## [1.2.6] - 2026-11-16
### 暗色代码配色：同步为 vim 语义映射
- 浅色换成 vim 语义后，暗色仍走 Gruber 的字符串绿 / 数字橙 / 函数蓝灰，两套主题的语义对不上。本轮把暗色的语义也换成 vim，同时保留 Gruber 的炭黑底与藏蓝标题栏
- 注释 `#858585` → `#7893a5`（vim 蓝的暗底版，钢青，5.51:1，补上斜体与浅色对齐）
- 字符串 `#7fb757` → `#d47784`（vim 红，砖玫瑰，5.73:1）；改由字符串承载红色，不再与 error 撞色：字符串更亮更淡（S 52 / relL 0.29），error 更深更艳（S 71 / relL 0.25）
- 类型/类名沿用 `#7fb757`（vim 绿，7.45:1，与 success / git added 同色）；函数/属性/键名/链接 `#949bb0`/`#95a2c9` → `#5cb0bc`（vim 青，7.10:1）
- 预处理/转义/正则 `#94b0a6`/`#d8bd55` → `#cc8566`（铁锈红，6.02:1）
- 数字/布尔/常量/变量/运算符：`#dc7a45`/`#94b0a6` → 正文色 `#c6c6c6`（vim 会染红，不用）
- Markdown 强调与引用 `#d8bd55`/`#d99f57` → 注释钢青；标题/列表标记 → 关键字哑金
- 峰值亮度：关键字 0.52 最高，其余 ≤0.40，全部 ≥4.5:1；同时清理 tokenColors 里残留的 niagara/quartz/attr 三色
- 同步重新生成 Zed（Simple Dark / Hazy）、OpenCode、Codex CLI、Claude Code 与 Pi 的暗色主题；浅色主题本轮未改动
- bump: package.json 1.2.6、zed-extension 0.2.6

## [1.2.5] - 2026-11-16
### 浅色代码配色：从 MATLAB 换成 Linux vim 默认语义
- 去掉紫色字符串：MATLAB 的紫字符串与关键字蓝在 VS Code / Zed 里显得格格不入，且纯蓝 `#0000FF`、纯紫 `#A020F0` 因纵向色差会持续触发调节抖动。改用 Linux vim 默认的语义映射，再按暖白底重新定色
- 注释 `#1a7f37` → `#4b6577`（vim 蓝的降饱和版，板岩蓝灰，5.62:1，保留斜体）
- 关键字 `#1b4b8f` → `#7a5c00`（vim 的黄在暖白底上收成橄榄，5.74:1）；HTML/JSX 标签、Markdown 标题与列表标记同族
- 字符串 `#7a1fa2` → `#a3212b`（vim 的红，深砖红而非纯饱和，6.86:1）
- 类型/类名 `#1a7f37`（vim 绿，4.66:1）；函数/属性/JSON key/链接 `#0b6a78`（vim 青，5.75:1）
- 预处理指令与转义序列、正则 → `#8c3a1e`（铁锈红，7.03:1）：vim 默认是洋红，这里刻意换成铁锈红，全主题不引入紫色
- 数字/布尔/常量/变量/运算符保持正文深灰 `#1a1a1a`：vim 会把字面量染红，整屏见红反而增加视觉压力，故不着色
- 字体样式沿用极简策略：仅注释与引用用斜体，关键字不加粗
- 同步重新生成 Zed（Simple Light / Hazy）、OpenCode、Codex CLI、Claude Code 与 Pi 的浅色主题；暗色主题本轮未改动
- bump: package.json 1.2.5、zed-extension 0.2.5

## [1.2.4] - 2026-11-16
### VS Code 界面元素可见性修复（侧边栏图标 / 状态栏 / 焦点框）
- 问题：Gruber 的灰褐 `#504945` 被当作前景色使用，它在 `#181818` 上只有 **2.01:1**，远低于 UI 元素 3:1 的下限——表现为活动栏（侧边）未激活图标、通用 codicon、快速选择分组标题、进度条几乎看不见
- 暗色修复：`activityBar.inactiveForeground` `#504945` → `#8c8c8c`（5.28:1）、`icon.foreground` → `#a6a6a6`（7.29:1）、`pickerGroup.foreground` → `#8c8c8c`、`progressBar.background` → `#d8bd55`（9.58:1）
- 焦点指示同步修：`focusBorder` `#504945` → `#d8bd55`、`statusBar.focusBorder` `#303030` → `#d8bd55`（1.4:1 → 9.94:1）
- 删除标记统一：`editorGutter/minimap/overviewRuler` 的 deleted `#94151b`（1.74:1）→ `#c74e39`（3.87:1），与 `gitDecoration.deleted` 同色
- 浅色同类问题：`activityBar.inactiveForeground`、`commandCenter.inactiveForeground` 由 `#9e9e9e` 改为 `#6e6e6e`（2.17/2.29:1 → 4.12/4.36:1）
- 仅改 VS Code 主题文件，其他平台主题本轮未改动
- bump: package.json 1.2.4、zed-extension 0.2.4

## [1.2.3] - 2026-11-16
### 暗色注释改为 JetBrains 灰（让注意力回到代码）
- 注释由 Gruber 棕橙 `#c18132` 改为 JetBrains Darcula 注释灰；Darcula 原值 `#7A7A7A` 在 `#181818` 上只有 4.14:1（Darcula 自身底色 `#2b2b2b` 上更低，仅 3.30:1），故微调为 `#858585`（4.81:1）——观感一致且仍过 WCAG AA
- 文档注释 `#7fb757`（亮绿）同步改为同一灰，否则绿色仍会抢注意力；`TODO`（哑金）与 `comment.error`（红）保留为需要跳出来的例外
- 同步重新生成 Zed（Simple Dark / Hazy）、OpenCode、Codex CLI 暗色主题与 Pi 暗色配置；浅色主题本轮未改动
- bump: package.json 1.2.3、zed-extension 0.2.3

## [1.2.2] - 2026-11-16
### 暗色主题：降亮降饱和（与浅色同一套思路）
- 检出问题：关键字黄 `#ffdd33` 对比度 13.23:1、峰值亮度 0.73、饱和度 100%；数字 `#ff6200` 与 warning `#ff9b21` 饱和度 100%；error `#f43841` 4.64:1 / 饱和度 90%；终端 brightYellow `#ffe566` 峰值亮度 0.78、brightWhite `#f4f4ff` 0.91；ANSI 红 `#c73c3f` 仅 3.51:1。暗底上的高亮度、纯饱和字会“外溢”成光晕，散光下更明显，且纯饱和度的边缘会被眼球色差抹出色带
- 正文 `#d4d4d4` → `#c6c6c6`（11.98:1 → 10.40:1），二级 UI 文字 `#cccccc` → `#bfbfbf`，行号 `#b3b3b3` → `#9a9a9a`；纯白 UI 文字降为 `#e8e8e8`，但标题栏、按钮、徽标、调试状态栏等色块上的文字仍保留 `#ffffff`
- 色相不变，只压饱和度与峰值亮度：关键字 `#ffdd33` → `#d8bd55`（0.73 → 0.52、100% → 63%），字符串 `#79bf46` → `#7fb757`，数字 `#ff6200` → `#dc7a45`（100% → 68%），error `#f43841` → `#e35d64`（4.64 → 5.09:1），warning `#ff9b21` → `#d99f57`，conflict `#f1a5ab` → `#dc9ba1`，modified `#e2c08d` → `#d6b98d`
- 终端：bright 系列同步降亮（亮黄 0.78 → 0.62、亮白 0.91 → 0.75），ANSI 红 `#c73c3f` → `#d05f61`（3.51 → 4.64:1），终端正文与编辑区正文对齐为 `#c6c6c6`
- 语法色在 `#181818` 上全部 ≥4.5:1；同步重生成 Zed（Simple Dark / Hazy）、OpenCode、Codex CLI、Claude Code 暗色主题与 Pi 暗色配置；浅色主题本轮未改动

## [1.2.1] - 2026-11-16
### 浅色主题：暖白降对比（散光友好）
- 底色由纯白 `#ffffff` 改为暖白 `#F5F5F5`，正文由纯黑改为深灰 `#1a1a1a`（白底对比度 21:1 → 15.96:1），降低高对比边缘的光晕（halation）与重影；界面浅色分层层级同步下移一档（侧栏/状态栏 `#ededed`、标签栏 `#ebebeb`、浮层 `#fafafa`、活动栏 `#e7e7e7`），行高亮改为 `#ededed` 以免与底色重叠
- 语法配色保留 MATLAB 骨架但整体降饱和、降亮度：关键字 `#0000FF` → `#1b4b8f`，字符串 `#A020F0` → `#7a1fa2`，注释 `#228B22` → `#1a7f37`，预处理指令 `#B28C00` → `#8a6100`，藏蓝 `#000080` → `#123c63`，转义 `#7F007F` → `#5c1880`。纯蓝/纯紫在视网膜前方成像（纵向色差），长时间阅读会持续触发调节抖动，散光人群尤其明显，故一并压掉
- 原因是只改背景会**降低**可读性：注释绿在纯白底为 4.39:1，换到 `#F5F5F5` 后跌至 4.03:1，预处理金由 3.16:1 跌至 2.90:1，均低于 WCAG AA。重校后注释 4.66:1、预处理金 5.08:1、关键字 7.86:1、字符串 7.57:1
- 状态色与终端 ANSI 换用低饱和暖色系：红 `#b31d28`、绿 `#1a7f37`、黄 `#976404`、品红 `#7a1fa2`、青 `#0e6e7a`、蓝 `#1b4f8f`；终端底色与编辑区一致为 `#F5F5F5`
- 同步重生成 Zed（Simple Light / Simple Light Hazy）、OpenCode、Codex CLI 的 Simple Light，并同步 Claude Code 与 Pi 的浅色主题配置；暗色主题未改动

## [1.2.0]
- 暗色主题整体重做：配色与界面样式移植自 Tsoding Emacs Gruber Minimal（`#181818` 炭黑底、`#ffdd33` 关键字/强调色、`#79bf46` 字符串、`#c18132` 注释、`#ff6200` 数字、`#949bb0` 函数、`#94b0a6` 类型/常量、`#504945` 选区），移除此前混入的藏蓝状态栏、灰蓝选中色与霓虹绿；补全 semanticTokenColors、终端 ANSI、Chat/Peek/Diff/Git 装饰等新版 UI 配色
- 藏蓝"go.dev"配色改为只保留在顶部标题栏：暗色状态栏改用 `#141414`，浅色状态栏改用 `#f3f3f3`；VSCode 与 Zed 主题同步调整
- Zed 暗色主题（Simple Dark / Simple Dark Hazy）整套换成新的 Gruber 调色板，OpenCode、Codex、Claude Code 主题由新调色板重新生成
- 新增 Pi 主题：`pi/themes/simple-dark.json`、`pi/themes/simple-light.json`，覆盖消息、工具、Markdown、Diff、语法与 thinking 渐变
- 新增 OpenCode TUI 自定义主题：`opencode/themes/simple.json`，由 Zed 配色数据生成，包含亮/暗模式并映射语法、Markdown、Diff 与反馈色
- 新增 Codex CLI 主题：`codex/themes/simple-dark.tmTheme`、`simple-light.tmTheme`
- 新增 Claude Code 主题：`claude/themes/simple-dark.json`、`simple-light.json`
- 新增 `scripts/build-opencode-theme.js`、`scripts/build-codex-theme.js`、`scripts/build-claude-theme.js` 与 `npm run build:themes`

## [1.1.0] - 2026-10-10
- 浅色主题代码高亮改为 MATLAB 经典配色：关键字 `#0000FF`、字符串 `#A020F0`、注释 `#228B22`、预处理指令 `#B28C00`，数字/常量回归黑色原色；标题栏/状态栏藏蓝与 UI 配色保持不变
- 同步更新 Zed 浅色主题（Simple Light / Simple Light Hazy）语法配色

## [1.0.0] - 2026-09-15
- 新增 Zed 主题扩展：Simple Dark / Simple Dark Hazy（毛玻璃透明，融合 Subliminal Nightfall Hazy 透明层级）
- dark 主题：白色文本整体降亮度，Function 改为哑光白，状态栏 remote 图标与背景同色
- light 主题：关键字加深提升对比度，状态栏 remote 图标停止高亮，菜单与白色背景区分层级
- 打包版本升级至 1.0.0

- 浅色主题大改版：编辑区改为 Debian vim/emacs 风格纯白底，高亮精简为四色（藏蓝关键字 / 暗红字符串 / 灰绿注释 / 暗绿常量），函数、类型等标识符保持原色，标题栏与状态栏保留 go.dev 藏蓝，标题栏控制按钮改白色
