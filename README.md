<div align="center">

# VISE-ZH

**VI Script Extender — 简体中文分支**

![Windows + Linux CI](https://img.shields.io/github/actions/workflow/status/Lostwhr/VISE-ZH/offline-smoke.yml?branch=zh-CN&style=flat-square&label=CI&logo=githubactions&logoColor=white)
![License](https://img.shields.io/github/license/letilav0/VISE?style=flat-square&color=10b981)

[安装](#安装30-秒) · [按键](#按键) · [安装 Mod](#安装-mod) · [菜单预览](#vise-菜单功能) [查看英文原版](README.en.md)

</div>

---

> **说明**：`VISE-ZH` 是基于 [letilav0/VISE](https://github.com/letilav0/VISE) 的简体中文汉化分支，仅做界面/文档本地化，不修改上游仓库，也不向原项目提交 PR。上游版权与许可保持不变（MIT）。本分支的游戏兼容版本仍以 `1.0.2.1` 为准。

**VISE-ZH**（*VI Script Extender 中文版*）是面向离线单人 GTA VI（`1.0.2.1`）的开源 Mod 加载器、脚本框架（可热重载 Luau + C++ `.asi`/`.so`）与内置训练菜单。汉化分支在保留上游功能与 ABI 的前提下，将菜单界面、提示信息与核心文档本地化为简体中文；游戏内专有名词、原生函数名、命令、路径与哈希保持原样，避免破坏脚本与配置。

---

## 安装（30 秒）

### Windows

适用于 Ignition 1.3.11、CNF-Larp、Larp、LARPSLOP、GIMZZY、ReVIctory、Vesper、VIctory、Foxhound、Darner、OceanDrive。

1. 从本分支的 Releases 下载 `VISE-Runner-Bundle-*-windows-x64.zip`（如果本分支尚未发布构建，请使用上游同名 Release，再覆盖本分支提供的汉化插件）。
2. 解压整个 ZIP，双击 `Install-VISE.cmd`；它会自动识别启动器目录、备份 `xinput1_4.dll`，并保留 `vise.ini`、插件设置与自定义 Mod。
3. 启动游戏，等待着色器编译完成后按 `F4` 或 `Insert` 打开 VISE 菜单。

文件应与启动器 `.exe` 放在同一目录：

| 启动器 | 放置位置 |
| :--- | :--- |
| CNF-Larp / Larp | `Larp\bin\`（与 `larp.exe` 同目录） |
| LARPSLOP | `LARPSLOP\`（与 `larp.exe` 同目录） |
| ReVIctory / VIctory | 包含 `victory.exe` 的目录 |
| Vesper | `vesper\`（与 `vesper.exe` 同目录） |

目录下应能看到 `xinput1_4.dll`、`vise_core.dll`、`vise.ini`、`profiles/`、`plugins/`、`scripts/`。

> 首次启动后，启动器目录会生成 `vise.log`；看到 `matched target image: build='1.0.2.1'` 与 `loaded plugin 'vise-menu.asi'` 即表示加载成功。

### Linux（xmem / Linux Vesper）

1. 下载 `VISE-Linux-Runner-Bundle-*-linux-x64.tar.gz`，解压到启动器可执行文件旁。
2. 使用 `LD_PRELOAD` 启动：

```bash
LD_PRELOAD=/path/to/libvise_core.so /path/to/runner ...
```

详见 [Linux 启动器指南](docs/linux-runner-guide.md)。

---

## 操作

| 操作 | 键盘 | 手柄（Xbox / XInput） |
| :--- | :--- | :--- |
| 打开 / 关闭菜单 | `F4` 或 `Insert` | `RB + 十字键左` |
| 导航 | 方向键或小键盘 `8/2/4/6` | 十字键 |
| 选择 / 切换 | `Enter` 或小键盘 `5` | `A` |
| 返回 | `Backspace` 或小键盘 `0` | `B` |
| 快速滚动 | `PageUp` / `PageDown` / `Home` / `End` | — |
| 收藏 / 次要操作 | `F7` 或小键盘 `*` | `X` |
| 快速热键 | 默认关闭，在“设置 → 快捷热键”中启用 | — |
| 鼠标视角锁定 | `F2` | 手柄优先 |

详见 [PC 鼠标与键盘控制指南](docs/mnk-controls.md)。

---

## 安装 Mod

- **C++ / C Mod**：Windows 下为 `.asi`，Linux 下为 `.so`，放入启动器目录的 `plugins/`。
- **Luau 脚本 Mod**：`.luau` 文件放入 `scripts/`；游戏内修改后会自动热重载。
- **松散资源覆盖**：通过 `vise-vfs.asi` 使用 `mods/<mount>/<path>` 与 `mods/stream/` 覆盖或新增资源，无需复制 `.rpf`。
- 临时停用 Mod：移动到 `plugins/disabled/`、`scripts/disabled/`，或在菜单内切换脚本 / VFS 重定向。

---

## 内置菜单功能

`vise-menu.asi` 使用 VISE 公共 SDK 编写，包含：

- **自身菜单**：主角切换（Jason ↔ Lucia）、情景与表情、保镖、无敌、无限生命、防弹/防火/防爆/防近战、隐身、无重力、超级跳跃、快速奔跑、穿墙、治疗与补甲、现金操作、脱困。
- **通缉等级**：永不通缉、警察/所有人忽略玩家、犯罪不涨星、设置与清除通缉。
- **车辆菜单**：车辆生成器、生成选项、车辆无敌、防弹轮胎、自动清洁/翻正、加速与氮气、车门/灯光、改装部件、车漆、车牌。
- **武器菜单**：获取/装备武器、无限弹药、无需装填、爆炸/燃烧弹药、伤害倍率、传送枪/删除枪/车辆炮/发射枪等趣味枪械、武器装备预设。
- **传送菜单**：路标传送、最近道路、27 个地标、2,757 个世界兴趣点与商店、保存地点与书签。
- **相机与自由视角**：6 自由度自由视角、拍照模式、FOV、动态模糊、传送相机、第一人称。
- **世界与时间**：天气、海洋与洪水、视觉特效、交通与人口、时钟、时间缩放、区域与寻路。
- **Luau 脚本管理器**：游戏内启用、禁用、安装示例、导入自定义菜单、热重载。
- **设置**：主题、缩放、不透明度、位置、开关键、手柄、快捷热键、持久化。

菜单位图与主题沿用上游资源；中文文本由 `plugins/vise-menu/src/zh_cn.hpp` 在渲染阶段映射，不改变搜索键、配置键与原生函数名。

---

## 技术概览

VISE-ZH 与上游一样不修改游戏可执行文件、不捆绑兼容层或游戏文件。核心运行时为 `vise_core.dll` / `libvise_core.so`，提供带版本的 C11/C++20 ABI（`1.1`）与沙箱化 Luau（`0.748`）脚本引擎。

- Windows 使用 `xinput1_4.dll` 代理引导核心，Linux 使用原生 `LD_PRELOAD` 核心。
- Windows SEH 与 Linux POSIX 信号守护隔离崩溃插件，并记录模块 + RVA 崩溃遥测。
- 完整 `1.0.2.1` 原生数据库（6,829 个已验证原生函数）与开发者门户：https://letilav0.github.io/VISE/
- 沙箱化 `require()`、`vise.menu`、`vise.events`、`vise.storage`、`vise.input`、`vise.native.*`、`vise.ui.*` 桥接。
- 零依赖 Python CLI：`install`、`doctor`、`mods`、`toggle`、`mnk`、`diff`、`plugins`、`scripts`、`new-mod`、`lookup`、`validate`。

详细的架构与实现状态请查看 [README.en.md](README.en.md)。

---

## 编写 Mod

先用 `scripts/vise-manage.py new-mod --with-vscode` 或 `scripts/create-vise-mod.ps1` / `.sh` 生成项目骨架。Luau 脚本放入 `scripts/` 即自动热重载；C++20 Mod 可参考 `examples/cpp-native-mod/` 与 `examples/cpp-telemetry-hud/`。

```bash
python scripts/validate-luau-scripts.py --strict --check
```

- [Luau 脚本指南](docs/luau-cookbook.md)
- [C/C++ SDK 快速入门](docs/sdk-quickstart.md)
- [Modder 快速上手](docs/modder-quickstart.md)
- [VFS 与流式 Mod 指南](docs/vfs-modding-guide.md)

---

## 构建与测试

本分支沿用上游 CMake 工程，目标名称不变：

```powershell
cmake -S . -B build -DVISE_BUILD_PLUGINS=ON -DVISE_BUILD_HOSTS=ON
cmake --build build --config Release --target vise_menu_asi vise_menu_offline_smoke
ctest --test-dir build -C Release --output-on-failure
```

> 当前环境未提供本地 C++/CMake 工具链时，可依赖 GitHub Actions 的 `offline-smoke.yml` 在工作区 CI 中验证。

---

## 仓库结构

| 目录 | 用途 |
| :--- | :--- |
| `core/`、`sdk/` | 核心运行时与公共 SDK |
| `adapters/` | Windows 代理与 Linux `LD_PRELOAD` 适配器 |
| `plugins/vise-menu/` | 内置训练菜单（汉化重点） |
| `plugins/luau/`、`scripts/` | Luau 运行时与示例脚本 |
| `plugins/vise-mnk/`、`plugins/vise-vfs/` | 鼠标键盘控制、运行时 VFS |
| `profiles/`、`docs/` | 原生函数数据库与技术文档 |
| `site/` | 开发者门户 |

---

## 许可

上游 VISE 使用 MIT 许可证，详见 [LICENSE](LICENSE)。VISE-ZH 仅提供简体中文本地化，不对原项目作任何权利声明。
