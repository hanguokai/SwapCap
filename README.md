# SwapCap

[中文](#中文) | [English](#english)

---

## 中文

**SwapCap** 是一款直观轻巧的 macOS 原生可视化键盘映射工具，适用于搭载 Apple 芯片、运行 **macOS 15.0** 及以上系统的 Mac。

更多功能介绍与操作演示请访问官网：[https://guokai.dev/swapcap/](https://guokai.dev/swapcap/)

### 基本功能

- **3D 键帽可视化改键，无需手写配置**：在 108 键全尺寸或小键盘视图上直接点击物理键帽即可配置规则（支持按实体键盘直接录入或按分类点选，单键支持一键创建双向互换），并可在设置窗口内静音实时验证按键输入与输出效果。
- **开箱即用的 3 套精选预设**：内置「Caps 增强与主行方向键」（单按 `Caps` 为 `Esc`、按住 `⇪ + H/J/K/L` 为方向键、`⇧ + Caps` 切换大小写）、「Windows 键盘修饰键互换 (`Cmd ↔ Opt`)」与「小键盘方向与导航」，支持在侧边栏或顶部菜单栏一键切换与自由定制。
- **免虚拟驱动的零延迟 Caps Lock 与全键域映射**：无需安装任何虚拟内核或 HID 驱动，仅需一项系统控制权限即可消除 `Caps Lock` 的 100ms 延迟与绿灯误闪（其他键映射为 `Caps` 时原生保留大写指示灯与中/英切换）；完整支持左右八大修饰键独立重映射、普通键长按充当修饰键（联动鼠标点击与滚轮）、修饰键透传以及媒体与 1/4 格微调音量键。
- **全球 6 种物理键盘布局与极低后台内存**：同步支持 Mac 美式 (ANSI)、Windows / PC、欧式 (ISO)、德式 (QWERTZ)、法式 (AZERTY) 与日式 (JIS) 6 种实体键盘标准；关闭设置窗口即彻底退出界面子进程释放图形内存，后台仅驻留极轻量菜单栏守护服务。
- **100% 本地离线与 11 国语言**：全程在 Mac 本地离线运行，无任何联网代码与数据收集，支持 JSON 配置导入/导出与异常自动备份；原生支持简体中文、繁体中文、英语、日语、韩语、德语、法语、意大利语、西班牙语、葡萄牙语、俄语 11 种界面语言。

### 安装方法

1. 前往 **[Releases](https://github.com/hanguokai/SwapCap/releases/latest)** 下载最新的 `.dmg` 安装包，双击打开后将 `SwapCap` 拖入「应用程序」（Applications）文件夹。
2. 从「应用程序」启动 `SwapCap`（启动后会常驻在屏幕顶部菜单栏，不占用程序坞图标；关闭主设置窗口后后台改键服务仍继续运行）。
3. 首次使用时需按提示授予系统控制权限（macOS 27.3+ 为「系统与App保护覆盖」，macOS 27.0–27.2 为「设备控制和数据访问」，macOS 15 / 26 为「辅助功能」）以启用全局键盘映射，各系统版本的详细步骤请参阅 **[权限设置说明](./PERMISSIONS.md#中文)**。

### 更新方法

1. 前往 **[Releases](https://github.com/hanguokai/SwapCap/releases/latest)** 手动下载最新版本的 `.dmg` 安装包（本应用不包含联网代码，不提供应用内在线检查更新）。
2. 点击屏幕顶部菜单栏中的 `SwapCap` 键盘图标 → 点击底部的 **「退出」** 完全退出正在运行的程序。
3. 双击打开新版安装包，将 `SwapCap` 拖入「应用程序」文件夹并选择**替换**，随后重新从「应用程序」启动即可（原有的映射方案与个人设置都会完整保留）。

### 许可协议

本软件为**闭源免费软件**。
安装包通过 [GitHub Releases](https://github.com/hanguokai/SwapCap/releases) 免费提供（允许个人及商业使用，禁止修改与二次分发），具体条款请参阅 [LICENSE](./LICENSE)。

---

## English

**SwapCap** is an intuitive, lightweight native visual key remapper for Mac computers with Apple silicon running **macOS 15.0** or later.

For full feature tours and interactive demos, visit the official website: [https://guokai.dev/swapcap/](https://guokai.dev/swapcap/)

### Features

- **Visual 3D Keycap Setup, Zero JSON Editing**: Click any physical keycap on the 108-key or numpad view to configure rules (record directly from your keyboard or choose from organized categories, with one-click bidirectional swap), and test input/output live inside the window with system alert beeps silenced.
- **Three Curated Presets Out of the Box**: Includes **Caps Layer & Vim Arrows** (tap `Caps` for `Esc`, hold `⇪ + H/J/K/L` for arrow keys, `⇧ + Caps` for Caps Lock), **PC Keyboard Modifier Swap (`Cmd ↔ Opt`)**, and **Numpad Arrows & Navigation**—switchable in one click from the sidebar or menu bar.
- **Zero-Delay Caps Lock & Full-Spectrum Remapping Without Virtual Drivers**: Eliminates macOS’s 100ms Caps Lock delay and green LED flash with no virtual kernel or HID drivers required (keys mapped to Caps Lock natively keep the LED and CJK input-source toggle). Supports all 8 left/right modifiers independently, hold-key-as-modifier (including mouse clicks and scrolling), modifier passthrough, and media / quarter-step volume keys.
- **Six Global Physical Layouts & Featherweight Memory**: Synchronizes Mac US (ANSI), Windows / PC (ANSI), European / UK (ISO), German (QWERTZ), French (AZERTY), and Japanese (JIS) layouts; closing the Settings window exits the UI subprocess completely to reclaim graphics memory while a tiny menu bar daemon keeps your mappings active.
- **100% Local Offline & 11 Languages**: Runs strictly offline on your Mac with zero network code and zero data collection, complete with one-click JSON config import/export and automatic backup protection. Includes native interfaces in English, Simplified Chinese, Traditional Chinese, Japanese, Korean, German, French, Italian, Spanish, Portuguese, and Russian.

### Installation

1. Download the latest `.dmg` installer from **[Releases](https://github.com/hanguokai/SwapCap/releases/latest)**, open it, and drag `SwapCap` into your **Applications** folder.
2. Open `SwapCap` from **Applications** (it runs quietly in the top menu bar without taking up space in the Dock; closing the Settings window leaves background remapping active).
3. On first use, grant the required system permission when prompted (**System & App Protection Override** on macOS 27.3+, **Device Control and Data Access** on macOS 27.0–27.2, or **Accessibility** on macOS 15 / 26) to enable global key remapping. For step-by-step instructions across macOS versions, see the **[Permissions Setup Guide](./PERMISSIONS.md#english)**.

### Updating

1. Visit **[Releases](https://github.com/hanguokai/SwapCap/releases/latest)** to download the latest `.dmg` installer manually (SwapCap runs 100% offline and does not include an in-app update checker).
2. Click the `SwapCap` keyboard icon in the top menu bar → click **Quit** at the bottom to exit the running app.
3. Open the new `.dmg` installer, drag `SwapCap` into **Applications**, choose **Replace**, and relaunch `SwapCap` (all your custom profiles and settings will be preserved).

### License

This software is **closed-source freeware**.
Installers are provided free of charge via [GitHub Releases](https://github.com/hanguokai/SwapCap/releases) for both personal and commercial use (modification and redistribution are prohibited). See [LICENSE](./LICENSE) for details.
