# Portstone 末地岩传送

Endstone 服务端的传送插件，操作都在游戏内的表单里，不用记一堆命令。

下载只有一个 whl：`endstone_portstone-1.0.0-py3-none-any.whl`。里面按平台和 Python 版本备了六份二进制，Windows 和 Linux 都在同一个包里，启动时自己认环境，装的时候不用挑。

## 装法

把 whl 丢进服务端 `plugins/` 目录，起服。第一次启动会在 `plugins/portstone/` 生成配置和语言包，改完 `/ps reload` 生效，不用重启。进服打 `/ps` 出主菜单。

服务端要 Endstone 0.11.x、BDS 1.26.x，Python 3.11 到 3.13 都行。

有个坑先说：部署路径别带中文。Endstone 在中文路径下起不来，会报 pybind11 的 cast 错误，这跟插件没关系，换个纯英文路径就好。

## 功能

家园可以开多套，起名字、删、按权限组加数量。传送点分公共和自己用两种，列表能翻页。玩家之间 `/tpa` 申请，接受拒绝都有，也能直接关掉接收。`/back` 回上一个位置或者死亡点。随机传送会避开岩浆和水，找不到落脚处就提示，不会把人扔进虚空。回城点按维度分别记。管理员能把人送走也能拉过来，坐标传送卡在 ±30000000 以内。

传送默认有读条，走动或者挨打会断，秒数在配置里改，写 0 就是瞬移。跨维度不掉坐标和朝向。音效粒子玩家能单独关。经济可选扣费，默认插件自带钱包，也能接 YEssential 的计分板经济，或者全免费。

## 命令

玩家侧：`/home` `/sethome` `/delhome` `/homes`，`/warp` `/warps`，`/tpa` `/tpahere` `/tpaccept` `/tpdeny` `/tptoggle`，`/back`，`/rtp [维度] [半径]`，`/spawn`。

管理侧：`/setwarp` `/delwarp` `/setspawn` `/delspawn`，`/ptp <玩家>` `/ptphere <玩家>` `/ptppos <x> <y> <z> [维度]`，`/eco <give|take|set> <玩家> <金额>`。

`/ps` 下面还有 `menu`、`reload`、`selftest`、`stats`、`version`。装完不放心先打 `selftest`，它会自己跑一遍。

## 权限

前缀 `portstone.`。玩家侧 command.use、home.use、home.set、warp.use、tpa.use、back.use、rtp.use、spawn.use、economy.use 默认开着。

家园扩容用 `home.limit.5`、`.10`、`.20`、`.50`，或者直接给 `home.unlimited`。

管理侧是 warp.admin、spawn.admin、admin.tp、admin.reload、admin.selftest、economy.admin、bypass。

## 配置

在 `plugins/portstone/config.toml`。常改的几个：`teleport.warmup_seconds` 读条，`teleport.cooldown_seconds` 冷却，`home.default_limit` 家园默认数量，`random.min_radius` 和 `max_radius` 随机传送范围，`economy.provider` 选 internal / scoreboard / none。

语言包在 `plugins/portstone/lang/`，中英文各一份，键是对齐的，想改措辞直接动 JSON。

数据写 `plugins/portstone/data.json`，每次传送和每次增删会在 `plugins/portstone/logs/` 留一行。

## 许可

MIT。
