# Windows 新机开荒导航 · PC Setup Guide

一个零后端、单文件的 Windows 新机设置导航页。它聚合常用软件官网、winget 安装命令、硬件识别信息和厂商驱动入口，打开即用，也可以免费部署到 GitHub Pages。

A zero-backend, single-file navigation page for setting up a new Windows PC. It links to official software websites, provides winget install commands, detects hardware in the browser, and links to vendor driver pages. Open it and use it directly, or deploy it to GitHub Pages for free.

## 功能 / Features

- 常用软件分类与搜索，官网链接直达。
  Categorized, searchable apps with direct links to official websites.
- 一键复制 winget 安装命令。
  Copy winget install commands with one click.
- 在浏览器中识别 CPU、GPU、内存和屏幕信息。
  Detect CPU, GPU, memory, and display information in the browser.
- 提供只读 PowerShell 硬件检测脚本和主流厂商驱动入口。
  Provide a read-only PowerShell inventory script and driver links for major vendors.
- “已安装”进度只保存在当前浏览器的 localStorage 中，不上传服务器。
  Installed progress is stored only in this browser's localStorage and is never uploaded.

## 使用 / Usage

1. 直接访问线上版本 / Visit the live site:
   <https://ziyao0729-eng.github.io/pc-setup/>
2. 或者下载 `index.html`，双击后用浏览器打开。
   Or download `index.html` and double-click it to open in a browser.

## 部署到 GitHub Pages / Deploy to GitHub Pages

1. 把 `index.html` 放在仓库根目录。
   Put `index.html` at the repository root.
2. 在仓库的 **Settings → Pages** 中，将 Source 设为 **Deploy from a branch**。
   In **Settings → Pages**, set Source to **Deploy from a branch**.
3. 选择 `main` 分支和 `/ (root)` 目录，保存后等待构建完成。
   Select the `main` branch and the `/ (root)` folder, then save and wait for the build.

## 说明 / Notes

- 软件名称和商标归各自所有者所有；本站所有下载链接均指向官方网站。
  Product names and trademarks belong to their respective owners. All download links point to official websites.
- winget 包 ID 和官网信息核对于 2026-12-25，后续可能随软件版本或官网调整而变化。
  winget package IDs and website URLs were verified on 2026-12-25 and may change with future releases.
- 安装驱动前，请按自己的设备型号和 Windows 版本再次核对。
  Verify drivers against your exact device model and Windows version before installation.
- 硬件检测脚本只读取信息，不修改系统；运行前可以先打开源码审阅。
  The hardware inventory script is read-only and does not modify the system. Review its source before running it.

## 自定义软件列表（维护者） / Customize the Catalog

普通使用者不需要修改代码。维护者可用编辑器打开 `index.html`：

- `SOFTWARE` 数组维护软件，字段包括：`n` 名称、`d` 一句话说明、`c` 分类键、`url` 官网、`winget` 包 ID（没有可靠官方包时留空）、`tier` 推荐级别（`must` / `rec` / `opt`）、`price` 授权类型（`free` / `freemium` / `paid`）、`a` 搜索别名（拼音或英文名）。
- `CATEGORIES` 维护分类，`VENDORS` 维护整机厂商驱动入口，`GPU_LINKS` 维护三大显卡驱动链接。
- “待装清单”和“已装”状态只保存在访问者浏览器的 localStorage（键 `pc-setup-state-v2`）；批量 winget 命令由清单在浏览器本地生成，没有后端。
- 修改后在仓库页 **Add file → Upload files** 重新上传 `index.html` 覆盖旧文件并 Commit，GitHub Pages 会自动重建。

For maintainers: edit the `SOFTWARE` array in `index.html`. Each item uses `n` (name), `d` (description), `c` (category key), `url` (official site), `winget` (package ID, or empty), `tier` (`must`/`rec`/`opt`), `price` (`free`/`freemium`/`paid`), and `a` (pinyin/English search aliases). Re-upload `index.html` to overwrite the repository file and GitHub Pages will rebuild automatically.
