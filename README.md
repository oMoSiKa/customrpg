<p align="center">
  <img src="docs/assets/banner.svg" alt="CustomRPG — 1 个权威 Core 与 16 个可插拔玩法增补（17 个源码模块；正式服 17/17 已部署）" width="100%">
</p>

<h1 align="center">CustomRPG</h1>

<p align="center"><strong>把 RPG 的深度，藏进每一次自然操作。</strong></p>

<p align="center">Paper 26.3 RPG · 1 个权威 Core · 16 个可插拔玩法增补 · 共 17 个源码模块</p>

<p align="center">
  <img alt="Paper 26.3" src="https://img.shields.io/badge/Paper-26.3-1f6feb?logo=papermc&logoColor=white">
  <img alt="Java 25" src="https://img.shields.io/badge/Java-25-orange?logo=openjdk&logoColor=white">
  <img alt="2781 tests" src="https://img.shields.io/badge/Tests-2781%20cases%20%C2%B7%200%20failed-16a34a">
  <img alt="144 acceptance checks" src="https://img.shields.io/badge/Acceptance-144%20checks-0ea5e9">
  <a href="https://github.com/oMoSiKa/customrpg/wiki"><img alt="CustomRPG Wiki" src="https://img.shields.io/badge/Wiki-完整文档-2ea44f?logo=github"></a>
  <img alt="docs only" src="https://img.shields.io/badge/Repository-docs%20only-8957e5">
</p>

<p align="center">
  <strong><a href="https://github.com/oMoSiKa/customrpg/wiki">📖 打开 CustomRPG Wiki：安装、命令、权限与配置 →</a></strong>
</p>

<p align="center">
  <strong><a href="docs/acceptance.html">打开 144 项交互验收台 →</a></strong>
  &nbsp;·&nbsp;
  <a href="docs/CURRENT_STATE.md">查看运行快照</a>
  &nbsp;·&nbsp;
  <a href="docs/PROJECT_MAP.md">浏览功能模块树</a>
</p>

<p align="center">
  <kbd>Paper 26.3</kbd>
  <kbd>Java 25</kbd>
  <kbd>17 个源码模块</kbd>
  <kbd>17/17 已部署</kbd>
  <kbd>32 个正式服插件</kbd>
  <kbd>2781 用例</kbd>
  <kbd>144 项验收</kbd>
</p>

> **当前状态（2026-12-11 17:15）**：源码包含 **1 Core + 16 增补 = 17 个模块**；正式服 **17/17 已部署并加载**，共 **32 个插件（2 Paper + 30 Bukkit）**。Talents、Prestige 与 Shop 均已启用；2 个 QA 测试插件已移出正式服，Shop 黑市配置已修正。

> 这不是一组各自记账的插件拼盘，而是一套有统一底座、可逐步长出玩法的 RPG 系统。

<p align="center">
  <img src="docs/assets/gameplay-loop.svg" alt="CustomRPG 玩法闭环：探索、战斗、掉落、交易、制作、副本与任务" width="100%">
</p>

## 为什么是 CustomRPG

- **单一权威 Core**：属性、物品、战斗、结算与审计只有一个事实来源，增补不复制核心账本。
- **玩法解耦**：制作、经济、任务、副本、交易等能力各自成模块，可独立启用与演进。
- **钱物只走结算**：任何奖励、扣款、转移都汇入统一结算路径，减少模块间的状态漂移。
- **配置驱动**：武器、技能、套装、商店、任务与站台尽量由数据定义，内容迭代不靠硬编码。
- **战斗与成长相连**：等级、属性、生命、装备、技能与掉落围绕同一条成长曲线设计。
- **界面围绕操作**：总菜单、HUD、站台与验收台优先减少寻找成本，让玩家把注意力放在行动上。

## 2026-12 新能力

| 领域 | 本月亮点 |
|:--|:--|
| **入口与信息** | **RPG 总菜单**统一玩法入口；**HUD 双模式**在完整角色面板与精简视野间切换。 |
| **战斗与装备** | 上线 **8 种武器右键技能**与**宝石打孔**；管理员发放支持在线背包、离线或满包进入核心待领取箱。 |
| **制作与仓储** | **副职业**统一进入炼药/锻造；配方成功交付 10 次解锁**一键完成**；仓库支持**背包直存**与 **9 个快捷槽**。 |
| **成长与构筑** | **Talents** 提供五类武器树、共享点数、路线互斥与洗点；**Prestige** 提供 1 主 + 2 副头衔、9 个零散成就槽与十阶成就。两者均已在正式服 17/17 部署中启用。 |
| **任务与内容** | **Quest 任务工坊**组织主线、支线与每日内容；**L 键成就页**集中展示长期进度；副本支持组队、计时、战报与奖励。 |
| **经济与交易** | 市场支持**一口价、拍卖、收购单、供货**；商店支持**一键结算**；交易提供**免打扰**与**收据**。 |
| **交付与验证** | **353 个套件 / 2781 个用例 / 0 失败**；验收 **144 项 / 21 个分组**；正式服 **32 个插件**、**0 个缺失硬依赖**；Security `BLOCK 0 / WARN 3`。 |

## 验收台预览

<p align="center">
  <a href="docs/acceptance.html">
    <img src="docs/assets/acceptance-preview.png" alt="历史验收台界面预览；当前清单已扩展为 144 项、21 个分组" width="100%">
  </a>
</p>

## 模块地图

CustomRPG 源码由 **1 个 Core + 16 个可插拔增补**组成，共 17 个模块。正式服 **17/17 已部署并加载**（1 Core + 16 增补），共 **32 个插件**；2 个 QA 测试插件已移出生产。

| 模块 | 一句话职责 |
|:--|:--|
| **Core** | 单一权威底座，负责属性、等级、生命、战斗、物品、套装、修理、结算、审计与跨模块对接。 |
| **Actions** | 提供动作、连招、技能书解锁、命中几何与多目标，并由武器模板配置驱动。 |
| **Sanity** | 处理理智、区域扣除、意志检定、三阶段、崩溃与美德。 |
| **HUD** | 提供完整/精简角色面板、血条缩放、飘字与钱包通道。 |
| **Craft** | 承接制作、升阶、镶嵌、打孔、5 合 1、分解、火候站台、委托与配方熟练。 |
| **Talents** | 五类武器树状天赋、按阶级分配共享点数、路线互斥与全局洗点。 |
| **Prestige** | 1 个主头衔 + 2 个副头衔、9 个零散成就槽、十阶成就与角色阶级。 |
| **Economy** | 处理转账、流水、排行、管理员经济操作与 Vault 桥接。 |
| **Redeem** | 管理兑换码、批次、限次核销与追溯。 |
| **Storage** | 提供 36 格主仓、9 个快捷槽、垃圾箱、待领取箱与背包直存。 |
| **Trade** | 承载面对面交易、快捷请求、免打扰、收据、税与退款。 |
| **Market** | 承载交易行、一口价、拍卖、收购单、供货与资金托管。 |
| **Shop** | 提供商店总览、分档购买、点券商城与 NPC 商店。 |
| **Lottery** | 管理多奖池、权重、保底、每日限额与概率公开。 |
| **Dungeon** | 管理副本流程、组队、计时、波次、战报与奖励。 |
| **Quest** | 组织主线、支线、每日任务、NPC 对话、前置流程与 L 键成就进度。 |
| **Security** | 在启动期执行插件审查、背包快照与安全审计。 |

## 质量与实机基线

下表的测试与验收数字为 **2026-12-11 最新构建/清单**；正式服运行证据沿用最近一次已验证快照。

| 维度 | 当前值 |
|:--|:--|
| **运行环境** | Paper 26.3 / Java 25 |
| **源码模块** | **17** 个：1 个 Core + 16 个增补 |
| **正式服快照** | 共 **32** 个插件（2 Paper + 30 Bukkit）；CustomRPG **17/17 已部署并加载**（1 Core + 16 增补） |
| **测试** | **353** 个测试套件 / **2781** 个用例 / **0** 失败 / **0** 错误 / **6** 跳过 |
| **验收** | **144 项 / 21 个分组**；可自测 **50** 项，需玩家测试 **94** 项；Prestige 新增 8 项保持待验 |
| **启动** | 2026-12-11 17:15:59 `Done (22.159s)` |
| **负载** | TPS `20.1/20.1/20.1`（2026-12-11 17:16 终检） |
| **依赖** | 32 个插件，缺失硬依赖 **0**；5 个可选 softdepend 不阻塞启动 |
| **审计** | `/crpg admin check`：7 个上报方、0 条 |
| **安全扫描** | `BLOCK 0 / WARN 3` |
| **日志** | 无 `ERROR` / `SEVERE` / `Exception`；Shop 黑市配置校验通过并启动 3 个商店 |

> 测试通过不等于玩家端操作已验收；需要通过客户端、双人交互或视觉判断的项目仍按玩家验收处理。

## 验收台

当前清单包含 **144 项 / 21 个分组**，其中可自测 **50** 项，需玩家测试 **94** 项。Prestige 新增的 8 项保持待验；历史正式服证据不作为其通过依据。验收页支持筛选、逐项勾选、浏览器本地保存、导出 JSON、导出 Markdown 与复制摘要。

- 打开[交互验收台](docs/acceptance.html)；仓库公开后可直接在线打开，也可检出或下载后离线使用。
- 查看[进度 JSON](https://github.com/oMoSiKa/customrpg/blob/main/docs/acceptance-progress.json)。

> **数据边界：** 验收页只使用当前浏览器的 `localStorage` 保存勾选状态，不需要也不会保存 GitHub 令牌。GitHub 仅同步脱敏文档与验收状态。

`docs-check` 会在每次文档变更时校验验收数字、页面脚本语法与文档仓库边界。

## 文档索引

| 文档 | 用途 |
|:--|:--|
| [Wiki](https://github.com/oMoSiKa/customrpg/wiki) | 安装、命令、权限、逐插件配置与运维手册。 |
| [CHANGELOG](https://github.com/oMoSiKa/customrpg/blob/main/CHANGELOG.md) | 按时间查看功能、修复与验证变化。 |
| [CURRENT_STATE](https://github.com/oMoSiKa/customrpg/blob/main/docs/CURRENT_STATE.md) | 最近一次正式环境运行快照；最新构建与验收数字以本页和 Wiki 为准。 |
| [PROJECT_MAP](https://github.com/oMoSiKa/customrpg/blob/main/docs/PROJECT_MAP.md) | 系统分层、模块职责与数据流。 |
| [COMMANDS_AND_PERMISSIONS](https://github.com/oMoSiKa/customrpg/blob/main/docs/COMMANDS_AND_PERMISSIONS.md) | 命令、权限与配置入口。 |
| [acceptance](https://github.com/oMoSiKa/customrpg/blob/main/docs/acceptance.html) | 144 项交互验收与进度导出。 |

## 交付边界

- 这是**公开、文档与 Wiki 专用**仓库，只同步脱敏文档、验收页/JSON 与文档图片。
- 仓库**不包含**源码、插件 jar、第三方二进制、数据库转储、日志或任何凭据。
- 玩法手册、命令、权限与逐插件配置以 Wiki 为主入口。
- 不提供插件、源码或 Release 二进制下载入口。
- 漏洞与敏感信息处理方式见 [SECURITY](https://github.com/oMoSiKa/customrpg/blob/main/SECURITY.md)。

<p align="center"><sub>CustomRPG · 公开文档与 Wiki · 2026-12</sub></p>
