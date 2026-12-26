# ui-unslop

> 把 AI 写出来的前端界面彻底「去 AI 味」的 Agent Skill（10 条核心 UI 规则 `U1`–`U10` + 4 条企业级 B2B 高密度护栏 `G1`–`G4` + `ripgrep` 静态审计清单）。

很多时候把一个工具产品做廉价的，并不是紫色渐变或霓虹发光，而是彩虹左边框、到处塞解释文案、弹窗套弹窗、满屏绿色正常标签、异步加载乱跳这些交互和排版细节。

把这个 Skill 装进你的 Coding Agent，让 AI 在**写前端、改样式、重构页面、做 UI 走查**时自动对照 10 条规则和 4 条 B2B 护栏执行，省得一遍遍口头返工。

## 一键安装

支持 Claude Code、Codex、Cursor、Antigravity、Windsurf 等支持 Agent Skills 规范的工具：

```bash
npx skills add liusai0820/ui-unslop
```

### 手动安装

如果你想手动放入指定工具的 skills 目录：

```bash
git clone https://github.com/liusai0820/ui-unslop.git ~/.agents/skills/ui-unslop
```

- **Claude Code**：复制到 `~/.claude/skills/ui-unslop`
- **Codex / Antigravity / 通用**：复制到 `~/.agents/skills/ui-unslop`

## 怎么用

安装完成后，在对话中直接让 Agent 调用，或在写前端/做 UI 走查时提及即可：

- 新建或重构界面：`用 ui-unslop 规则重构这个页面的布局和交互`
- 存量项目体检：`按 ui-unslop 审计一下 src/ 下的所有前端页面，按 P0/P1/P2 输出问题清单和修复建议`

## 10 条核心规则速查（`U1`–`U10`）

| 编号 | 规则 | 一句话要点 |
| :--- | :--- | :--- |
| **U1** | 去掉彩色左/顶装饰边框 | 卡片和列表不用 3–4px 彩虹竖条，改用 `1px` 中性浅灰分隔线或层级底色 |
| **U2** | 删掉多余解释文字 | 删掉复述标题或教用户怎么点按钮的 `subtitle` / `helperText` |
| **U3** | 永远别做弹窗套弹窗 | 全局遮罩层数 `<= 1`，子流程改用行内下拉、页内返回视图或分栏 |
| **U4** | 说人话，别写鸡汤文案 | 用字面业务名词和准确动词，去掉营销口号、感叹号、装饰 Emoji 与内部工程黑话 |
| **U5** | 审完一遍再狠砍一半 | 二次做减法：删掉无用欢迎横幅、重复汇总卡、假进度条和多层套娃边框 |
| **U6** | 彩色标签只留给异常项 | 正常状态用纯文本或不贴胶囊，彩色徽章只留给错误、逾期、阻断与待人工处理 |
| **U7** | 加载时别让页面乱跳 | 提前锁死图片/图表宽高比，Toast 脱离文档流，选中态用 `box-shadow` 不改边框宽度，数字统一 `tabular-nums` |
| **U8** | 让整行都能点击 | 单一意图的列表行去掉末尾重复的“查看/详情”链接，整行做键盘可达热区加 `›` |
| **U9** | 对齐真实成熟产品顺序 | 按“范围/参数 → 核心事实/风险 → 汇总/结论 → 紧贴其下的主按钮”排列，长标签柱状图改横向 |
| **U10** | 骨架屏只用统一的一套 | 异步区域最多切换一次，骨架屏 1:1 对齐真实布局，空状态必须 `hasLoaded && !isLoading` 才渲染 |

## 企业级 B2B 护栏（`G1`–`G4`）

避免把消费级极简风误伤到金融、制造、运营分析等高密度工作台：

- **G1（护住 `U2`）**：保留非直观业务公式、财务/汇率口径、模拟免责声明，只删纯界面操作废话。
- **G2（护住 `U5`）**：10 行以上的运营看板与台账保留 1 条真实数据驱动的核心 KPI 和必要筛选器，只砍重复卡片与假进度条。
- **G3（护住 `U8`）**：数据核对表（需划选复制 ID/账号/金额）和多按钮行禁止用 `<button>` 吞掉划选；整行点击需加 `window.getSelection()?.toString()` 保护。
- **G4（护住 `U1`/`U6`）**：保留主键（`PK`）、脱敏标记（`MASK`/`REDACT`）、规则编号及真实风险阻断（`BLOCKED`/告警）标识。

## 仓库结构

```text
ui-unslop/
├── SKILL.md                      # Skill 主指令（核心规则、B2B 护栏、构建与审计工作流）
├── references/
│   └── audit-checklist.md        # U1–U10 逐条对照基准 + ripgrep 静态扫描套件
├── README.md
└── LICENSE
```

## 致谢

核心 `U1`–`U10` 规则源自 Staff Frontend Engineer Gokhan Kurt（[@gkurttech](https://x.com/gkurttech)）的分享 *How to unslop your UI, part 1*，在此基础上补充了企业级 B2B 高密度护栏（`G1`–`G4`）与可落地的静态代码审计工作流。

## License

MIT
