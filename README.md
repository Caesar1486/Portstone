# Portstone

Endstone 服务端的传送套件。家园、公共传送点、玩家互传、返回、随机传送、回城，全部走原生表单界面，也可以在聊天栏打命令。

核心逻辑以 Python 字节码（`.pyc`）发布，包里不含源码；按解释器版本分了四份（cp311–cp314），import 时自动选对应的那份。

- 插件名：`portstone`
- 主命令：`/ps`
- 数据目录：`plugins/portstone/`
- API 版本：`0.11`

## 环境要求

| 项目 | 要求 |
| --- | --- |
| 服务端 | Endstone `0.11.x` |
| BDS | `1.26.x` |
| Python | `3.11` / `3.12` / `3.13` / `3.14`，64 位 |
| 系统 | Linux x86_64、Windows x64（跟 Endstone 的 wheel 走） |

## 安装

1. 下载 `endstone_portstone-1.0.1-py3-none-any.whl`。
2. 把 wheel 放进服务端的 `plugins/` 目录。
3. 启动服务端。首次运行会生成 `plugins/portstone/config.toml` 和 `lang/` 语言包。
4. 改完配置重启，或 `/ps reload` 热重载。

Python 3.11 – 3.14 共用一个包。`portstone/_pyc/` 下按 `cp311`–`cp314` 放了四份字节码，import 时按当前解释器版本选。版本不在里面时 import 直接报错，并列出包内实际有的目录名。

## 命令

### 玩家命令

| 命令 | 说明 |
| --- | --- |
| `/ps` | 打开传送中心表单 |
| `/home [名称]` | 回自己的家园 |
| `/sethome [名称]` | 把当前位置设为家园 |
| `/delhome <名称>` | 删除家园 |
| `/homes` | 家园列表 |
| `/warp [名称]` | 去公共传送点 |
| `/warps` | 公共传送点列表 |
| `/tpa <玩家>` | 请求传送到对方 |
| `/tpahere <玩家>` | 请求对方传送到你这里 |
| `/tpaccept [玩家]` | 接受请求 |
| `/tpdeny [玩家]` | 拒绝请求 |
| `/tptoggle` | 开关是否接收请求 |
| `/back` | 回到上一处位置 |
| `/rtp [维度] [半径]` | 随机传送 |
| `/spawn` | 回出生点 |
| `/money [玩家]` | 查余额 |
| `/pay <玩家> <数量>` | 转账 |

### 管理命令

| 命令 | 说明 |
| --- | --- |
| `/ps reload` | 重载配置 |
| `/ps selftest` | 跑一遍自检 |
| `/ps stats` | 运行统计 |
| `/ps version` | 版本信息 |
| `/setwarp <名称> [描述]` | 创建公共传送点 |
| `/delwarp <名称>` | 删除公共传送点 |
| `/setspawn` | 设置当前维度出生点 |
| `/delspawn` | 删除当前维度出生点 |
| `/ptp <玩家>` | 传送到指定玩家 |
| `/ptphere <玩家>` | 把指定玩家拉过来 |
| `/ptppos <x> <y> <z> [维度]` | 传送到坐标 |
| `/eco <give\|take\|set> <玩家> <数量>` | 改余额 |

## 权限

权限前缀 `portstone.`，`default: true` 表示默认所有人可用，`op` 表示仅管理员。

| 节点 | 说明 | 默认 |
| --- | --- | --- |
| `portstone.command.use` | 使用 `/ps` | 所有人 |
| `portstone.home.use` | 家园传送 | 所有人 |
| `portstone.home.set` | 设置与删除家园 | 所有人 |
| `portstone.home.limit.5` | 家园上限提升到 5 | 关闭 |
| `portstone.home.limit.10` | 家园上限提升到 10 | 关闭 |
| `portstone.home.limit.20` | 家园上限提升到 20 | 关闭 |
| `portstone.home.limit.50` | 家园上限提升到 50 | 关闭 |
| `portstone.home.unlimited` | 家园无上限 | op |
| `portstone.warp.use` | 使用公共传送点 | 所有人 |
| `portstone.warp.list` | 查看传送点列表 | 所有人 |
| `portstone.warp.admin` | 创建与删除传送点 | op |
| `portstone.tpa.use` | 玩家互传 | 所有人 |
| `portstone.back.use` | 返回 | 所有人 |
| `portstone.rtp.use` | 随机传送 | 所有人 |
| `portstone.spawn.use` | 回城 | 所有人 |
| `portstone.spawn.admin` | 设置与删除出生点 | op |
| `portstone.admin.tp` | 管理员强制传送 | op |
| `portstone.admin.reload` | 重载配置 | op |
| `portstone.admin.selftest` | 运行自检 | op |
| `portstone.economy.use` | 查余额与转账 | 所有人 |
| `portstone.economy.admin` | 改余额 | op |
| `portstone.bypass` | 跳过读条、冷却与费用 | op |

家园上限按已授予的最高一档算，同时持有 `limit.5` 与 `limit.20` 时取 20。

## 配置

配置文件 `plugins/portstone/config.toml`，顶层 `language` 可选 `zh_CN` 或 `en_US`。

`[storage]`

| 项 | 默认 | 说明 |
| --- | --- | --- |
| `autosave_seconds` | 60 | 有改动时多久落一次盘 |
| `backup_on_start` | true | 启动时把 `data.json` 备份成 `data.bak.json` |

`[teleport]`

| 项 | 默认 | 说明 |
| --- | --- | --- |
| `warmup_seconds` | 3.0 | 读条秒数，0 为瞬移 |
| `warmup_move_tolerance` | 1.5 | 读条期间允许的位移，超过就打断 |
| `cooldown_seconds` | 3 | 家园、传送点、返回、回城的通用冷却 |
| `cancel_on_move` | true | 移动是否打断读条 |
| `cross_dimension` | true | 是否允许跨维度传送 |
| `safe_landing` | true | 落点是否找安全位置 |
| `sound` / `particles` / `title` | true | 传送反馈开关 |

`[home]`

| 项 | 默认 | 说明 |
| --- | --- | --- |
| `limit` | 3 | 默认家园上限，权限可提升 |
| `set_cost` / `use_cost` | 0 | 设置、使用家园的费用 |
| `min_distance_between` | 0 | 大于 0 时新家园不能离已有的太近 |

`[warp]`：`use_cost` 费用、`per_page` 每页条数、`list_requires_permission` 列表是否要单独权限。

`[tpa]`：`enabled`、`timeout_seconds`、`cooldown_seconds`、`cost`、`here_cost`、`cross_dimension`、`max_pending_in`、`max_pending_out`。

`[rtp]`：`enabled`、`min_radius`、`max_radius`、`max_attempts`、`cooldown_seconds`、`cost`、`dimensions`（留空为全部维度）、`avoid_water`。

`[spawn]`：`enabled`、`cost`、`per_dimension`（按维度分别记录出生点）。

`[back]`：`enabled`、`depth`（返回栈深度）、`cost`、`record_on_death`。

`[economy]`

| 项 | 默认 | 说明 |
| --- | --- | --- |
| `provider` | internal | `internal` 插件自带钱包；`scoreboard` 复用记分板目标；`moneyconnect` 走 MoneyConnect 经济服务；`none` 全免费 |
| `currency` | 金币 | 货币名 |
| `start_balance` | 100.0 | 新玩家初始余额 |
| `max_balance` | 1e9 | 单人余额上限 |
| `scoreboard_objective` | money | `scoreboard` 模式下读写的目标名 |

`[menu]`：`per_page` 每页条数、`title` 表单标题。
