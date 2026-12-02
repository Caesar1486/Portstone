# Portstone · 末地岩传送

Endstone（Minecraft 基岩版）服务端传送套件。插件本体为 Cython 编译的原生扩展，发行包内不含 Python 源码。

- 插件名：`portstone`
- 主命令：`/ps`（原生表单界面）
- 管理命令：`/ptp`、`/ptphere`、`/ptppos`
- 权限前缀：`portstone.`
- 数据目录：`plugins/portstone/`
- 环境：Endstone `0.11.x` + BDS `1.26.x`，Python 3.11 / 3.12 / 3.13

## 下载

到 [Releases](https://github.com/Caesar1486/Portstone/releases) 取：

- `endstone_portstone-1.0.0-py3-none-any.whl`：插件本体，放进服务端 `plugins/` 即可
- `Portstone.zip`：同一个 whl 加安装说明，打包给不想改后缀名的人

同一个 whl 内含 6 份原生模块（linux/win32 × cp311/312/313），启动时按系统与解释器版本自动挑选，其余不加载。

## 功能

- 家园：多套家园、命名、删除，上限按权限组扩容
- 传送点：公共/私人点，分页浏览，管理员可增删
- TPA：申请、接受、拒绝、取消，带冷却与超时
- 返回：死亡点与上一位置的回退栈
- 随机传送：范围内随机落点，避开液体与危险方块
- 回城：按维度记录主城
- 管理员传送：送到玩家、把玩家拉过来、送到坐标（±30000000 校验）
- 读条与冷却：可配置，移动或受伤打断
- 跨维度：主世界、下界、末地之间保持坐标与朝向
- 反馈：音效与粒子，玩家可单独关闭
- 经济：可选扣费，provider 支持 `internal` / `scoreboard`（与 YEssential 计分板经济互通）/ `none`

## 安装

1. 下载 whl，放进服务端 `plugins/`
2. 启动一次，生成 `plugins/portstone/config.toml` 与语言包
3. 改配置后 `/ps reload` 生效
4. 进服输 `/ps`

部署路径不要带中文，Endstone 在中文路径下会 `pybind11::cast_error` 直接起不来服。

## 命令

| 命令 | 说明 |
| --- | --- |
| `/ps` | 主菜单 |
| `/home` `/sethome` `/delhome` `/homes` | 家园 |
| `/warp` `/warps` `/setwarp` `/delwarp` | 传送点 |
| `/tpa` `/tpahere` `/tpaccept` `/tpdeny` `/tptoggle` | 玩家互传 |
| `/back` | 返回上一位置 |
| `/rtp [维度] [半径]` | 随机传送 |
| `/spawn` `/setspawn` `/delspawn` | 回城 |
| `/ptp` `/ptphere` `/ptppos` | 管理员传送 |
| `/money` `/pay` `/eco` | 经济 |
| `/ps reload` `/ps selftest` `/ps stats` `/ps version` | 管理 |

## 验证

- 单测 17/17
- 真实服务端（BDS 1.26.65.1）：Python 3.12 → 49/49，Python 3.13 → 49/49
- 六平台二进制由 GitHub Actions 分别在 `windows-latest` 与 `ubuntu-latest` 上编译，合成后再次在 3.12 真服跑通 49/49

## 关于逆向

发行包内没有 `.py`，只有各平台原生模块和一份二十来行的加载器。反编译得到的是机器码，函数名被 mangle，还原成可改的源码成本远高于 `.pyc`。任何 Python 方案都做不到绝对不可破，能做到的是把门槛抬到需要专业反汇编的程度。

## 许可

MIT。使用、修改二进制均可，转载注明来源。
