<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./doc/screenshots/readme-banner-dark.webp">
    <img src="./doc/screenshots/readme-banner-light.webp" alt="NovelAI Prompt Studio：从一张图读出提示词，在本地整理、修改，直接生成新的一版">
  </picture>

  <h2>NovelAI Prompt Studio · Linux 个人构建</h2>

  <p>
    个人自用的 Linux AppImage 打包，不是官方发布渠道。
    <br>
    上游项目：<a href="https://github.com/LBEILC/NovelAIPromptStudio">LBEILC/NovelAIPromptStudio</a>
    ·
    本仓库：<a href="https://github.com/YazamaAnyu/NovelAIPromptStudio-Linux">YazamaAnyu/NovelAIPromptStudio-Linux</a>
  </p>
</div>

![工作台：提示词按块整理，改完直接生成，新的一版出现在左边的版本栏](./doc/screenshots/readme-workbench.webp)

## 这是什么

[NovelAI Prompt Studio](https://github.com/LBEILC/NovelAIPromptStudio) 是一个本地优先的 NovelAI 提示词与图片管理桌面应用：从图片里读出提示词、角色和参数，在本地整理修改，再用自己的 NovelAI 账号生成新版本。

这个仓库是我个人使用的 **Linux 分支**，只做三件事：

- 提供 Linux x64 **AppImage** 构建；
- 让软件从**本仓库的 GitHub Releases** 检查和安装更新；
- 跟随上游更新，保留原作者署名和 GPL-3.0 许可。

本 Linux 分支的 AppImage 打包、应用内更新和发布流程由 **DeepSeek AI（DeepSeek-V4.1-Flash）** 协助完成。

当前发布版本为 **2.2.2**，对应上游 2.2.1，是 Linux 打包修订版，主要变化是补上这条署名说明，没有功能改动。

它**不是官方软件**，与 NovelAI、Anlatan 没有隶属或背书关系。Windows 和 macOS 用户请使用[上游 Releases](https://github.com/LBEILC/NovelAIPromptStudio/releases/latest)。

## 主要功能

| 读出 | 整理 | 生成 | 留存 |
| --- | --- | --- | --- |
| 拖进来、粘贴或打开文件，识别 NovelAI V4、V4.5、V5 | 提示词按块显示，也能像网页一样直接改文字 | 从这张图的参数出发，生成前就知道花多少 | 生成的图自动进图片库，一个作品一组 |
| 分开自己写的和 NovelAI 自动加的 | 五万多条内置中文译文，离线翻译和分类 | 排队、随机池、局部重绘、扩图、导演工具 | 搜索、筛选、收藏集，导出分享原图 |

还有版本栏和分支总览、修图工具、图片库、内置 AI、翻译词典，以及给 Claude Code、Codex 这类 Agent 用的 `nai-studio` 命令行。Agent 发起的生成默认要确认后才会发出。

功能和用法与上游一致，详细说明见上游的[使用指南](https://github.com/LBEILC/NovelAIPromptStudio/blob/main/doc/guide.md)。本分支只在平台相关的地方做了调整。

## 下载与安装

本仓库的 [Releases](https://github.com/YazamaAnyu/NovelAIPromptStudio-Linux/releases) 提供 Linux x64 AppImage：

```text
NovelAI-Prompt-Studio-<版本>-x86_64.AppImage
```

安装到用户目录（推荐，应用内更新需要这个文件可写）：

```bash
mkdir -p ~/Applications
mv ~/下载/NovelAI-Prompt-Studio-*.AppImage ~/Applications/NovelAI-Prompt-Studio.AppImage
chmod +x ~/Applications/NovelAI-Prompt-Studio.AppImage
~/Applications/NovelAI-Prompt-Studio.AppImage
```

- AppImage 需要 FUSE 2。如果系统没有 FUSE，可以用
  `~/Applications/NovelAI-Prompt-Studio.AppImage --appimage-extract-and-run` 临时运行，但应用内更新仍建议安装 FUSE。
- 也可以把 AppImage 放进应用菜单或创建桌面快捷方式；文件名不带版本号时，应用内更新会直接覆盖原文件。
- 首次运行会在 `~/.config/NovelAI Prompt Studio` 创建配置、数据库和图片目录。

## 应用内更新

- 打开「设置 → 关于与更新」，点「检查更新」；启动约 6 秒后也会自动检查一次，可以在同一页关闭自动检查。
- 检查走本仓库 Releases 里的 `latest-linux.yml`，不依赖 GitHub API 的匿名额度；更新说明从同一版本的 `release-notes.json` 读取。
- 发现新版本后点「下载」，下载完成再点「重启并安装」。新 AppImage 会替换当前正在运行的文件，工作台标签页和草稿会保留。
- **只有以 AppImage 运行、并且文件所在目录可写时才能应用内安装。** 放在 `/opt`、`/usr` 等需要 root 的目录时请手动下载替换。
- Linux 版不提供 Mirror酱 更新源；「更新源」里只显示 GitHub。

如果更新检查失败，可以直接到 [Releases](https://github.com/YazamaAnyu/NovelAIPromptStudio-Linux/releases) 手动下载最新的 AppImage 覆盖旧文件。

## 数据与隐私

- 图片、草稿、版本、图片库、词典和设置都保存在本机，不需要注册账号。
- 数据目录：`~/.config/NovelAI Prompt Studio`（SQLite、`assets/` 图片、`data/preferences.json` 等）。
- 只有生成和修图时，才用你自己的令牌把提示词和参数发给 NovelAI（或你填写的中转站）；修图和图生图只发送要处理的那一张图。
- 令牌、Key 和登录信息使用系统密钥环（KDE Wallet / GNOME Keyring）加密保存，不进备份和诊断。
- 从 Windows 迁移时，图片、SQLite 数据库和草稿可以复制到 Linux 的对应目录；但 Windows DPAPI 加密的令牌在 Linux 上无法解密，需要在「设置 → NovelAI 账号」重新填写。
- 详细的数据与联网说明见上游指南的[数据与隐私](https://github.com/LBEILC/NovelAIPromptStudio/blob/main/doc/guide.md#数据与隐私)。

## 从源码构建

需要 Node.js 22 或 24，以及 npm：

```bash
git clone git@github.com:YazamaAnyu/NovelAIPromptStudio-Linux.git
cd NovelAIPromptStudio-Linux
npm ci
npm run fonts      # 下载并校验 MiSans，只需一次
npm run package:linux
```

产物：

```text
release/NovelAI-Prompt-Studio-<版本>-x86_64.AppImage
release/latest-linux.yml
```

开发与检查：

```bash
npm run dev          # Vite + Electron
npm test             # Vitest
npm run typecheck
npm run build
```

> 实际的构建和运行验证环境见下方「测试环境」。

## 测试环境

当前 Linux 构建只在这台机器上验证过；其他发行版、桌面环境和显卡没有逐一测试。

| 项目 | 配置 |
| --- | --- |
| 操作系统 | CachyOS Linux（Arch 系，rolling） |
| 内核 | 7.4.0-rc5-2-cachyos-rc |
| 桌面环境 | KDE Plasma 6.8.4（KWin 6.8.4） |
| 显示服务器 | Wayland（`XDG_SESSION_TYPE=wayland`） |
| CPU | AMD Ryzen 7 5800H with Radeon Graphics |
| 内存 | 31 GiB |
| 显卡 | NVIDIA GeForce RTX 3060 Laptop GPU |
| 显卡驱动 | 620.85.02（NVIDIA 专有驱动） |
| 显示器 | eDP-1，2560×1600 @ 165 Hz |
| 缩放 | 125% |
| Node.js | v26.15.0（项目要求 22/24；GitHub Actions 使用 22） |
| npm | 12.2.3 |
| Electron | 43.1.1 |
| electron-builder | 26.15.3 |
| FUSE | fuse2 2.9.9-6（`/usr/lib/libfuse.so.2`） |
| AppImage 安装位置 | `~/Applications/NovelAI-Prompt-Studio.AppImage` |

截至 v2.2.2，在这台机器上验证过：

- AppImage 直接启动，窗口和桌面菜单入口正常；
- 应用内检查更新、从 Release 下载并替换 AppImage、重启后版本更新；
- `npm test`（165 个测试文件 / 1831 项通过，1 项跳过）、`npm run typecheck`、`npm run package:linux`。

Wayland 下 Chromium 会打印 Vulkan 和色彩管理相关的警告，不影响运行；如果界面卡顿，可在设置里关闭透明效果，或改用 X11 启动。

## 同步上游更新

本仓库有两个远端：

```text
origin    git@github.com:YazamaAnyu/NovelAIPromptStudio-Linux.git    # 你的 fork
upstream  https://github.com/LBEILC/NovelAIPromptStudio.git          # 原作者仓库
```

上游发布新版本后，在 `main` 上合并：

```bash
git switch main
git pull --ff-only origin main
git fetch upstream main
git log --oneline HEAD..upstream/main     # 确认上游有哪些新提交
git merge upstream/main
```

`git fetch` **只取 upstream 的 main，不要加 `--tags`**。fork 和上游使用相同的 `vX.Y.Z` 标签名，但指向不同提交；把上游标签拉到本地会和本仓库已发布的标签冲突。也不要执行 `git push --tags`。

合并时通常在这几个文件冲突，保留本分支的 Linux 改动：

| 文件 | 要保留的内容 |
| --- | --- |
| `package.json` | `publish` 指向 `YazamaAnyu/NovelAIPromptStudio-Linux`；`linux`、`desktopName`、`package:linux` |
| `electron/updates.js` | 本仓库的更新地址、`linuxAppImage` 更新能力、`fetchReleaseNotes` |
| `electron/updateService.js` | Linux 强制 GitHub 源、直接从 Release 资产读更新说明 |
| `electron/main.js` | `linuxAppImage` / `updateCapabilities()`、本仓库的 issue 和 release 地址 |
| `src/settings/About.tsx`、`src/shared/types.ts` | Linux 隐藏 Mirror酱、手动更新提示、`linux-not-appimage` 原因 |
| `.github/workflows/` | 保留 `release-linux.yml`；上游的 Windows/macOS 发布工作流不要带回来 |
| `electron/network-native.test.js` | Linux 测试子进程的 `--no-sandbox` 参数 |
| `README.md`、`doc/guide.md` | 保留 Linux 安装、更新和支持范围说明；上游新增的功能说明可以合并进来 |

解决冲突后，按下一节重新发版。发版前至少跑一遍：

```bash
npm ci
npm test
npm run typecheck
npm run package:linux
```

并确认：

```bash
grep '^version:' release/latest-linux.yml
cat release/linux-unpacked/resources/app-update.yml
```

`latest-linux.yml` 的版本应与 `package.json` 一致，`app-update.yml` 的 `owner`/`repo` 应指向本仓库。

维护者和 Agent 的完整状态、冲突清单和排错说明见 [HANDOFF.md](./HANDOFF.md)。

## 发布新版本

1. 同步上游并修改版本号（`package.json`、`package-lock.json` 顶层和 `packages[""]`），在 `release-notes/<版本>.json` 写好更新说明。
2. 提交后打标签并推送：

   ```bash
   git tag -a v2.2.3 -m "NovelAI Prompt Studio Linux v2.2.3"
   git push origin main
   git push origin v2.2.3
   ```

   如果本地已经存在同名的上游标签，先 `git tag -d v2.2.3` 再在 `main` 的提交上重新创建；fork 的标签必须指向本仓库的发布提交。标签名要和 `package.json` 的版本完全一致，否则工作流会在 `verify-release-tag` 步骤失败。

3. GitHub Actions 的 [`release-linux.yml`](./.github/workflows/release-linux.yml) 会运行测试、构建 AppImage，并上传：
   - `NovelAI-Prompt-Studio-<版本>-x86_64.AppImage`
   - `latest-linux.yml`（应用内更新用）
   - `release-notes.json`（结构化更新说明）
   - `SHA256SUMS.txt`

已安装的 AppImage 下一次检查更新时会读到新的 `latest-linux.yml`。

## 与上游的差异

| 位置 | 改动 |
| --- | --- |
| `package.json` | 增加 `linux` AppImage 目标、`package:linux` 脚本；`publish` 指向本仓库 |
| `electron/updates.js` | 更新仓库改为本仓库；增加 Linux AppImage 更新能力；结构化更新说明直接从 Release 资产读取 |
| `electron/updateService.js` | Linux 强制使用 GitHub 源；自动检查不再额外请求 GitHub API |
| `src/settings/About.tsx` | Linux 隐藏 Mirror酱 更新源，补充 Linux 手动更新提示 |
| `.github/workflows/release-linux.yml` | 替代上游的 Windows/macOS 发布工作流，只构建 Linux AppImage |
| `README.md`、`doc/guide.md` | 改写为 Linux 个人构建说明 |

上游的 Windows/macOS 打包配置和代码仍保留在仓库里，但本分支不发布对应安装包。

## 已知限制

- 只构建 **Linux x64 AppImage**，没有 deb/rpm、arm64 或 Flatpak。
- 不做代码签名；应用内更新依赖 GitHub Releases 的 `sha512` 校验，不校验发布者签名。
- 上游对 Windows/macOS 的更新逻辑仍保留，但本分支的更新源已经指向本仓库。
- 合并上游时，`package.json`、`electron/updates.js`、`electron/updateService.js` 和 `.github/workflows/` 是最容易冲突的地方。

## 许可证与致谢

- 本项目沿用上游的 [GNU GPLv3](./LICENSE)（`GPL-3.0-only`）。`v0.9.2` 及更早版本为 Apache License 2.0，详见 [`LICENSES/README.md`](./LICENSES/README.md)。
- 原作者：[LBEILC](https://github.com/LBEILC)，上游仓库：[NovelAIPromptStudio](https://github.com/LBEILC/NovelAIPromptStudio)。
- Linux AppImage 打包、应用内更新与发布流程：由 [DeepSeek AI](https://www.deepseek.com/)（DeepSeek-V4.1-Flash）协助完成。
- 内置中文 Tag 数据来自 GPLv3 项目 [DanbooruSearchOnline](https://github.com/SuzumiyaAkizuki/DanbooruSearchOnline)，见 [`third_party/DanbooruSearchOnline`](./third_party/DanbooruSearchOnline/README.md)。
- 界面字体 MiSans VF 不包含在仓库中，`npm run fonts` 从小米官方下载并校验。
- 用户导入的图片、提示词和其他个人数据不因使用本应用而改用 GPLv3。

---

<div align="center">
  <sub>一张图片，是一次创作留下的完整线索。</sub>
</div>