# 命令与权限

主命令：`/crpg`（别名 `/rpg`）。`/crpg` 无参数等同于 `/crpg help`；`/crpg version` 显示核心版本。
除 Security 外的玩法子命令挂在 `/crpg` 下；Security 使用独立的 `/crpgsecurity`（别名 `/crpgsec`），不挂在 `/crpg` 下。
Talents 同时提供 `/talent`、`/talents`、`/天赋` 简写入口。
本文按**权限分组**列出常用命令树与权限默认值，不写死“全量 N 条”；完整列表以运行时 `/crpg help` 和实际命令注册表为准。

> 权限以命令实际检查和各自 `plugin.yml` 为准。`default` 只是没有 LuckPerms 等权限插件时的回退值；授权时应按表补齐玩家组或用户节点。
> Core 的 `plugin.yml` 仍保留部分旧权限声明，但本文玩家表以当前命令实际使用的节点为准。

## 权限分组导航

| 分组 | 主要权限 | 命令范围 |
|---|---|---|
| 基础入口 | `customrpg.use` | `/crpg`、`menu`、`hud`、`stats`、`claim`、`claimbox`、经济查询 |
| 等级 | `customrpg.level` | `/crpg level` |
| 武器天赋 | `customrpg.talents.use` | `/crpg talent`、`/talent`；管理报告另需 `customrpg.talents.admin` |
| 制作与装备 | `customrpg.craft` | `craft`、`ascend`、`gem`、`salvage`、`forge`、`alchemy`、`commission` |
| 仓库 | `customrpg.storage` | `storage` |
| 商店 | `customrpg.shop.use` | `shop` |
| 交易 | `customrpg.trade*` | `trade` |
| 交易行 | `customrpg.market*` | `market` |
| 副本与组队 | `customrpg.dungeon` | `dungeon`、`party` |
| 任务 | `customrpg.quest` | `quest` |
| 头衔与成就 | `customrpg.prestige` | `prestige`、`titles`、`achievements`、`ranks` |
| 抽奖 / 兑换 | `customrpg.lottery.use`、`customrpg.redeem` | `lottery`、`redeem` |
| 修理 | `customrpg.repair` | `/crpg repair` |
| 管理 | `customrpg.admin*` 等 | `admin`、`station` |
| 安全 | `customrpg.security.*` | `/crpgsecurity` |

## 玩家命令（按主权限分组）

### Core 与角色（`customrpg.use`）

| 命令 | 说明 | 权限 |
|---|---|---|
| `/crpg`、`/crpg help` | 显示动态帮助；未注册或无权访问的子命令不会出现在帮助中 | 无（任何发送者） |
| `/crpg version` | 显示 Core 版本 | 无 |
| `/crpg menu` | 打开 54 格 RPG 冒险总菜单：理智美德、经济钱包、副本组队、交易选人与管理员工具 | `customrpg.use` |
| `/crpg menu clock` | 补领可右键呼出总菜单的 RPG 菜单时钟；`give` / `get` 为兼容别名 | `customrpg.use` |
| `/crpg hud` | 展开/收起右侧角色 HUD；开关与模式按玩家保存 | `customrpg.use` |
| `/crpg hud on\|off` | 显式展开或收起 HUD | `customrpg.use` |
| `/crpg hud mode [full\|compact]` | 切换完整/精简模式；不带参数时在两种模式间切换 | `customrpg.use` |
| `/crpg hud full`、`/crpg hud compact` | 直接切换到指定模式并展开 | `customrpg.use` |
| `/crpg hud status` | 查看开关、当前模式与实际渲染渠道 | `customrpg.use` |
| `/crpg stats` | 打开 54 格属性面板：左侧基础值、右侧装备后总值 | `customrpg.use` |
| `/crpg claimbox` | 打开 Core 公共待领取箱（交易行、抽奖、发放等失败的统一收货入口） | `customrpg.use` |
| `/crpg claim [all]` | 打开仓库模块的待领取界面；`all` 一键领取全部可领取项 | `customrpg.use` |
| `/crpg sanity virtue [DAMAGE\|HEAL\|SHIELD]` | 查看或设置战前美德预设；只能脱战时修改 | `customrpg.use` |

### 等级（`customrpg.level`）

| 命令 | 说明 | 权限 |
|---|---|---|
| `/crpg level` | 查看等级、经验、可用阶、下一阶门槛与缺少条件 | `customrpg.level` |
| `/crpg level up` | 满足条件且突破模式为 `CONFIRM` 时手动升阶 | `customrpg.level` |

### 武器天赋（`customrpg.talents.use`）

| 命令 | 说明 | 权限 |
|---|---|---|
| `/crpg talent [类别]` | 打开五类武器天赋总览；指定类别时直接打开对应树 | `customrpg.talents.use` |
| `/talent [类别]`、`/talents [类别]`、`/天赋 [类别]` | 同一功能的简写入口 | `customrpg.talents.use` |

类别可用单手剑、双手剑、双手锤、大镰、匕首，或 `one_hand_sword / greatsword / warhammer / scythe / dagger`。每阶 3 点、五类武器共池；普通 9 阶为 27 点，权威十阶成就接入后自动为 30 点。每树 15 点，前置节点需点满 3/3，伤害与续航路线互斥。

学习需脱战；菜单“重新分配天赋”须在确认页再次确认，会重置全部五类武器。存盘成功后才生效。降阶保留原选择并暂停不合法部分，升回阶级后复原；有暂停选择时须恢复阶级或洗点后继续学习。

### 头衔与成就（`customrpg.prestige`）

| 命令 | 说明 | 权限 |
|---|---|---|
| `/crpg prestige` | 打开佩戴管理总览；RPG 总菜单提供同一入口 | `customrpg.prestige` |
| `/crpg prestige titles` | 打开头衔图鉴，选择 1 个主头衔或 2 个副头衔槽 | `customrpg.prestige` |
| `/crpg prestige achievements` | 打开零散成就图鉴，选择 9 个佩戴槽；佩戴后提供属性 | `customrpg.prestige` |
| `/crpg prestige ranks` | 打开十阶成就页，按顺序解锁并达到对应角色阶级 | `customrpg.prestige` |

主头衔显示在聊天与玩家列表，两个副头衔仅提供属性。九个零散成就槽与十阶成就相互独立，阶级成就不占佩戴槽；同一头衔或成就不能重复占槽。菜单左键选择佩戴、右键卸下，解锁与佩戴记录跨重登、重启保存。

解锁条件由 `CustomRPG-Prestige/prestige.yml` 定义，支持等级（`LEVEL`）、击杀（`KILLS`）、真实伤害（`DAMAGE`）、任务完成（`QUEST`）与管理员授予（`MANUAL`）；每 5 秒自动检查已满足的非手动条件，也可点击图鉴尝试解锁。Prestige 接管阶级时，`/crpg level up` 提示到十阶成就页解锁。

### 修理（`customrpg.repair`）

| 命令 | 说明 | 权限 |
|---|---|---|
| `/crpg repair` | 打开自己的武器修理界面；修理 NPC 与铁匠台走同一套修理服务 | `customrpg.repair` |

### 经济（`customrpg.use` / `customrpg.pay.gold` / `customrpg.trade.points`）

| 命令 | 说明 | 权限 |
|---|---|---|
| `/crpg money balance` | 查询自己的金币余额 | `customrpg.use` |
| `/crpg money ledger [页码]` | 查询自己的金币流水 | `customrpg.use` |
| `/crpg money pay <玩家> <金额>` | 金币转账 | `customrpg.pay.gold` |
| `/crpg money top [页码]` | 金币余额排行 | `customrpg.use` |
| `/crpg token balance` | 查询自己的点券余额 | `customrpg.use` |
| `/crpg token ledger [页码]` | 查询自己的点券流水 | `customrpg.use` |
| `/crpg token pay <玩家> <金额>` | 点券转账；付款方与收款方都必须有点券交易权限 | `customrpg.use` + 双方 `customrpg.trade.points` |
| `/crpg token top [页码]` | 点券余额排行 | `customrpg.use` |

> 旧的 `/crpg pay`、`/crpg ledger`、`/crpg top` 仍保留可执行兼容，但 `isVisibleTo=false`，不会出现在帮助和一级 Tab 提示中。新攻略应使用 `money` / `token` 分组。

> 余额与流水必须带 `balance` / `ledger` 子命令：金币使用 `money` 分组，点券使用 `token` 分组；不要使用不带子命令的简写。

### 制作与火候站台（`customrpg.craft`）

| 命令 | 说明 | 权限 |
|---|---|---|
| `/crpg craft`、`/crpg craft menu` | 打开制作主界面 | `customrpg.craft` |
| `/crpg ascend` | 打开升阶界面 | `customrpg.craft` |
| `/crpg gem` | 打开宝石镶嵌/拆卸界面 | `customrpg.craft` |
| `/crpg craft punch` | 为手持装备打通下一个宝石孔（受最大孔位与费用/材料限制） | `customrpg.craft` |
| `/crpg craft synth` | 打开宝石 5 合 1 合成界面：5 颗同阶同系必升同系高一阶，混搭随机高一阶 | `customrpg.craft` |
| `/crpg salvage` | 打开分解界面 | `customrpg.craft` |
| `/crpg forge` | 打开附近已放置的锻造站台；放置者本人进入直接炼制，其他玩家进入站台委托 | `customrpg.craft` |
| `/crpg alchemy` | 打开附近已放置的炼药站台；放置者本人进入直接炼制，其他玩家进入站台委托 | `customrpg.craft` |
| `/crpg craft claim` | 领取制作系统待发放的产物 | `customrpg.craft` |
| `/crpg craft recipes` | 查看配方列表 | `customrpg.craft` |
| `/crpg craft preview <配方>` | 预览材料、成功率和产物，不实际炼制 | `customrpg.craft` |
| `/crpg commission list` | 查看可接的升阶委托 | `customrpg.craft.commission.list` |
| `/crpg commission mine` | 查看我提交或接下的委托 | `customrpg.craft.commission.mine` |
| `/crpg commission create <手续费>` | 提交升阶委托；`submit` 是兼容别名，手续费可为 0 | `customrpg.craft.commission.create` |
| `/crpg commission accept <单号>` | 接受委托 | `customrpg.craft.commission.accept` |
| `/crpg commission deliver <单号>` | 交付已完成委托；`complete` 是兼容别名 | `customrpg.craft.commission.deliver` |
| `/crpg commission cancel <单号>` | 取消委托并退料 | `customrpg.craft.commission.cancel` |
| `/crpg commission info <单号>` | 查看单张委托详情 | `customrpg.craft.commission.info` |
| `/crpg craft commission ...` | 与 `/crpg commission ...` 等价的旧兼容入口 | 对应 `customrpg.craft.commission.*` |

> `/crpg forge` / `/crpg alchemy` 在附近没有对应站台时会被拒绝；只有管理员持有 `customrpg.craft.station.remote` 时才能远程打开界面。
> 站台委托与上面的升阶委托是两套独立机制：站台委托绑定具体投影站台，订单由 Craft 模块持久化，权限沿用 `customrpg.craft`。

> 控火失败边界：稳定度归零会爆炉；普通炼制（包括爆炉、倒计时结束、主动放弃）不退已投入材料。只有站台委托会按订单状态退回尚未消耗的托管材料。

### 仓库（`customrpg.storage`）

| 命令 | 说明 | 权限 |
|---|---|---|
| `/crpg storage` | 打开个人仓库主界面 | `customrpg.storage` |
| `/crpg storage bags` | 打开背包槽界面 | `customrpg.storage` |
| `/crpg storage claim` | 打开仓库自己的待领取界面 | `customrpg.storage` |

### 商店（`customrpg.shop.use`）

| 命令 | 说明 | 权限 |
|---|---|---|
| `/crpg shop` | 玩家打开商店总览；控制台等同 `list` | `customrpg.shop.use` |
| `/crpg shop menu`、`/crpg shop hub` | 玩家打开商店总览 | `customrpg.shop.use` |
| `/crpg shop list` | 列出当前已配置的商店 | `customrpg.shop.use` |
| `/crpg shop open <商店id>` | 打开指定商店界面 | `customrpg.shop.use` |
| `/crpg shop buy <商店id> <物品模板> [件数]` | 直接购买；与界面使用同一条服务链路 | `customrpg.shop.use` |
| `/crpg shop sell <商店id> <收购标签> [件数]` | 向 NPC 商店出售物品 | `customrpg.shop.use` |
| `/crpg shop wallet <商店id>` | 查看 NPC 钱包、额度和收购需求剩余量 | `customrpg.shop.use` |

### 交易（`customrpg.trade` / `customrpg.trade.accept` / `customrpg.trade.cancel`）

| 命令 | 说明 | 权限 |
|---|---|---|
| `/crpg trade <玩家>` | 发起面对面交易；若对方已向你发起请求，则直接接受 | `customrpg.trade` |
| `/crpg trade accept [玩家]`、`/crpg trade deny [玩家]` | 接受或拒绝交易请求；省略玩家名时处理当前待处理请求 | `customrpg.trade.accept` |
| `/crpg trade cancel` | 取消自己当前交易 | `customrpg.trade.cancel` |
| `/crpg trade toggle` | 开/关交易免打扰；开启后自动屏蔽其他玩家的交易请求（仅内存，退出登录清除） | `customrpg.trade` |
| `/crpg trade gold <金额>`、`/crpg trade points <金额>` | 设置自己出的金币或点券；点券仍需 `customrpg.trade.points` | `customrpg.trade` + 点券时 `customrpg.trade.points` |
| `/crpg trade info`、`/crpg trade test` | 查看当前交易摘要；与假人演练完整流程 | `customrpg.trade` |

### 交易行（`customrpg.market` / `customrpg.market.sell`）

| 命令 | 说明 | 权限 |
|---|---|---|
| `/crpg market`、`/crpg market browse [类别]` | 打开交易行；`open` 是 `browse` 的兼容别名 | `customrpg.market` |
| `/crpg market rpg [类别]` | 只看 RPG 物品 | `customrpg.market` |
| `/crpg market vanilla [类别]` | 只看原版物品 | `customrpg.market` |
| `/crpg market slot <主手\|副手\|头部\|胸部\|腿部\|脚部> [类别]` | 按装备槽筛选 RPG 物品 | `customrpg.market` |
| `/crpg market twohanded [类别]` | 筛选双手武器 | `customrpg.market` |
| `/crpg market search <关键词>` | 按名称搜索挂单 | `customrpg.market` |
| `/crpg market sell [整单总价] [天数 1-7] [gold\|points]` | 手持物品一口价上架；不带参数时弹出表单 | `customrpg.market` + `customrpg.market.sell`；点券结算还需 `customrpg.market.currency.points` |
| `/crpg market auction <起拍价> <天数 1-7> [一口价]` | 拍卖上架；无参数时弹出表单 | `customrpg.market` + `customrpg.market.sell` |
| `/crpg market order <单价> <数量> <天数> [gold\|points]` | 用手持物品作样品发布收购单；无参数时弹出表单 | `customrpg.market` + `customrpg.market.sell`；点券结算还需 `customrpg.market.currency.points` |
| `/crpg market order vanilla <物品编号> <单价> <数量> <天数> [gold\|points]` | 指定原版物品发布收购单 | 同上 |
| `/crpg market order rpg <模板编号> <单价> <数量> <天数> [gold\|points]` | 指定 RPG 模板发布收购单 | 同上 |
| `/crpg market supply <编号> <数量>` | 向收购单供货；先把手持货物准备好 | `customrpg.market`；点券收购单还需 `customrpg.market.currency.points` |
| `/crpg market mine` | 打开我的挂单 | `customrpg.market` |
| `/crpg market cancel <编号>` | 取消自己的挂单 | `customrpg.market` |
| `/crpg market bid <编号> [金额]` | 拍卖出价；只给编号时弹出出价表单 | `customrpg.market`；点券拍卖还需 `customrpg.market.currency.points` |
| `/crpg market bids` | 查看我的进行中出价；`mybids` 是兼容别名 | `customrpg.market` |
| `/crpg market info` | 查看交易行运维诊断摘要 | `customrpg.market` + `customrpg.admin.market` |

> 商城统一使用 `/crpg shop ...`；抽奖统一使用 `/crpg lottery ...`。

### 副本与组队（`customrpg.dungeon`）

| 命令 | 说明 | 权限 |
|---|---|---|
| `/crpg dungeon`、`/crpg dungeon list` | 列出副本与当前状态 | `customrpg.dungeon` |
| `/crpg dungeon info <id>` | 查看进入条件、层数、奖励和历史最佳 | `customrpg.dungeon` |
| `/crpg dungeon enter <id> [队友…]` | 进入副本；不带队友名时使用 `/crpg party` 的队伍 | `customrpg.dungeon` |
| `/crpg dungeon start` | 队长开始计时 | `customrpg.dungeon` |
| `/crpg dungeon leave` | 离开当前副本 | `customrpg.dungeon` |
| `/crpg dungeon report [runId\|副本id]` | 查看战报；`runId` 输出完整表格 | `customrpg.dungeon` |
| `/crpg dungeon queue <id>` | 加入副本队列 | `customrpg.dungeon` |
| `/crpg party create [副本id]` | 创建队伍；默认上限 8 人，带副本 id 时按副本上限收紧 | `customrpg.dungeon` |
| `/crpg party invite <玩家>` | 邀请玩家，仅队长可执行 | `customrpg.dungeon` |
| `/crpg party accept` | 接受组队邀请 | `customrpg.dungeon` |
| `/crpg party leave` | 离开队伍 | `customrpg.dungeon` |
| `/crpg party list` | 查看当前队伍 | `customrpg.dungeon` |

> `/crpg party` 无参数等同 `list`。组队没有手动转交队长的子命令，也不存在职业限制；队长离线满 5 分钟后，系统会自动把队长转交给最早加入的队员。队长主动离队时也按最早加入顺序转交。

### 任务（`customrpg.quest`）

| 命令 | 说明 | 权限 |
|---|---|---|
| `/crpg quest`、`/crpg quest list` | 打开任务总览，顶部可切换全部 / 主线 / 支线 / 每日 | `customrpg.quest` |
| `/crpg quest accept <任务id>` | 接取任务 | `customrpg.quest` |
| `/crpg quest abandon <任务id>` | 放弃任务 | `customrpg.quest` |
| `/crpg quest progress [任务id]` | 查看一个或全部已接任务的进度 | `customrpg.quest` |

任务页还提供：右击 MythicMobs NPC 打开接取/交付菜单；任务详情按 `start-npc` / `end-npc`
显示 NPC 位置；底部“刷新 L 键成就页”重新同步主线/支线成就树。任务 NPC 注册表与任务定义
由 Quest 模块配置管理。

### 抽奖与兑换（`customrpg.lottery.use` / `customrpg.redeem`）

| 命令 | 说明 | 权限 |
|---|---|---|
| `/crpg lottery` | 打开奖池列表 | `customrpg.lottery.use` |
| `/crpg lottery info <奖池id>` | 查看概率、每日限额和保底进度 | `customrpg.lottery.use` |
| `/crpg lottery draw <奖池id> [抽数]` | 直接抽取；默认按奖池的 `draws-per-use` | `customrpg.lottery.use` |
| `/crpg redeem <兑换码>` | 核销兑换码 | `customrpg.redeem` |

## 管理员命令（按管理权限分组）

### Core、HUD 与运维（`customrpg.admin` 等）

| 命令 | 说明 | 权限 |
|---|---|---|
| `/crpg admin reload` | 异步热重载配置 | `customrpg.admin.reload` |
| `/crpg admin check [source] [页码]` | 汇总各插件上报的待办；只读 | `customrpg.admin` |
| `/crpg admin check retry <source> <id>` | 请求对应上报方重试单条待办 | `customrpg.admin` |
| `/crpg admin item give <玩家> <模板id> [数量 1-64]` | 发放 RPG 物品；在线优先背包，离线或背包满时进入核心待领取箱 | `customrpg.admin.item` |
| `/crpg admin item list [关键字] [页码]` | 列出当前加载的物品模板 | `customrpg.admin.item` |
| `/crpg admin item probe <模板id>` | 在内存中造物并检查原版属性修饰、附魔与 Lore | `customrpg.admin.item` |
| `/crpg admin stats <玩家> [cached]` | 查看玩家最终属性；不带 `cached` 时强制重算 | `customrpg.admin.item` |
| `/crpg admin eco give\|take\|set <玩家> <gold\|points> <数额>` | 调整金币或点券；每笔写审计 | `customrpg.admin.eco` |
| `/crpg admin eco show <玩家> <gold\|points>` | 查询余额并写查询审计 | `customrpg.admin.eco` |
| `/crpg admin redeem generate <gold\|points> <金额> <数量> [有效天数] [备注]` | 生成兑换码批次并导出明文 | `customrpg.admin.redeem` |
| `/crpg admin redeem list` | 列出最近兑换码批次 | `customrpg.admin.redeem` |
| `/crpg admin redeem status <完整码\|哈希前缀>` | 查询兑换码状态、批次与使用情况 | `customrpg.admin.redeem` |
| `/crpg admin debug damage <在线攻击者> [在线目标名或UUID\|last]` | 查看最近结算或做指定目标预览 | `customrpg.admin.debug` |
| `/crpg admin sanity set <玩家> <数值>` | 设置理智值 | `customrpg.admin.vital` |
| `/crpg admin sanity add <玩家> <增减值>` | 只调整理智，不触发崩溃状态 | `customrpg.admin.vital` |
| `/crpg admin level set <玩家> <等级> [当前等级内经验]` | 设置等级，可选设置当前等级内经验 | `customrpg.admin.level` |
| `/crpg admin level add <玩家> <增减值>` | 增减等级 | `customrpg.admin.level` |
| `/crpg admin level explain [实体类型\|玩家名]` | 解释击杀经验或查看玩家等级/阶进度；玩家不传参数时读取准星或附近生物 | `customrpg.admin.level` |
| `/crpg admin expboost start <倍率 1.0-10.0> <分钟 1-1440> [KILL\|QUEST\|DUNGEON\|ITEM\|ALL]` | 开启限时经验倍率 | `customrpg.admin` |
| `/crpg admin expboost list` | 查看生效中的经验倍率 | `customrpg.admin` |
| `/crpg admin expboost stop <id\|ALL>` | 结束指定或全部经验倍率；`ALL` 会清空持久化文件 | `customrpg.admin` |
| `/crpg admin audit [页码] [--actor <uuid\|玩家名>] [--action <动作>]` | 查询管理员审计 | `customrpg.admin.audit` |

> `/crpg admin check` 当前汇总 7 个上报方：craft、dungeon、lottery、market、redeem、shop、trade。正式环境基线为 7 个上报方、0 条待办。

### 模块管理（按模块权限）

| 命令 | 说明 | 权限 |
|---|---|---|
| `/crpg hud inspect <在线玩家>` | 诊断 HUD | `customrpg.admin` |
| `/crpg hud set <在线玩家> <on\|off>` | 显式设置 HUD 开关 | `customrpg.admin` |
| `/crpg commission admin list [状态]` | 管理员查看升阶委托；状态可用 `OPEN` / `ACCEPTED` / `COMPLETED` / `CANCELLED` / `EXPIRED` / `all` | `customrpg.admin` |
| `/crpg commission admin info <单号>` | 查看委托、费用与结算详情 | `customrpg.admin` |
| `/crpg commission admin cancel <单号> [原因]` | 强制取消并退回可退物品 | `customrpg.admin` |
| `/crpg admin dungeon reload` | 重载副本定义 | `customrpg.admin.dungeon`（兼容 `customrpg.dungeon.admin`） |
| `/crpg admin dungeon list` | 列出进行中的副本实例 | `customrpg.admin.dungeon`（兼容 `customrpg.dungeon.admin`） |
| `/crpg admin dungeon end <runId>` | 强制结束一局副本 | `customrpg.admin.dungeon`（兼容 `customrpg.dungeon.admin`） |
| `/crpg admin market pending`、`list` | 列出成交后尚未收尾的挂单 | `customrpg.admin`（Market 另声明 `customrpg.admin.market`，默认 op） |
| `/crpg admin market settle <挂单id>` | 手动重跑成交对账，幂等 | `customrpg.admin`（同上） |
| `/crpg admin market void <挂单id> [原因]` | 作废成交单；仅限卖家未入账且物品未交付 | `customrpg.admin`（同上） |
| `/crpg admin market cancel <挂单id> [原因]` | 管理员强制下架 | `customrpg.admin`（同上） |
| `/crpg admin shop reload` | 重读商店配置 | `customrpg.shop.admin` |
| `/crpg admin shop stock <商店id> <物品模板> <数量>` | 手工补货；正数增加、负数扣减 | `customrpg.shop.admin` |
| `/crpg admin quest reload` | 重载任务定义；非法配置保留旧表 | `customrpg.admin.quest` |
| `/crpg admin prestige reload` | 重载头衔、成就与条件定义；非法配置保留旧表 | `customrpg.admin.prestige` |
| `/crpg talent balance` | 异步生成随插件发布的 30 秒平衡模型报告，保存为 `CustomRPG-Talents/balance-report.json`；控制台也可执行，模型结果与假人实测分别核验 | `customrpg.talents.use` + `customrpg.talents.admin` |
| `/crpg admin prestige grant <在线玩家> <id>` | 授予指定头衔或成就；阶级仍按连续已解锁成就判定 | `customrpg.admin.prestige` |
| `/crpg admin prestige revoke <在线玩家> <id>` | 撤销解锁，清理对应佩戴槽并刷新属性与阶级 | `customrpg.admin.prestige` |
| `/crpg admin lottery reload` | 重读奖池配置 | `customrpg.lottery.admin` |
| `/crpg station place <alchemy\|forge>` | 看向 6 格内方块表面，在视线命中的相邻空气位置放置投影站台 | `customrpg.craft.station.place` |
| `/crpg station remove [id\|here]` | 按 ID 或看向的站台（`here`）移除 | `customrpg.craft.station.remove` |
| `/crpg station list` | 列出投影站台 | `customrpg.craft.station.list` |
| `/crpg station info [id\|here]` | 查看站台详情 | `customrpg.craft.station.info` |
| `/crpg station rebuild` | 重建已加载区块中丢失的投影实体 | `customrpg.craft.station.rebuild` |

> 站台命令统一走 `/crpg station ...`。站台总节点为 `customrpg.craft.station`，每个动作另有独立节点，默认都是 `op`。
> `/crpg admin market` 的命令类当前实际返回 `customrpg.admin`；Market 的 `plugin.yml` 另声明了 `customrpg.admin.market`（默认 op），但仅授予后者不会绕过命令层的 `customrpg.admin` 判定。

## 独立命令：Security

Security 是独立插件，不依赖 Core，使用独立命令；它不挂在 `/crpg` 下。

| 命令 | 说明 | 权限 |
|---|---|---|
| `/crpgsecurity status`、`/crpgsec status` | 查看启动扫描摘要、命中项、隔离列表与运行时快照状态；无参数时也走 `status` | `customrpg.security.admin` |
| `/crpgsecurity rescan`、`/crpgsec rescan` | 重新扫描已安装插件；只更新报告，不自动隔离已启用插件 | `customrpg.security.rescan` |
| `/crpgsecurity snapshot on\|off`、`/crpgsec snapshot on\|off` | 开关运行时背包快照；关闭会丢弃已捕获基线 | `customrpg.security.snapshot` |

## 权限节点默认值

默认值取自各插件 `plugin.yml`；`op` 表示默认只给服务器 OP，`true` / `false` 是未安装权限插件时的回退值。

### 玩家与玩法

| 权限 | 默认 | 说明 |
|---|---|---|
| `customrpg.use` | true | `/crpg` 个人面板入口、HUD、属性面板、`claim`、`claimbox`、理智美德、经济查询与排行、`token pay` 命令层 |
| `customrpg.level` | true | `/crpg level`、`/crpg level up` |
| `customrpg.craft` | true | `/crpg craft`、`ascend`、`gem`、`punch`、`synth`、`salvage`、`forge`、`alchemy`、`claim`、`recipes`、`preview` |
| `customrpg.craft.commission` | true | `/crpg commission` 总入口 |
| `customrpg.craft.commission.list` | true | `/crpg commission list` |
| `customrpg.craft.commission.mine` | true | `/crpg commission mine` |
| `customrpg.craft.commission.create` | true | `/crpg commission create` |
| `customrpg.craft.commission.accept` | true | `/crpg commission accept` |
| `customrpg.craft.commission.deliver` | true | `/crpg commission deliver` |
| `customrpg.craft.commission.cancel` | true | `/crpg commission cancel` |
| `customrpg.craft.commission.info` | true | `/crpg commission info` |
| `customrpg.storage` | true | `/crpg storage`、`/crpg storage bags`、`/crpg storage claim` |
| `customrpg.storage.vip1` | false | 仓库第 6 号 VIP 权限背包槽（免费解锁，过期后只取不存） |
| `customrpg.storage.vip2` | false | 仓库第 7 号 VIP 权限背包槽（免费解锁，过期后只取不存） |
| `customrpg.shop.use` | true | `/crpg shop` 及其买卖、钱包子命令 |
| `customrpg.trade` | true | `/crpg trade` 的父节点 |
| `customrpg.trade.request` | true | 交易请求子节点；插件已声明 |
| `customrpg.trade.accept` | true | 接受/拒绝交易子节点；插件已声明 |
| `customrpg.trade.cancel` | true | 取消交易子节点；插件已声明 |
| `customrpg.trade.points` | false | 点券转账、面对面交易、交易行点券结算（相关双方均需） |
| `customrpg.market` | true | 浏览、我的挂单、取消、出价、收购单供货等交易行基础入口 |
| `customrpg.market.sell` | true | 交易行一口价、拍卖和收购单上架 |
| `customrpg.market.currency.points` | false | 发布/购买/供货/出价点券挂单 |
| `customrpg.pay.gold` | true | `/crpg money pay` |
| `customrpg.redeem` | true | `/crpg redeem` |
| `customrpg.dungeon` | true | 副本与组队 |
| `customrpg.lottery.use` | true | 抽奖页面、概率查询与抽取 |
| `customrpg.quest` | true | 任务列表、接取、放弃与进度 |
| `customrpg.prestige` | true | 头衔、零散成就与十阶成就菜单及佩戴管理 |
| `customrpg.talents.use` | true | `/crpg talent`、`/talent`、`/talents`、`/天赋` 与天赋学习/全局洗点菜单 |
| `customrpg.repair` | true | `/crpg repair`、修理 NPC、铁匠台 |
| `customrpg.repair.profession` | false | 修理副职折扣及替其他玩家修理 |

### 管理与站台

| 权限 | 默认 | 说明 |
|---|---|---|
| `customrpg.admin` | op | 管理员总节点；`/crpg admin check`、`/crpg admin expboost`、`/crpg hud inspect/set`、`/crpg commission admin`，以及当前 `/crpg admin market` 的实际判定 |
| `customrpg.admin.reload` | op | `/crpg admin reload` |
| `customrpg.admin.item` | op | `/crpg admin item`、`/crpg admin stats` |
| `customrpg.admin.eco` | op | `/crpg admin eco` |
| `customrpg.admin.vital` | op | `/crpg admin sanity set/add` |
| `customrpg.admin.audit` | op | `/crpg admin audit` |
| `customrpg.admin.level` | op | `/crpg admin level set/add/explain` |
| `customrpg.admin.debug` | op | `/crpg admin debug damage` |
| `customrpg.admin.redeem` | op | `/crpg admin redeem generate/list/status` |
| `customrpg.admin.dungeon` | op | `/crpg admin dungeon reload/list/end` |
| `customrpg.dungeon.admin` | op | `customrpg.admin.dungeon` 的等价兼容节点 |
| `customrpg.admin.market` | op | Market 插件声明的管理诊断节点；当前 `/crpg admin market` 还实际检查 `customrpg.admin` |
| `customrpg.shop.admin` | op | `/crpg admin shop reload/stock` |
| `customrpg.lottery.admin` | op | `/crpg admin lottery reload` |
| `customrpg.admin.quest` | op | `/crpg admin quest reload` |
| `customrpg.admin.prestige` | op | `/crpg admin prestige reload/grant/revoke` |
| `customrpg.talents.admin` | op | `/crpg talent balance`；`/crpg talent` 父入口仍需 `customrpg.talents.use` |
| `customrpg.craft.station` | op | `/crpg station` 管理总节点 |
| `customrpg.craft.station.place` | op | 放置投影站台 |
| `customrpg.craft.station.remove` | op | 移除投影站台 |
| `customrpg.craft.station.list` | op | 列出投影站台 |
| `customrpg.craft.station.info` | op | 查看投影站台详情 |
| `customrpg.craft.station.rebuild` | op | 重建已加载区块的投影实体 |
| `customrpg.craft.station.admin` | op | 管理他人放置的投影站台（如移除他人站台） |
| `customrpg.craft.station.unlimited` | false | 绕过单人站台数量上限（默认所有人包括 OP 均受限） |
| `customrpg.craft.station.remote` | op | 附近没有对应站台时仍可用 `/crpg forge` / `/crpg alchemy` 打开界面 |

### Security

| 权限 | 默认 | 说明 |
|---|---|---|
| `customrpg.security.admin` | op | `/crpgsecurity status` |
| `customrpg.security.rescan` | op | `/crpgsecurity rescan` |
| `customrpg.security.snapshot` | op | `/crpgsecurity snapshot on/off` |

> 交易请求、接受/拒绝与取消现在分别检查 `customrpg.trade.request`、`customrpg.trade.accept`、
> `customrpg.trade.cancel`（默认均为 `true`）；命令层会给出缺少节点的提示。GUI 内的取消/关窗
> 不经过 `customrpg.trade.cancel`，仍视为玩家主动终止本次交易。
> 商店和抽奖命令实际使用 `customrpg.shop.use`、`customrpg.lottery.use`，不是旧设计里的无 `.use` 节点。

## 炼制与锻造（火候站台）

火候站台是纯投影结构：`BlockDisplay` + `Interaction` 点击箱。`BlockDisplay` 显示炼药锅/铁砧外观，
`Interaction` 提供点击箱，不会放置或替换任何真实方块。普通原版炼药锅/铁砧保持完全原版行为，
右键它们不会打开火候界面。

站台绑定放置者：放置者本人右键点击箱或用 `/crpg forge` / `/crpg alchemy` 打开时进入直接炼制，
使用自己的背包材料与 `heat-adjust` 调火道具；其他玩家打开同一站台时进入委托订单界面，不能直接炼制。
站台必须先用 `/crpg station place <alchemy|forge>` 放置。执行该命令时要看向 6 格内一个方块的表面；
插件会在视线命中的相邻空气位置放置投影，不会替换真实方块。`BlockDisplay` / `Interaction` 实体生成仍受
区域/世界规则与服务端实体生成限制约束。附近没有对应站台时 `/crpg forge` / `/crpg alchemy` 会被拒绝；
管理员可用 `customrpg.craft.station.remote` 直接打开界面。

`stations.yml` 的 `placement` 控制站台允许放置和使用的位置：

| 配置 | 说明 |
|---|---|
| `enabled` | 站台放置总开关 |
| `allowed-worlds` | 允许放置和使用站台的世界名列表；为空表示不限制世界 |
| `allowed-regions` | WorldGuard 区域白名单；为空表示不限制区域 |
| `require-region` | 是否要求站台必须位于 WorldGuard 区域内；开启后无区域的位置会被拒绝 |
| `enforce-on-use` | 是否在每次打开站台时重新检查世界/区域限制；关闭后使用时不重复校验 |
| `max-per-type-per-player` | 每名玩家每种站台最多可拥有的数量；`0` 表示不限制 |
| `max-per-player` | 每名玩家最多可拥有的站台数；`0` 表示不限制 |
| `min-distance` | 两个站台之间的最小距离（方块），避免投影重叠 |

每个站台还可以设置 `display-block`（`BlockDisplay` 显示的方块材质）与
`hitbox.width` / `hitbox.height`（`Interaction` 点击箱尺寸，单位方块，范围 0.1～16，默认 1×1）。
如果 `allowed-regions` 非空或开启 `require-region`，服务器必须安装并启用 WorldGuard；
WorldGuard 不可用时，插件会拒绝放置站台，而不是绕过区域限制。

站台数据由 Craft 模块持久化。执行 `/crpg station remove`
会移除站台记录和投影，删除站台后不会恢复；如果存在进行中的站台委托，删除会被拒绝，以免订单失去站台绑定。
`/crpg station rebuild` 可在投影实体被清掉后，扫描已加载区块并重建对应的 `BlockDisplay` / `Interaction`。

- `/crpg station place <alchemy|forge>`：看向 6 格内的方块表面，在相邻空气位置放置指定类型的投影站台，受 `placement` 世界/区域规则与实体生成限制约束。
- `/crpg station remove [id|here]`：按站台 ID 或看向的站台（`here`）移除。
- `/crpg station list`：列出已记录的投影站台。
- `/crpg station info [id|here]`：查看指定站台或看向站台的详情。
- `/crpg station rebuild`：重建已加载区块中丢失的投影实体，不改变站台记录。

### 站台委托订单

站台主人打开自己的配方页时会有“委托订单”按钮；非主人页面有“我的委托”按钮。
其他玩家选择配方并提交委托时，插件一次性从委托人背包扣除整条配方所有阶段的材料并托管。
站台主人接单后，每个成功阶段从托管材料中扣除，不会从主人背包扣阶段材料；
`heat-adjust` 调火道具仍由实际炼制的站台主人从自己背包消耗。
产物发给委托人：委托人在线且背包能整件放下时进入背包，否则进入核心待领取箱；
委托人离线时同样写入待领取箱。

| 状态 | 说明 | 退料 |
|---|---|---|
| `OPEN` | 等待站台主人接单；委托人可取消，超时自动取消（默认 7 天） | 未消耗的托管材料退回委托人 |
| `ACCEPTED` | 站台主人已接单并逐阶段炼制；委托人不能取消 | 失败、主人放弃、取消或系统中断时退回未消耗的托管材料 |
| `COMPLETED` | 产物已交付 | 无剩余订单材料可退 |
| `CANCELLED` / `EXPIRED` | 已取消 / 已超时 | 未消耗的托管材料退回委托人 |

委托人只能在 `OPEN` 状态下取消订单：在“我的委托”中 `Shift+左/右键` 点击订单即可；
`ACCEPTED` 后不能由委托人取消，超时自动取消也只作用于 `OPEN` 单。

退料只发生在站台委托：按订单状态退回尚未消耗的托管材料，已成功消耗的阶段材料不退。
普通炼制（包括爆炉、倒计时结束、主动放弃）不退已投入材料；系统中断时按订单恢复记录处理，
避免重复扣料或产物/材料双发。

> 站台委托与旧的升阶委托是两套独立机制：站台委托绑定具体投影站台，订单由 Craft 模块持久化；
> 旧升阶委托仍走 `/crpg commission`，
> 两者不共享订单、材料、状态或取消规则。站台委托沿用 `customrpg.craft`，不新增权限节点。

`stations.yml` 定义 `alchemy`（炼药锅）与 `forge`（铁砧）两个站台；`station-recipes/*.yml`
定义多阶段配方。每个阶段有 `target-heat`、`within-seconds` 与材料，玩家必须在限时内把
有效火候做到目标值并点击“确认火候并投料”。

- 装备模板标签 `heat-bonus:N` 会修正有效火候（可正可负，主手/副手/四件护甲都计入）；
  样例里 `forge_apron`、`alchemist_goggles` 是 `+1`，`quenching_mantle` 是 `-1`。
- 道具模板标签 `heat-adjust:N` 是主动调火道具；点击界面中的道具会消耗 1 个并立即改变基础火候。
- 基础火候按 `heat.per-second` 与 `heat.interval-millis` 自然上升，达到上下限后停止。
- 基础火候的 `interval-millis` 决定站台节奏：炼药台默认 2500ms，锻造台默认 2000ms；`tolerance` 默认 ±1。
- 错火确认不扣本阶段材料，但每次扣 `heat.wrong-penalty`（默认 20）稳定度并累计失误；稳定度归零爆炉。
- 精准命中 +5 稳定度；只有全程零失误、全阶段精准且稳定度 ≥ 90 才评为「★ 完美」。错火后即使补回稳定度也只能评为「精良」。
- 界面提供三种免费控火：煽风（+1 火候，1.5s 冷却）、撤火（-1 火候 + 2.5s 稳温，1.5s 冷却）、稳火（锁定 5s，8s 冷却）。
- 完美评级按配方触发 `perfect-bonus-amount`（额外产出）。
- 样例配方：`forge_universal_sword_t1` 是 `0 → 8 → -2`（急速淬火），
  `alchemy_rejuvenation_pill` 是 `0 → 6 → 4`，`alchemy_sanity_potion` 是 `0 → 4 → 7 → 5`。
  负值 `target-heat` 需要先把 `stations.yml` 的 `heat.min` 调到对应的负下限（当前样例下限为 `-2`）。
- 直接炼制时，倒计时或主动放弃会损失已经投入的材料；错误火候、材料不足不会扣本阶段材料，但时间继续走。
- 放置者直接炼制时，阶段材料从自己的背包扣除，调火道具也从自己的背包消耗；站台委托按上方的托管规则扣料。
- 站台只能通过投影点击箱或命令打开的自绘 GUI 操作；RPG 物品仍受 DP40 保护，不能放入原版工作台、铁砧、
  酿造台、砂轮或附魔台。站台产物在背包满时会整件投进核心待领取箱，不会掉地或只投一半。
- 产物投递中或投递失败时，界面会锁住“放弃炼制”；失败时请点“重试发放产物”，材料不会重复扣除。
- 直接炼制时，若重试持续失败，可用 `Shift+左键` 点击右侧“放弃待发放产物”明确结束会话；
  产物和已投入材料都不退回。站台委托按上方的托管退料规则退回委托人。
- 关服/插件卸载时，进行中的站台委托按订单恢复记录处理，避免卡单或产物/材料双发；普通直接炼制不退回已投入材料。

## 物品实例与 PDC

RPG 物品实例在 `customrpg` 命名空间下使用带 `item_` 前缀的 PDC 键；武器、护甲、饰品共用同一套实例身份。常用键如下：

| PDC 键 | 含义 |
|---|---|
| `item_template` | 模板 ID；存在即表示 CustomRPG 物品 |
| `item_uid` | 唯一实例 ID；不可堆叠物品才有 |
| `item_format` | 实例数据格式版本 |
| `item_template_version` | 成装时的模板版本 |
| `item_level` | 当前装等 |
| `item_tier` | 当前装备阶（诊断用，权威值由装等映射） |
| `item_use_tier` | 使用阶级门槛；0 表示无门槛 |
| `item_bound_owner` | 绑定归属玩家 UUID |
| `item_soulbound` | 是否永不可转移 |
| `item_tradable` | 是否可经正规通道交易 |
| `item_affixes` | 随机词条 |
| `item_gems` | 已镶宝石 |
| `item_gem_slots_open` | 当前已打通孔位 |
| `item_gem_slots_max` | 武器创建时锁定的最大孔位 |
| `item_block` | 格挡词条 |
| `item_final_bonus` | 最终加伤词条 |
| `item_durability` | 武器自定义耐久当前值；0 时 RPG 属性失效但物品不损坏 |

> 上表是只读诊断口径；不要用旧的无前缀键或另起键名。新增实例字段必须继续使用 `item_` 前缀。

## 武器右键技能

内置 8 种武器右键技能，名称以源码注册为准：

| 技能 | 定位 |
|---|---|
| 圣盾壁垒 | 坦克 |
| 震地嘲讽 | 坦克 |
| 圣光新星 | 治疗 |
| 生命礼赞 | 治疗 |
| 猩红裂空斩 | 近战输出 |
| 影袭突刺 | 近战输出 |
| 奥术贯穿箭 | 远程输出 |
| 霜星齐射 | 远程输出 |

技能由物品模板的 `weapon-skill` 指定；精力消耗、冷却与威力倍率可在模板中覆盖默认值。

## 武器修理

武器模板可写 `durability.max`（耐久上限，默认 30）与 `durability.per-hit`（每次成功攻击消耗，默认 1），
仅 `type: WEAPON` 可配置；不写时武器自动获得 30/1 耐久。耐久为 0 时 RPG 属性、随机词条、宝石、
套装、格挡与最终加伤全部失效，但物品不会损坏，仍可交易、分解、升阶与修理。

`repair.yml` 控制修理入口与计价：

| 配置 | 说明 |
|---|---|
| `enabled` | 修理系统总开关 |
| `currency` | `GOLD`（金币）或 `POINTS`（点券） |
| `cost.per-missing-point` | 每缺失 1 点耐久的基准价 |
| `cost.minimum` / `cost.maximum` | 单次修理的保底价与封顶价 |
| `cost.tier-multiplier` | 装备阶系数；价格为 `缺失 × 单价 × (1 + 阶 × 系数)` |
| `npc.ids` | 修理 NPC 标识：命中实体 PDC `customrpg:npc_id`，或实体自定义名包含该 ID |
| `npc.require-sneak` | 是否必须潜行右键 NPC |
| `workbench.block` | 打开修理界面的 Bukkit Material（默认 `SMITHING_TABLE`） |
| `workbench.require-sneak` | 是否必须潜行右键方块 |
| `profession.permission` | 副职权限；默认享受 `fee-multiplier` 折扣 |
| `profession.fee-multiplier` | 副职折扣，默认 `0.8` |
| `profession.require-sneak` / `allow-other-players` | 替其他玩家修理的潜行与开关 |

修理只支持整件修满，费用由操作者支付；扣款成功后才回写武器，物品变化/写回失败会自动退款。

副职代修：持有 `customrpg.repair.profession` 的玩家按 `profession.fee-multiplier` 享受折扣；是否允许替其他玩家修理由 `profession.allow-other-players` 与潜行设置控制。

## 个人仓库与垃圾箱

个人仓库由 `storage.yml` 控制：36 格免费主仓，外加 9 个背包槽——前 5 个金币解锁、
第 6–7 个为 VIP 权限槽（`customrpg.storage.vip1/vip2`，免费解锁，过期后只取不存）、
第 8–9 个为点券解锁。背包槽放入带 `customrpg:bag` 标签的背包后按 `bag-capacity` 扩容，
上限 54 格。
背包槽只接受带 `customrpg:bag` 标签的背包物品，格子大小读模板的 `bag-capacity`（9～54，且必须是 9 的倍数）。

`/crpg storage` 打开主仓，`/crpg storage bags` 打开背包槽，`/crpg storage claim` 打开仓库自己的待领取界面。
这些仓库命令都使用 `customrpg.storage`；核心公共待领取箱是另一个入口 `/crpg claimbox`，使用 `customrpg.use`。
`/crpg claim [all]` 由仓库插件注册，也使用 `customrpg.use`，服务的是仓库取出时背包满的兜底队列。

主仓为 36 格；界面支持翻页（容量超过一页时显示“上一页/下一页”）。主仓没有玩家可用的排序按钮，格子位置固定，不能按名称或品质重排。

仓库主界面另有 36 格垃圾箱入口：

- 放进垃圾箱的物品不会立即销毁；直接关闭界面时，能放回背包的退回背包，放不下的进入待领取箱。
- 只有点击“清空垃圾箱”才会永久销毁其中的物品。
- 退出游戏或关服时，垃圾箱内容直接转入待领取箱，避免背包存档时序导致丢件。
- 容量调小或背包槽失效导致的溢出格不会被静默删除，而是先转入待领取箱再重写仓库文件。

## 套装与双手武器

套装定义在 `sets.yml`，成员关系只按模板 ID 是否出现在 `pieces` 中判定，与物品实例的阶级、词条、
强化无关；同一件装备升阶或改词条不会丢套装效果。`bonuses` 支持 2/3/4/5 件档位，
穿 5 件时四档全部累加，而不是只取最高档。物品 Lore 会显示“套装：名字 当前件数/总件数”
以及每一档是否已激活；脱下后不会残留上一套的激活标记。`set-id` 仅作兼容备注，不参与激活判定。

双手武器用标签 `双手` / `two-handed` / `two_handed` / `twohanded` 声明，只允许 `type: WEAPON`。
它只能从主手生效并占用双手，不能同时声明 `副手` / `offhand`；与“主手 + 副手”的双槽武器是两回事。
主手占用双手时副手槽不能插入/使用，但不会清空已经存在的副手物品。
普通分类标签（如 `greatsword`、`大剑`）不会自动变成双手限制。
