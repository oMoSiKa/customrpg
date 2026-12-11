<p align="center">
  <img src="docs/assets/banner.svg" alt="CustomRPG — 单一 Core 与 14 个可插拔玩法增补" width="100%">
</p>

<h1 align="center">CustomRPG</h1>

<p align="center"><strong>把 RPG 的深度，藏进每一次自然操作。</strong></p>

<p align="center">Paper 26.3 RPG · 1 个权威 Core · 14 个可插拔玩法增补</p>

<p align="center">
  <img alt="Paper 26.3" src="https://img.shields.io/badge/Paper-26.3-1f6feb?logo=papermc&logoColor=white">
  <img alt="Java 25" src="https://img.shields.io/badge/Java-25-orange?logo=openjdk&logoColor=white">
  <img alt="2745 tests" src="https://img.shields.io/badge/Tests-2745%20cases%20%C2%B7%200%20failed-16a34a">
  <img alt="136 acceptance checks" src="https://img.shields.io/badge/Acceptance-136%20checks-0ea5e9">
  <a href="https://github.com/oMoSiKa/customrpg/wiki"><img alt="CustomRPG Wiki" src="https://img.shields.io/badge/Wiki-完整文档-2ea44f?logo=github"></a>
  <img alt="private docs" src="https://img.shields.io/badge/Delivery-private%20docs-8957e5">
</p>

<p align="center">
  <strong><a href="https://github.com/oMoSiKa/customrpg/wiki">📖 打开 CustomRPG Wiki：安装、命令、权限与配置 →</a></strong>
</p>

<p align="center">
  <strong><a href="docs/acceptance.html">打开 136 项交互验收台 →</a></strong>
  &nbsp;·&nbsp;
  <a href="docs/CURRENT_STATE.md">查看当前运行状态</a>
  &nbsp;·&nbsp;
  <a href="docs/PROJECT_MAP.md">浏览功能模块树</a>
</p>

<p align="center">
  <kbd>Paper 26.3</kbd>
  <kbd>Java 25</kbd>
  <kbd>15 个 CustomRPG 插件</kbd>
  <kbd>2745 用例</kbd>
  <kbd>136 项验收</kbd>
  <kbd>私有文档交付</kbd>
</p>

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
| **战斗与装备** | 上线 **8 种武器右键技能**与**宝石打孔**；管理员发放支持在线背包、离线或满包进入核心待领取箱；圣盾壁垒战锤已投递到 `oMoSiKa` 的待领取箱。 |
| **制作与仓储** | **站台 GUI**承接制作与委托；仓库支持**背包直存**与 **9 个快捷槽**。 |
| **任务与成就** | **Quest 任务工坊**组织主线、支线与每日内容；**L 键成就页**集中展示长期进度。 |
| **经济与交易** | 市场加入**收购单、排序与筛选**；商店支持**一键结算**；交易提供**免打扰**与**收据**。 |
| **交付与验证** | **交互验收台**支持实机勾选与导出；**FPP 全中文**已加载；29 个插件 **0 个缺失硬依赖**；**数据库与运维入口凭据轮换**已完成。 |

## 验收台预览

<p align="center">
  <a href="docs/acceptance.html">
    <img src="docs/assets/acceptance-preview.png" alt="CustomRPG 交互验收台：136 项、20 个模块、46 项可自测、90 项玩家测试" width="100%">
  </a>
</p>

## 模块地图

CustomRPG 由 **1 个 Core + 14 个可插拔增补**组成。正式服共加载 29 个插件，下面是 CustomRPG 自身的能力分工。

| 模块 | 一句话职责 |
|:--|:--|
| **Core** | 单一权威底座，负责属性、等级、生命、战斗、物品、套装、修理、结算、审计与跨模块对接。 |
| **Actions** | 提供动作、连招与命中几何，并由武器模板配置驱动。 |
| **Craft** | 承接制作、升阶、镶嵌、打孔、5 合 1、分解、火候站台与站台委托。 |
| **Dungeon** | 管理副本流程、计时与战报。 |
| **Economy** | 处理转账、排行、管理员经济操作与 Vault 桥接。 |
| **HUD** | 提供完整/精简角色面板、血条缩放、飘字与钱包通道。 |
| **Lottery** | 管理抽奖入口、权重配置与保底规则。 |
| **Market** | 承载交易行、一口价、拍卖与交付。 |
| **Quest** | 组织主线、支线、每日任务、NPC 对话、前置流程与 L 键成就进度。 |
| **Redeem** | 管理兑换码、批次与核销。 |
| **Sanity** | 处理理智、检定与美德。 |
| **Security** | 在启动期执行审查、背包快照与安全审计。 |
| **Shop** | 提供商店总览、分档购买、点券商城与 NPC 商店。 |
| **Storage** | 提供 36 格主仓、9 个快捷槽、垃圾箱、待领取箱与背包直存。 |
| **Trade** | 承载面对面交易、快捷请求、免打扰、收据、税与退款。 |

## 质量与实机基线

| 维度 | 2026-12-10 基线 |
|:--|:--|
| **运行环境** | Paper 26.3 / Java 25 |
| **测试** | **347** 个测试套件 / **2745** 个用例 / **0** 失败 / **0** 错误 / **6** 跳过 |
| **插件规模** | 正式服共 **29** 个插件；CustomRPG 为 **1 Core + 14 增补** |
| **启动** | 2026-12-10 12:57:02 `Done (19.943s)` |
| **负载** | TPS `20.0/20.0/20.0` |
| **稳定窗** | 启动后 **10 分 26 秒**：单 Java 实例、单守护进程、无重复拉起 |
| **依赖** | 29 个插件，缺失硬依赖 **0**；5 个可选 softdepend 不阻塞启动，均有替代或单服不适用 |
| **审计** | `/crpg admin check`：7 个上报方、0 条 |
| **安全扫描** | `BLOCK 0 / WARN 3` |
| **日志** | 启动日志无 `ERROR` / `SEVERE` / `Exception` |

## 验收台

本阶段共有 **136 项 / 20 个模块**的实机验收：可测试 **46** 项，需玩家测试 **90** 项。验收页支持筛选、逐项勾选、浏览器本地保存、导出 JSON、导出 Markdown 与复制摘要。

- 打开[交互验收台](docs/acceptance.html)；私有仓库场景下检出或下载文档后，直接用浏览器打开即可离线使用。
- 查看[进度 JSON](https://github.com/oMoSiKa/customrpg/blob/main/docs/acceptance-progress.json)。

> **数据边界：** 验收页只使用当前浏览器的 `localStorage` 保存勾选状态，不需要也不会保存 GitHub 令牌。GitHub 仅同步脱敏文档与验收状态。

`docs-check` 会在每次文档变更时校验验收数字、页面脚本语法与文档仓库边界。

## 文档索引

| 文档 | 用途 |
|:--|:--|
| [CHANGELOG](https://github.com/oMoSiKa/customrpg/blob/main/CHANGELOG.md) | 按时间查看功能、修复与验证变化。 |
| [CURRENT_STATE](https://github.com/oMoSiKa/customrpg/blob/main/docs/CURRENT_STATE.md) | 当前运行、测试与验收基线。 |
| [PROJECT_MAP](https://github.com/oMoSiKa/customrpg/blob/main/docs/PROJECT_MAP.md) | 系统分层、模块职责与数据流。 |
| [COMMANDS_AND_PERMISSIONS](https://github.com/oMoSiKa/customrpg/blob/main/docs/COMMANDS_AND_PERMISSIONS.md) | 命令、权限与配置入口。 |
| [acceptance](https://github.com/oMoSiKa/customrpg/blob/main/docs/acceptance.html) | 136 项交互验收与进度导出。 |

## 交付边界

- 这是**私有、文档专用**仓库，只交付脱敏文档、验收页/JSON 与文档图片。
- 仓库**不包含**源码、插件 jar、第三方二进制、数据库转储、日志或任何凭据。
- 旧的源码仓库已归档为只读，不再作为发布入口或文档入口。
- 不再区分测试服/正式服；全部验证只在正式环境完成。
- 不提供插件、源码或 Release 二进制下载入口。
- 漏洞与敏感信息处理方式见 [SECURITY](https://github.com/oMoSiKa/customrpg/blob/main/SECURITY.md)。

<p align="center"><sub>CustomRPG · 私有文档交付 · 2026-12</sub></p>
