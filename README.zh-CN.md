# Phigros 资源提取器

[English](README.md) | **简体中文**

从 **Phigros** APK 中提取游戏资源与信息，并可打包为 **Phira** 的 `.pez`
自制谱文件。

工具直接从 APK 内的 Unity 资产和 Addressables 资源包读取数据，不需要运行
游戏或模拟器。

> **非官方项目。** 本项目与鸽游（Pigeon Games）无关。Phigros 及其资源的版权
> 归各自所有者所有。请只使用你合法持有的 APK，不要重新分发提取出的资源。
> 详见下方[法律声明](#法律声明)。

## 功能特性

- **游戏信息**：定数、曲目信息（曲 ID、曲名、曲师、画师、谱师）、收藏品、
  头像映射、tips 等。
- **图片资源**：头像、曲绘、模糊曲绘、低质量曲绘。
- **谱面文件**：各难度的谱面 JSON。
- **音乐文件**：从 FSB5 音频包提取 OGG。
- **解锁动画**：从 Unity `VideoClip` 和 Addressables 资源包提取章节解锁
  PV（WebM 或 MP4，按内容自动识别）。
- **Phira 打包**：每首曲子、每个难度生成一个 `.pez`，包含 SP / Legacy
  特殊难度；可选生成带解锁视频的版本。
- **批量处理**：将 APK 放入 `input/`，通过 SHA-256 台账跳过已处理文件。
- **跨版本去重**：内容相同的文件与旧版本建立硬链接，节省磁盘空间。
- **三种界面**：终端 TUI、浏览器 WebUI、分步命令行。

## 输出结构

产物按游戏版本存放于 `outputs/<版本>/`，例如 `outputs/4.0.1/`：

| 类别 | 输出目录 | 说明 |
| --- | --- | --- |
| 游戏信息 | `outputs/<版本>/info/` | 定数、曲目信息、收藏品、头像映射、tips 等 |
| 头像 | `outputs/<版本>/avatars/` | PNG |
| 谱面 | `outputs/<版本>/charts/` | JSON |
| 曲绘 | `outputs/<版本>/illustrations/` | PNG |
| 模糊曲绘 | `outputs/<版本>/illustrationsBlur/` | PNG |
| 低质量曲绘 | `outputs/<版本>/illustrationsLowRes/` | PNG |
| 音乐 | `outputs/<版本>/music/` | OGG |
| 解锁动画 | `outputs/<版本>/videos/` | WebM / MP4 |
| Phira 自制谱 | `outputs/<版本>/phira/<曲目>/` | `<难度>.pez`，含 SP / Legacy；启用视频打包时另有 `<难度>_video.pez` |

### 解锁动画

会扫描两类来源：

1. **Unity 数据文件**：3.x 的 `sharedassets*.assets` 或 4.x 的
   `data.unity3d` 中的 `VideoClip`；视频流按 `m_ExternalResources` 的
   offset / length 从对应 `.resource` 文件中切分。
2. **Addressables 资源包**：`assets/aa/Android/*.bundle`，例如 4.0.0 起加入的
   第九章 `c9.video.*` 章节视频。

3.x 与 4.0.0 的视频为 WebM，4.0.1 起为 MP4；扩展名按视频内容自动识别，
文件名取自游戏内资产名。

## 运行环境

- Python 3.9 或更高版本。
- 使用 [uv](https://docs.astral.sh/uv/) 管理依赖。
- Windows / Linux / macOS。
- 可选：[ffmpeg](https://ffmpeg.org/download.html)，用于生成带解锁视频的
  Phira 谱面（`phira.generate_video`）。未安装时会跳过视频版本，仍会生成
  普通 `.pez`。
- 可选音乐依赖：
  - Windows：仓库根目录已附带 `libogg.dll`、`libvorbis.dll`，另需安装
    `MSVCR120.dll`（VC++ 2013 运行库）。
  - Debian/Ubuntu：`sudo apt install libogg0 libvorbis0a libvorbisenc2`
  - Fedora：`sudo dnf install libogg libvorbis`
  - Arch：`sudo pacman -S libogg libvorbis`
  - macOS：`brew install libogg libvorbis`

缺少音乐库时，提取会在开始前中止并给出对应平台的安装命令。也可以在
`config.json` 中关闭音乐提取：

```json
{ "types": { "music": false } }
```

程序优先使用系统库，找不到时再从仓库根目录和当前工作目录加载。也可把
对应平台的动态库（`libogg.so*` / `libvorbis.so*` 或 `libogg.dll` /
`libvorbis.dll`）放到仓库根目录。

## 快速开始

```bash
git clone https://github.com/ziqianou/Phigros-Resource-Extractor.git
cd Phigros-Resource-Extractor

uv sync

# 推荐：交互式 TUI
uv run python src/tui.py

# 或浏览器 WebUI，默认 http://127.0.0.1:8000
uv run python src/webui.py
```

在 TUI 中选择 APK 和要执行的步骤。版本号默认从 `AndroidManifest.xml` 的
`versionName` 读取；读取失败时才回退文件名，也可用 `--version` 直接指定。

## 命令行用法

所有命令需在仓库根目录执行。步骤之间存在硬依赖：`resource.py` 的增量模式
要读取 `outputs/<版本>/info/difficulty.csv`，因此必须先运行
`gameInformation.py`。

```bash
# 1. 提取游戏信息
uv run python src/gameInformation.py <Phigros APK 路径>

# 2. 提取资源（头像、谱面、曲绘、音乐）
uv run python src/resource.py <Phigros APK 路径>

# 3. 提取解锁动画
uv run python src/videos.py <Phigros APK 路径>

# 4. 打包 Phira 自制谱
uv run python src/phira.py [--version <版本>]
```

不经菜单直跑 TUI：

```bash
uv run python src/tui.py --apk <Phigros APK 路径> --all
```

## 批量处理

将 APK 放入仓库根目录的 `input/`（建议文件名包含版本号，如
`Phigros_4.0.1.apk`），然后运行：

```bash
uv run python src/tui.py --input
```

也可以在 TUI 选择「批量处理 input/ 文件夹」，或在 WebUI 点击同名按钮。
批量流程会：

- 校验 APK 是否为 Phigros（检查 Addressables 目录与 Unity 数据文件）；
- 计算完整 SHA-256，已处理过的 APK（见 `outputs/processed.json`）不会重复处理；
- 对每个新 APK 执行完整流程：信息 → 资源 → 解锁动画 → Phira 打包。

## 配置

`config.json` 控制提取行为：

| 键 | 说明 |
| --- | --- |
| `types.avatar` | 头像 |
| `types.chart` | 谱面 JSON |
| `types.illustration` | 完整曲绘 |
| `types.illustrationBlur` | 模糊曲绘 |
| `types.illustrationLowRes` | 低质量曲绘 |
| `types.music` | 音乐（需要 libogg / libvorbis） |
| `update.main_story` | 只提取最新 N 首主线曲；`0` 表示全部 |
| `update.other_song` | 最新 N 首其他曲；`0` 表示全部 |
| `update.side_story` | 最新 N 首支线曲；`0` 表示全部 |
| `dedupe.enabled` | 启用跨版本硬链接去重 |
| `dedupe.sample_bytes` | 头尾采样字节数 |
| `phira.info_format` | `yml`（默认，显式记录定数）或 `txt`（RPE 兼容格式） |
| `phira.generate_video` | 额外生成带解锁视频的 `<难度>_video.pez`；需要 ffmpeg |
| `phira.info.*` | `info.yml` 默认字段：`preview_start`、`aspect_ratio`、`background_dim`、`line_length`、`offset`、`tags`、`intro`、`hold_partial_cover` |
| `webui.host` / `webui.port` | WebUI 监听地址与端口 |

`phira` 段控制 Phira 打包。`yml` 会写入带显式定数的 `info.yml`；`txt` 兼容
RPE，但 Phira 只能从难度串推断定数，小数可能失真。启用 `generate_video`
后，打包器会在 ffmpeg 可用时额外生成带解锁视频的 `.pez`。

## 跨版本去重

在已有其他版本产物的基础上提取新版本时，内容相同的文件会与旧版本建立
**硬链接**，而不是重复写入。判定方式为文件大小 + 头尾各
`dedupe.sample_bytes` 字节（默认 65536）的 blake2b 摘要。文件系统不支持
硬链接时自动回退为普通写入。

摘要缓存在各版本目录的 `manifest.json` 中。Phira 的 `.pez` 同样参与去重，
zip 条目使用固定时间戳以保证字节可复现。硬链接文件是多版本共享的只读产物，
不要原地修改。

## typetree 数据

`typetree/` 存放 `gameInformation.py` 解析 MonoBehaviour 所需的版本布局：

- `default.json`：当前游戏版本；
- `<完整版本>.json`：历史版本，如 `3.20.0.json`；
- `index.json`：将结构相同的版本映射到已有布局。

游戏更新后需重新生成 typetree 数据，详见
[`typetree/README.md`](typetree/README.md)。版本不匹配时通常会抛出
`ValueError: Can't read ... bytes`。

## 测试

```bash
uv run pytest
```

测试覆盖解析、去重、Phira 打包和工具模块，无需真实 APK；完整端到端验证仍需
准备一个 Phigros APK。

## 项目结构

```text
.
├── src/                  # 主脚本与共享模块
│   ├── tui.py            # 终端 TUI
│   ├── webui.py          # 浏览器 WebUI
│   ├── gameInformation.py
│   ├── resource.py
│   ├── videos.py
│   ├── phira.py
│   └── deprecated/       # 历史脚本，不再维护
├── typetree/             # 版本相关的 Unity typetree
├── tests/                # pytest 测试
├── input/                # APK 输入目录（Git 忽略）
├── outputs/              # 提取产物（Git 忽略）
├── config.json           # 运行配置
├── pyproject.toml / uv.lock
└── libogg.dll / libvorbis.dll  # Windows 音乐库
```

## 法律声明

- 本项目是非官方粉丝工具，与鸽游（Pigeon Games）无关联，也未获其背书。
- Phigros 及其音乐、曲绘、谱面等资源归鸽游及相关创作者所有。
- 请只使用你合法持有的 APK。不要重新分发提取出的资源、音乐或曲绘。
- 本项目源代码使用 GPL-3.0-only 许可证；该许可证不授予任何游戏资源的使用权。

## 许可证

[GPL-3.0-only](LICENSE)

## 致谢

- 原作：[YFY0109/Phigros-Resource-Extractor](https://github.com/YFY0109/Phigros-Resource-Extractor)
- 本仓库：[ziqianou](https://github.com/ziqianou)
- [UnityPy](https://github.com/K0lb3/UnityPy)、[fsb5](https://github.com/wjzhen/fsb5)、
  [Phira](https://github.com/Phira-Project) 以及 Phigros 社区。

欢迎提交 Issue 和 Pull Request。报告提取问题时，请附上游戏版本和出错的步骤。

## 联系方式

- Issues：<https://github.com/ziqianou/Phigros-Resource-Extractor/issues>
- 邮箱：<Samuelziqianou@gmail.com>
- GitHub：[@ziqianou](https://github.com/ziqianou)
