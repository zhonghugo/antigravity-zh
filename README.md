# 🀄 谷歌反重力汉化插件（antigravity-zh）

为 **Google Antigravity** 桌面客户端（Agent Manager）注入中文翻译的**零依赖**安装器。
纯 Python 实现，无需 Node.js / npm / asar 工具，一键安装、一键还原。

> ⚠️ 非官方语言包。本工具会修改本地 `app.asar`，安装前自动备份，可随时还原。
> Antigravity 官方升级会覆盖补丁，升级后重新运行安装脚本即可。

> 🔧 **本仓库为上游项目的优化分支（fork）**
>
> - 上游项目：[zhonghugo/antigravity-zh](https://github.com/zhonghugo/antigravity-zh)，版权归原作者所有（MIT）
> - 本分支**只做性能优化**：未新增词条、未扩大汉化范围、未改动任何译文
> - 解决的问题：上游版本在**设置页**等文本密集型界面打开极其缓慢（需等待数秒至数十秒）
> - 优化后单节点翻译耗时下降 **280×–543×**，译文与上游**逐字一致**（6092 条语料零差异）
> - 详见文末 [更新日志 v1.3.5-perf](#v135-perf2026-12-08)

## ✨ 特性

- **零外部依赖**：纯 Python 标准库，`python3 install.py` 即装即用
- **全界面汉化**：主界面、设置面板、侧边栏、弹窗、错误提示全覆盖（**5992 条词条 + 动态正则规则**）
- **原生菜单 / 托盘翻译**：顶部菜单栏（File/Edit/View…）与系统托盘菜单一并汉化
- **原生弹窗 / 加载画面**：退出确认弹窗、启动加载画面等主进程原生 UI 一并汉化
- **跨平台**：macOS / Windows / Linux 自动探测安装路径
- **自动备份**：首次安装自动备份原版 `app.asar.bak`
- **一键还原**：`--restore` 恢复官方原版
- **macOS 自动重签名**：解决修改后“应用已损坏”问题
- **保留专有名词**：模型名（Claude Sonnet 4.6 (Thinking)）、斜杠命令（/goal）、品牌名保留英文

## 📥 安装

```bash
# 本优化分支
git clone https://github.com/shixun926-dotcom/antigravity-zh.git
# 或使用上游原版
# git clone https://github.com/zhonghugo/antigravity-zh.git
cd antigravity-zh

# 安装汉化（自动探测路径）
python3 install.py

# 指定路径安装
python3 install.py --asar "/自定义路径/Contents/Resources/app.asar"

# 还原官方原版
python3 install.py --restore

# 查看状态
python3 install.py --status
```

> 安装前请先完全退出 Antigravity（脚本会检测并提示）。

## 🧩 工作原理

1. 解包 `app.asar`
2. 向 `dist/preload.js` 与 `dist/ideInstall/wizardPreload.js` 注入 DOM 翻译引擎
   （MutationObserver 实时监听 + 5992 条中英词典，属性/placeholder/title 一并翻译）
3. 向 `dist/menu.js` 注入原生菜单翻译、`dist/tray.js` 注入托盘菜单翻译
4. 向 `dist/main.js` 注入退出确认弹窗翻译、`dist/loadingOverlay.js` 注入启动加载画面翻译
5. 重新打包（`chrome-devtools-mcp` 保持 unpacked，不影响功能）
6. macOS 自动 ad-hoc 重签名

## 📁 项目结构

```
antigravity-zh/
├── install.py          # 主安装器（安装/还原/状态）
├── asar.py             # 纯 Python asar 解包/打包库
├── dicts/
│   ├── zh_cn.json      # 5992 条全量翻译词典
│   └── engine.js       # DOM 翻译引擎模板（含 __DICT_ITEMS__ 占位符与动态正则规则）
├── SKILL.md            # AI 智能体技能说明（可直接作为豆包工作 Skill 使用）
└── LICENSE             # MIT
```

## 📝 更新日志

### v1.3.5-perf（2026-12-08）

> 本条目为**本仓库（优化分支）**的改动，上游 `zhonghugo/antigravity-zh` 无此提交。
> 除性能外无任何行为变化，译文与上游 v1.3.4 完全一致。

* **修复设置页打开极慢（核心问题）**：注入到 `dist/preload.js` /
  `dist/ideInstall/wizardPreload.js` 的翻译引擎中，`translateString()` 每处理一个
  文本节点都要 (1) 遍历全部 5992 条词条并逐条 `toLowerCase()`，且执行**两轮**；
  (2) 再遍历全部 5992 条词条，**每条都 `new RegExp()` 重新编译**。
  设置页含数百个文本节点，累计产生百万级正则编译，打开需等待数秒至数十秒
* 改用引擎中**原本就存在**的 `lowerIndex`（小写索引）做 O(1) 查表，删除两处全量遍历
* 新增按首词构建的倒排索引 `firstWordIndex` 与候选筛选函数 `candidateKeys()`，
  配合原文子串预筛，单次翻译的候选词条由 5992 条降至几十条
* 新增 `keyRegex()` 预编译正则缓存，消除逐次 `new RegExp` 编译开销
* 新增 `trCache` 译文缓存（上限 2 万条，词典热重载时自动清空），
  重复文案直接命中
* **实测**（冷路径、每次调用使用唯一字符串）：

  | 场景 | 优化前 | 优化后 | 提升 |
  | --- | --- | --- | --- |
  | 长文案（设置项说明，>3 词） | 16,571 µs | 59 µs | **280×** |
  | 短文案（按钮/标签，≤3 词） | 16,288 µs | 30 µs | **543×** |
  | 词典精确命中 | 1.4 µs | 0.94 µs | 1.4× |

* **兼容性**：6092 条语料新旧引擎输出**零差异**；`main.js` / `menu.js` / `tray.js` /
  `preload.js` / `wizardPreload.js` 全部通过语法校验
* 回滚方式不变：`python install.py --restore`

### v1.3.4（2026-12-04）

* 修复首页问候语整段英文（`Welcome back, zhenhong. Where should we pick up?`）：
  用户名是动态值，改为正则模板处理，三种轮换问候（Welcome back / Hey / Good to see you）
  的具名与匿名版本全部覆盖
* 修复模型选择器与套餐提示英文：`Paid Pro`、`Upgrade for access`、
  `Start paid Pro for Argon & Neon`、`Higher limits on AI Pro / Ultra`、
  `Upgrade for highest rate limits`、`Upgrade to AI Ultra`、`Starter Quota`、
  `Google AI Pro · Trial` 等词条补齐
* 修复模型访问说明整段英文（`Available on paid Google AI Pro and Ultra plans.
  Not included with your current plan.`）：整句与拆分句两种形式都能翻译
* 词典：5992 条

### v1.3.3（2026-11-22）

* 修复 Windows 下文件/文件夹图标显示为碎图：Antigravity 自带的 language_server
  以非法的 `Content-Type: image/svg` 返回 `/symbols-icons/*.svg`，Chromium 拒绝在
  `<img>` 中渲染。翻译引擎现在监听图标加载失败事件，自动取回 SVG 并以 data URL
  重新加载，文件、文件夹、附件图标恢复正常。图标正常加载时不会触发该逻辑，
  macOS / Linux 不受影响
* 修复模型下线提示整段英文（`Use Hydrogen for better quality with lower quota
  usage. Leaving on Nov 30.`）：模型名和下线日期改为动态模板，日期自动转成中文
  （`使用 Hydrogen 可获得更好的质量、消耗更少额度。11月30日下线。`）

### v1.3.2（2026-11-22）

* 修复升级通知中英夹杂（如 `Opus 5.5 … will 不再 be 可用 on your …`）：模型名与生效日期
  改为动态正则规则，不再依赖写死的 `Sonnet 5.5 / November 2, 2026` 词条，
  模型名被 DOM 拆成独立节点时也能逐段正确翻译
* 修复多行设置说明（Always Proceed / Request Review 等）整段不翻译：新增空白归一化索引，
  换行、制表符、缩进与词典键不一致时仍能精确命中
* 修复译文被二次翻译：已含中文的文本不再进入长句逐词替换（`网关错误 (502 Bad Gateway)`
  不再套娃成 `网关错误 (502 网关错误 (502 Bad Gateway))`）
* 修复斜杠命令被拆词：`/browser` 不再被替换成 `/浏览器`，与「保留专有名词」原则保持一致
* 长句兜底新增破碎译文检测：逐段替换后若仍有英文虚词夹在中英之间（`will` / `be` / `on` /
  `your` 等），整句保持英文原文，不再输出半中半英
* 词典：5979 条。删除 3 条污染键，统一称呼为「您」，补齐 `Extension`、`SYSTEM`、
  `Best of N`、`BoN`、`≥ 1s/1m/5m/5s` 等原样返回的界面词条

### v1.3.1（2026-10-21）

* 思考链正文保持英文：`thinking-collapsible` / `planner-response-text` / `artifact-view`
  容器与 `.cursor-edit` 编辑预览整块跳过翻译——模型生成的自由文本不逐词硬翻，
  无法整句翻译时保持英文原样，避免中英夹杂；「已思考 X 秒」触发药丸是系统 UI，放行汉化
* 修复：`fmtDuration` 相邻单位间缺空格（`1 小时2 分` → `1 小时 2 分`），
  `Worked for` / `Thought for` 动态块改走 `fmtDuration`，支持 `1d2h3m4.5s` 混合单位
* 修复：`Permanently delete ...` 尾部 ASCII 句点未转全角（`永久删除 Old Tasks.` → `永久删除 Old Tasks。`）

### v1.3.0（2026-10-13）

* 词典：1855 → 5982 条。系统性对比 7 个社区汉化项目（Antigravity-Chinese-Localization、
  Antigravity-Hans、Antigravity-zh-CN、antigravity-chinese、antigravity-chinese-locale、
  antigravity-chinese-Zero-Touch、AntigravityCN），合并其词典精华并统一术语
  （工件/审查/沙箱/分叉/自定义扩展/额度/智能体），过滤 URL、占位符不匹配、
  超长条目与污染 key（AntigravityCN 有 61 条 key 被其引擎部分翻译后存回词典的中英混合串）
* 引擎新增动态正则规则层（dynamicRules）：约 100 条整串锚定规则，覆盖 N 前/重置倒计时、
  配额提示、日期时间（Jan 5 - Mar 10、10:30 AM）、永久删除确认、快捷键提示、
  分屏/终端/模型选择等动态文案；在词典精确匹配之后执行，不劫持已校对词条
* 引擎新增 `fmtDuration`：`Worked for 1h2m` → `已工作 1 小时 2 分`（紧凑时长自动补空格）
* 引擎短句翻译门槛改为"全部单词已知"（词均在词典中才输出翻译），替代原 80% 字符覆盖率，
  消除 "Failed to run" → "已失败 to 运行" 式中英夹杂
* 吸收 Zero-Touch 项目补充规则：`5m ago` 紧凑时间、`showing X of Y`、`Fold lines`、
  `Run command: X`、`Load older messages` 等；`Close (Esc)` 等缺失词条
* 吸收 AntigravityCN 项目补充规则：`Thinking (X)`、`N searches`、`N% remaining`、
  纯数量短语（`45 minutes` / `3 days`）等；补齐 Hourly/Daily Limit 剩余额度等缺失词条
* 修复：统一「子代理」→「子智能体」（保留网络代理 Proxy 语义的 15 条不受影响）
* 修复（重要）：install.py 旧格式引擎升级时会产生**重复引擎块**——旧引擎在前先翻译，
  新词典永不生效。现改为从第一个引擎起点到文件尾整体重建，历史重复块一并清除

### v1.2.0（2026-10-06）

* 词典：1583 → 1831 条。基于实际 UI 代码（main bundle）提取漏翻词条，补齐插件市场、
  反馈问卷、加载/状态提示、查找替换栏、附件标签、调度频率等场景
* 修复：统一核心术语——Artifact 工件、Worktree 工作树、Sandbox 沙箱、Review 审查、
  Fork 分叉、订阅 plan 套餐，并区分 quota（配额）与 credits（额度）
* 修复：清除约 20 条冗余英文括注（如"默认 (Default)"），主题名 Catppuccin/Dracula 保留原名
* 修复：引擎内置词典与 `zh_cn.json` 多处同键不同值（内置优先导致词典修改不生效），已全部对齐
* 修复：coreWords 移除 `for→持续`、`worked→工作了`、`thought→思考了`、`explored→浏览了`、
  `js→Js` 等易把正常语句拼成乱码的词条（对应的动态状态正则已覆盖）
* 修复：`Worked for 2m 30s` / `Thought for 1h` 类时长状态支持分钟/小时并转换单位（此前仅支持秒）
* 词典：1831 → 1855 条。补齐设置页技能/插件的描述翻译（Gemini API、
  Antigravity SDK、Sepia、agy-customizations 等本机已装项），以及
  Plugins/Plugin/Automations/Preview 栏目标题与"Plugin: xxx"徽章
* 修复：设置页技能/插件英文描述被逐词替换成中英夹杂（如"multi-回合聊天"、
  "their 正在加载 priority"）。引擎新增覆盖率门槛——长句命中不足 65%、
  短句不足 80% 时保持原文不再硬翻；连字符复合词（agy-customizations、
  text-to-video 等）不再被拆词误翻
* 修复：词典更新后重装不生效——重装时按 TAG 判断"已注入"直接跳过，导致新旧词典
  同标签时永不更新。现改为整体重建追加的引擎块（顺带刷新内置词典 / coreWords / 动态规则），
  内容无变化时才跳过
* 修复：`• Asks for Review` 词条错贴为另一条描述的译文

### v1.1.1（2026-09-07）

* 修复：macOS 重签名目标路径错误（多算一层目录导致签名到 /Applications 而非 .app，签名始终失败）
* 修复：`app.asar` 替换改为同目录暂存 + `os.replace` 原子替换，失败自动回滚 unpacked，避免中断产生损坏文件
* 修复：asar 文件头校验语义（首字段是 pickle payload 长度而非版本号），增加 pickle_size 合理性检查
* 修复：`check_app_running` 误报（`pgrep -f Antigravity` 会匹配命令行含该词的任意进程，如打开本仓库的编辑器）
* 优化：翻译引擎预排序词典缓存，避免每次翻译重复 `Object.keys/filter/sort`
* 词典：`Operation not permitted` 去除冗余英文括注

### v1.1.0（2026-09-06）
- 修复：命令权限弹窗标题/警告行未翻译（补 8 条词条）
- 修复：动态拼接选项（如 `Yes, and always allow '<cmd>' in this conversation`）部分翻译
- 修复：长文本子串匹配仅支持 >3 词，放宽到 >=4 字符
- 修复：从零注入时 `extraDict` 未合并到 `dictionary` 导致全英文
- 修复：分词正则 `/s+/` 缺少反斜杠导致词数计算错误
- 词典：1566 → 1583 条

### v1.0.0（2026-09-05）
- 首次发布：零依赖纯 Python 安装器
- 纯 Python asar 解包/打包（与官方 @electron/asar 交叉验证一致）
- 1566 条中英词典 + DOM 翻译引擎
- 原生菜单 / 托盘菜单翻译
- 一键安装 / 还原 / 状态检测

## 🔧 常见问题

**Q: 汉化后界面没变化**
A: 确认已完全退出并重新启动 Antigravity（不是最小化）。

**Q: 提示“应用已损坏，无法打开”？**
A: 执行 `sudo xattr -rd com.apple.quarantine /Applications/Antigravity.app`。

**Q: 官方更新后汉化失效？**
A: 正常现象，重新运行 `python3 install.py` 即可。

**Q: 部分界面仍是英文？**
A: 新版本可能引入词典未覆盖的词条。欢迎在 `dicts/zh_cn.json` 中补充并提交 PR，
   或到 Issues 反馈缺失词条。

**Q: 文件图标变成碎图 / 不显示了？**
A: 这是 Antigravity Windows 版 language_server 返回 SVG 图标时使用了非法 MIME
   （`image/svg`）导致的官方 bug，与汉化无关。v1.3.3 起引擎会自动修复；
   请重新运行 `python3 install.py` 并重启应用。

**Q: 如何完全恢复原版？**
A: `python3 install.py --restore`，脚本会用备份恢复。

## 🤝 贡献

- 补充翻译词条：编辑 `dicts/zh_cn.json`（`"英文原文": "中文翻译"`）
- 报告问题 / 建议：GitHub Issues

## ⚖️ 免责声明

本项目与 Google 及 Antigravity 官方团队无关，不包含 Antigravity 任何二进制内容。
修改 `app.asar` 可能违反官方服务条款，请自行评估使用风险。

## 📄 License

[MIT](LICENSE)

本优化分支同样以 MIT 协议发布。原始项目版权归 [zhonghugo](https://github.com/zhonghugo) 所有，
本分支仅在其基础上做性能优化，不主张新增版权。
