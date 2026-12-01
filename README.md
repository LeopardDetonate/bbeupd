> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

<h1 align="center">明澈 · Limpid</h1>

<p align="center"><img src="docs/logo.svg" alt="Limpid logo" width="96" /></p>

<p align="center"><a href="README.en.md">English</a> · 简体中文</p>

<p align="center">
  <strong>An AI workspace for equity investment research</strong><br />
  Quotes, portfolios, research, and judgment live in one place — so every conclusion can be traced back to its evidence.
</p>

<p align="center">
  <a href="https://limpid.harveydu.top">Live demo</a> ·
  <a href="https://limpid.harveydu.top/mobile">Mobile</a> ·
  <a href="#产品预览">Product preview</a> ·
  <a href="#核心功能">Core features</a> ·
  <a href="#快速开始">Quick start</a> ·
  <a href="#数据说明">Data notes</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

<p align="center">
  <a href="https://github.com/Luckyou-d/Limpid/actions/workflows/pr.yml"><img src="https://github.com/Luckyou-d/Limpid/actions/workflows/pr.yml/badge.svg" alt="PR checks" /></a>
  <img src="https://img.shields.io/badge/version-0.1.0--beta.1-0ea5e9" alt="version 0.1.0-beta.1" />
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT License" />
  <img src="https://img.shields.io/badge/Cloudflare-Workers-f38020" alt="Cloudflare Workers" />
  <img src="https://img.shields.io/badge/JavaScript-no%20framework-f7df1e" alt="No framework" />
</p>

## Why Limpid

Researching a single stock means chasing price, filings, news, and your own judgment across a handful of separate windows. When the work is over, all that usually survives is one line of conclusion — with no record of what it rested on, which data has gone stale, or what change would overturn it.

**Limpid brings research back into a single workspace: Today → Discover → Workspace → Deep Research → Thesis → Ongoing Review.** Every step keeps its evidence, so a judgment can be checked and, when needed, corrected.

## Product preview

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/desktop-today.png" alt="Today overview" /><br /><sub>Today overview</sub></td>
    <td align="center"><img src="docs/screenshots/desktop-discover.png" alt="Opportunity discovery" /><br /><sub>Opportunity discovery: screening tasks with visible rules</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/desktop-workspace-chart.png" alt="Workspace candlestick chart" /><br /><sub>Workspace: candlesticks with EMA overlay</sub></td>
    <td align="center"><img src="docs/screenshots/desktop-workspace-financials.png" alt="Workspace financial statements" /><br /><sub>Workspace: financial statements</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/desktop-workspace-news.png" alt="Workspace news" /><br /><sub>Workspace: news</sub></td>
    <td align="center"><img src="docs/screenshots/desktop-portfolio.png" alt="Portfolio" /><br /><sub>Portfolio: concentration and risk diagnostics</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/desktop-compare.png" alt="Compare" /><br /><sub>Comparing multiple symbols</sub></td>
    <td align="center"><img src="docs/screenshots/desktop-alerts.png" alt="Alerts" /><br /><sub>Alerts: price and indicator conditions</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/desktop-research.png" alt="Deep research" /><br /><sub>Deep research: capability run log and structured conclusions</sub></td>
    <td align="center"><img src="docs/screenshots/desktop-thesis.png" alt="Thesis" /><br /><sub>Thesis: checking each assumption</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/desktop-skills.png" alt="Skills hub" /><br /><sub>Skills hub: an index of capabilities loaded on demand</sub></td>
    <td align="center"><img src="docs/screenshots/desktop-evaluation.png" alt="Evaluation hub" /><br /><sub>Evaluation hub: benchmark results</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/desktop-events.png" alt="Events" /><br /><sub>Events and catalyst calendar</sub></td>
    <td align="center"><img src="docs/screenshots/desktop-profile.png" alt="Profile and security" /><br /><sub>Profile and security: read-only mode and data source status</sub></td>
  </tr>
  <tr>
    <td align="center" colspan="2"><sub><b>Mobile</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/mobile-today.png" alt="Mobile today" width="220" /><br /><sub>Today</sub></td>
    <td align="center"><img src="docs/screenshots/mobile-workspace.png" alt="Mobile workspace" width="220" /><br /><sub>Workspace</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/mobile-portfolio.png" alt="移动端组合" width="220" /><br /><sub>组合</sub></td>
    <td align="center"><img src="docs/screenshots/mobile-copilot.png" alt="移动端副驾驶" width="220" /><br /><sub>Agent 副驾驶</sub></td>
  </tr>
</table>

## 核心功能

### 1. 今日总览
进入产品后的第一屏。汇总组合总资产、当日与累计盈亏、现金占比，列出自选中的涨跌幅前列，并展示即将发生的事件与市场脉搏（标普、纳指、道指、VIX）。点击自选中的任一标的，即可跳转到工作台，并同步到右侧副驾驶的上下文中。

### 2. 机会发现
以任务目录的形式组织筛选规则，每条规则都写明判定条件，例如"RSI(14) < 35 且量比 > 1.0x""60 日回撤超过 15%""现价逼近 52 周高点"。规则按技术结构、相对强弱、市场异动、基本面估值、事件驱动等类别归档，并标注所需的数据源。

### 3. 工作台
单个标的的深度视图，包含三个标签：
- **K 线**：日线与周线切换，支持 EMA(6、12、20) 叠加，显示 OHLC 与成交量。
- **财务报表**：展示三大报表与估值倍数（PE、PB、EV/EBITDA）。这些数据依赖 Longbridge CLI 或付费数据源，未接入时页面明确显示"能力未就绪"，而不是留白。
- **新闻**：展示个股新闻与监管公告。同样依赖 Longbridge 新闻能力，未就绪时说明缺失原因，并引导到"事件"页查看催化日历。

### 4. 深度研究
选择标的与策略后，系统按能力逐项执行研究，并记录每一项的结果：成功、部分成功或不可用，同时标注数据来源与时效。最终输出结构化结论，包括立场（看多、看空或待复核）、置信度、多头与空头论据、催化因素与风险点，并说明与当前组合敞口的关联。结论可导出为 Markdown，也可以一键保存为投资逻辑。

### 5. 投资逻辑
把研究结论保存为可追踪的假设。每条假设都有状态标记（成立、待验证或已证伪），系统会用最新行情逐条核对，发现被证伪时提示复核。每次重新评估都会记录时间、所用模型与结论变化，方便回看判断是如何演变的。

### 6. 投资组合
展示持仓的权重、成本价、现价、盈亏和行业簇分布，计算 HHI 集中度、前三大持仓占比，以及 AI 半导体等簇的合计权重。页面提供"复核组合集中度与回撤风险"等入口，可以直接交给副驾驶分析。持仓可以新增和移除，只影响本地演示数据。

### 7. 对比
默认并排比较 NVDA、AVGO、MSFT、AAPL 等标的，可自行增减。对比维度包括单日涨跌幅、区间回报，以及归一化后的相对走势曲线，便于观察强弱分化。

### 8. 提醒
为标的设置条件提醒，支持价格跌破或突破、RSI 低于阈值、簇权重超限等类型。每条提醒可单独开关，并附有说明，例如"240 股持仓的风控观察线"。

### 9. 事件与催化剂
按日期列出财报、宏观数据、产品发布等催化剂，标注对组合的影响权重（例如"持仓权重 17.2%"），并列出需要验证的要点，便于提前准备。

### 10. 技能中心
以能力索引的形式展示 Agent 可用的技能。每项技能列出必需能力与可选能力，显示就绪状态（完全就绪、部分就绪、缺少数据源、已禁用），并可开关。技能说明中写明安全边界，例如只能读取指定路径、不能写入或执行操作。

### 11. 评测中心
展示 Agent 的基准评测结果，包括任务完成度、工具参数校验、部分失败时的诚实度、数据来源标注、上下文绑定准确率和研究结构完整性。同一任务下还能对比不同模型的耗时与用量。

### 12. Agent 副驾驶
右侧常驻面板，上下文随当前页面和标的变化，显示视图、标的与持仓信息。提供场景化快捷问题，例如复核组合集中度、查看 NVDA 持仓与超卖 K 线、对比 NVDA 与 AVGO。可切换模型和推理强度，回复会标注所用模型与耗时。副驾驶只读，不包含下单指令。

### 13. 效率与移动端
- **命令面板**：按 `Ctrl/⌘ + K` 快速跳转页面或标的。
- **主题**：浅色与深色主题一键切换。
- **移动端**（`/mobile.html`）：覆盖今日、工作台、组合、副驾驶四个主要入口，布局为单列，适合手机浏览。

### 14. 个人与安全
展示只读边界与数据源状态：交易类能力数量为 0，行情连接器与快照时间，本地保存的位置，以及数据缺失时的显示策略。可以在此刷新行情快照，或前往连接与模型设置。

## 快速开始

**本地运行**（无需安装依赖，无需 API Key）：

```bash
git clone https://github.com/Luckyou-d/Limpid.git
cd Limpid
python -m http.server 8788 --directory public
```

打开 http://localhost:8788 ，移动端界面位于 http://localhost:8788/mobile.html 。

**检查**：

```bash
node scripts/smoke.mjs
```

脚本会对所有 JavaScript 做语法检查、校验演示数据结构、检查页面资源引用、扫描残留文案，并校验部署配置。

**部署到 Cloudflare Workers**：

```bash
npx wrangler login
npx wrangler deploy
```

在 `wrangler.jsonc` 的 `routes` 中填写自己的域名即可绑定。也可以使用 Cloudflare Pages 连接本仓库，输出目录设为 `public`。

## 项目结构

| 路径 | 说明 |
|---|---|
| `public/` | 页面、样式与脚本（纯静态，无构建步骤） |
| `src/worker.js` | Workers 入口，负责 `/mobile` 等路由改写 |
| `scripts/smoke.mjs` | 冒烟检查（语法、数据、资源、残留、配置） |
| `docs/` | 截图与 Logo |
| `.github/workflows/` | PR 检查与版本发布流程 |
| `wrangler.jsonc`、`vercel.json` | Cloudflare Workers 与 Vercel 部署配置 |

## 数据说明

- 行情与 K 线为内置快照，基于 Yahoo Finance 延迟数据整理，不会实时刷新。
- 组合、事件、研究报告均为示例数据，仅用于展示界面与分析流程，不构成投资建议。
- 副驾驶的回复来自场景化的预设内容，不调用外部大模型。
- 项目不接入交易接口，不会下单或转移资金。
- 财务与估值字段依赖 Longbridge CLI 或付费数据源，未接入时显示 `—` 并说明原因。
## 更新日志与贡献

- 版本记录见 [CHANGELOG.md](CHANGELOG.md)。
- 参与开发请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 许可证

本项目基于 [MIT License](LICENSE) 开源。


---

**📡 free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
