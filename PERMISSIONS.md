# SwapCap 权限设置说明 / Permissions Setup Guide

[中文](#中文) | [English](#english)

---

## 中文

SwapCap **仅需一项系统控制权限**即可在本地实时拦截并转换全局键盘按键、修饰键、媒体音量键及 Caps Lock 双向映射（**无需**额外申请「输入监控 / Input Monitoring」权限，也无需安装任何内核或虚拟驱动）。

在授予该权限前，你仍可正常打开主设置窗口浏览预设、配置映射规则并在窗口内预览测试按键；完成授权后约 1 秒内全局映射会自动生效，无需重启应用。

---

### 一、各 macOS 版本开启步骤

#### 1. macOS 27.3 及更高版本（系统与App保护覆盖）

Apple 在 macOS 27.3 中将效率与改键工具所需的系统控制权限独立为 **系统与App保护覆盖（System & App Protection Override）** *(注：隐私列表中另有一个名为「辅助功能 / 无障碍」的面板仅面向屏幕朗读器等残障辅助软件，没有 `+` 按钮，请勿前往该面板)*：

1. 启动 `SwapCap`，点击设置窗口顶部橙色提示条右侧的 **「授权并打开设置」**（或点击顶部菜单栏图标面板中的授权按钮），系统会自动打开 **系统设置 → 隐私与安全性 → 系统与App保护覆盖**，并将 SwapCap 登记至「最近请求」列表。
2. 点击列表左下角的 **`+`** 按钮，在 **最近请求（Recently Requested）** 中选择 **SwapCap**（若未显示，点击 **选取App…** 从 **应用程序** 文件夹中选择 **SwapCap**）。
3. 在弹出的分流确认面板中，点击左下角的 **覆盖系统保护（Override System Protections）**。
   - *注：请勿选择右侧默认高亮的「选取App」模式。键盘映射需要在全系统、访达（Finder）、终端及各类应用间无缝生效，局部模式无法正常完成全局按键拦截。若误选了「选取App」，只需在列表中点击 SwapCap 右侧的 **`ⓘ`** 并开启 **「控制整台Mac和所有App」** 开关即可修正。*
4. 依次点击 5 项系统安全说明右侧的 **好（OK）**，再点击左下角 **允许系统与App保护覆盖** 并通过 Touch ID 或密码完成确认。

> **为什么 macOS 27.3 的系统授权提示看起来很吓人？**
> - **系统统一固定文案**：macOS 27.3 对所有改键工具、窗口管理、剪贴板管理、快捷启动器等效率软件统一展示完全相同的 5 条最高级别风险说明模板（提及照片、邮件、浏览记录、键盘输入等），这并非 SwapCap 实际申请或具备的行为。
> - **SwapCap 的严格离线边界**：SwapCap **仅在本地内存中按你配置的规则即时转换按键事件**。应用内**不包含任何网络请求代码**、统计或遥测模块，绝不记录、存储或上传你的任何按键输入，也绝不会读取或访问你的相册、聊天记录、邮件、浏览历史或私人文件。
> - **关闭菜单栏扩展实时活动提示**：授权后若不希望操作时顶部菜单栏展开实时活动胶囊提醒，可在 **系统与App保护覆盖** 列表中点击 **SwapCap** 右侧的 **`ⓘ`**，关闭 **实时活动（Live Activity）** 开关。

#### 2. macOS 27.0 – 27.2（设备控制和数据访问）

1. 在设置窗口顶部提示条中点击 **「请求授权」** 或 **「打开系统设置」**（也可从顶部菜单栏图标面板进入）。
2. 前往 **系统设置 → 隐私与安全性 → 设备控制和数据访问（Device Control and Data Access）**，找到 **SwapCap** 并开启右侧开关。

#### 3. macOS 15 (Sequoia) / macOS 26 (Tahoe)（辅助功能）

1. 在设置窗口顶部提示条中点击 **「请求授权」** 或 **「打开系统设置」**（也可从顶部菜单栏图标面板进入）。
2. 前往 **系统设置 → 隐私与安全性 → 辅助功能（Accessibility）**，找到 **SwapCap** 并开启右侧开关。

---

### 二、权限故障排除

如果重装或覆盖更新后出现全局改键未生效的情况，请按以下步骤重置权限记录：

1. 打开 **系统设置 → 隐私与安全性**，进入对应系统版本的权限页：**系统与App保护覆盖**（macOS 27.3+）、**设备控制和数据访问**（macOS 27.0–27.2）或 **辅助功能**（macOS 15 / 26）。
2. 在列表中选中 **SwapCap**，点击左下角 **`−`** 将旧记录移除，再点击 **`+`** 从「应用程序」重新添加 **SwapCap** 并选择左侧 **覆盖系统保护**（macOS 27.2 及更早版本可先关闭开关再重新开启，或删除后重新添加）。
3. 点击顶部菜单栏中的 `SwapCap` 键盘图标 → **「退出」**，再重新从「应用程序」启动 **SwapCap**。

[← 返回首页 README](./README.md#中文)

---

## English

SwapCap requires **only one system control permission** to intercept and remap keyboard keys, modifiers, media/volume keys, and bidirectional Caps Lock in real time locally on your Mac—**no Input Monitoring permission** and no virtual kernel drivers are required.

Before granting this permission, you can still open the Settings window to browse presets, configure rules, and preview key presses inside the window; once granted, global remapping activates automatically within ~1 second without restarting the app.

---

### 1. Setup by macOS Version

#### macOS 27.3 and Later (System & App Protection Override)

Starting in macOS 27.3, Apple moved the system control permission required by keyboard remappers and productivity utilities to **System & App Protection Override** *(Note: the separate “Accessibility” pane in Privacy & Security is now reserved for assistive technologies like screen readers and has no `+` button—be sure to open **System & App Protection Override**)*:

1. Launch `SwapCap` and click **Authorize & Open Settings** in the top orange banner of the Settings window (or click the permission button in the menu bar popover) to open **System Settings → Privacy & Security → System & App Protection Override** and register SwapCap under **Recently Requested**.
2. Click the **`+`** button at the bottom-left of the list and select **SwapCap** under **Recently Requested** (or click **Choose App…** and select **SwapCap** from **Applications**).
3. In the confirmation sheet, click **Override System Protections** on the lower-left.
   - *Note: Do not select the default “Choose Apps” button on the right. Keyboard remapping needs to work seamlessly across the entire system, Finder, Terminal, and all apps; restricted per-app mode cannot intercept global keystrokes properly. If you accidentally picked “Choose Apps”, simply click **`ⓘ`** next to SwapCap in the list and turn on **Control Entire Mac and All Apps**.*
4. Click **OK** next to each of the 5 security disclosures, then click **Allow System & App Protection Override** and confirm with Touch ID or your password.

> **Why does macOS 27.3 show such alarming data warnings?**
> - **Generic Apple System Template**: macOS 27.3 displays the exact same 5-item maximum-risk warning template (mentioning Photos, Mail, Messages, browsing history, and keystrokes) for every key remapper, clipboard tool, window manager, and shortcut launcher—not a list of data SwapCap requests or accesses.
> - **What SwapCap Strictly Does (and Never Does)**: SwapCap **only transforms key events transiently in local memory according to your active remapping rules**. It contains **zero network code** and zero telemetry, never logs, stores, or uploads anything you type, and never reads or accesses your Photos, Messages, Mail, browsing history, or personal files.
> - **Optional — Turn Off Expanded Live Activity**: To hide the expanded menu bar **Live Activity** pill during use, click **`ⓘ`** next to **SwapCap** in **System & App Protection Override** and toggle off **Live Activity**.

#### macOS 27.0 – 27.2 (Device Control and Data Access)

1. Click **Request Permission** or **Open Settings** in SwapCap’s top banner (or from the menu bar popover).
2. Go to **System Settings → Privacy & Security → Device Control and Data Access** and toggle on **SwapCap**.

#### macOS 15 (Sequoia) & macOS 26 (Tahoe) (Accessibility)

1. Click **Request Permission** or **Open Settings** in SwapCap’s top banner (or from the menu bar popover).
2. Go to **System Settings → Privacy & Security → Accessibility** and toggle on **SwapCap**.

---

### 2. Troubleshooting

If global key remapping does not take effect (for example, after reinstalling or replacing the app):

1. Open **System Settings → Privacy & Security**, then open **System & App Protection Override** (macOS 27.3+), **Device Control and Data Access** (macOS 27.0–27.2), or **Accessibility** (macOS 15 / 26).
2. Select **SwapCap**, click **`−`** to remove the old entry, then click **`+`** to re-add **SwapCap** from **Applications** and choose **Override System Protections** (or toggle it off and back on in macOS 27.2 and earlier).
3. Click the `SwapCap` keyboard icon in the top menu bar → **Quit**, then relaunch **SwapCap**.

[← Back to README](./README.md#english)
