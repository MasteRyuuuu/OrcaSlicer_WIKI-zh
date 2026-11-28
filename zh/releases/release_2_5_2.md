<!-- summary -->
# V2.5.2

> [!NOTE]
> 中文版翻译了版本概述和每一项更新的标题。每项更新的详细说明、贡献者和截图，请查看[英文原文](https://github.com/OrcaSlicer/OrcaSlicer/wiki/release_2_5_2)。

这是 OrcaSlicer V2.5.2 版本，是在 2.5.1 基础上的维护更新。感谢每一位报告 2.5.1 问题的用户！

本版本修复了切片时的崩溃、导入后缺少面的 STEP 文件、Linux AppImage 在 Wayland 下卡死，以及接近热床尺寸的零件无法排列的问题。在拓竹打印机和其他使用 Type 1 擦拭塔的打印机上，现在可以为每种耗材丝设置**预挤出体积**，例如用来把擦拭塔变小。从源代码构建 OrcaSlicer 也重新可用了。

**如果你使用 Prusa CORE One 或 Snapmaker U1 打印**，请查看下方的**打印机与耗材丝配置**部分：CORE One 预设会在最陡的悬垂处降速，U1 在逐件打印时会更严格地检查横杆间隙。

### 下载 [[en:Downloads]]

| 平台 | 文件 |
| --- | --- |
| Windows 安装程序（x64） | [OrcaSlicer_Windows_Installer_V2.5.2_x64.exe]({{L1}}) |
| Windows 安装程序（ARM64） | [OrcaSlicer_Windows_Installer_V2.5.2_arm64.exe]({{L2}}) |
| Windows 便携版（x64） | [OrcaSlicer_Windows_V2.5.2_x64_portable.zip]({{L3}}) |
| Windows 便携版（ARM64） | [OrcaSlicer_Windows_V2.5.2_arm64_portable.zip]({{L4}}) |
| macOS（Apple 芯片和 Intel） | [OrcaSlicer_Mac_universal_V2.5.2.dmg]({{L5}}) |
| Linux AppImage（x86_64） | [OrcaSlicer_Linux_AppImage_Ubuntu2404_V2.5.2.AppImage]({{L6}}) |
| Linux AppImage（aarch64） | [OrcaSlicer_Linux_AppImage_Ubuntu2404_aarch64_V2.5.2.AppImage]({{L7}}) |
| Linux Flatpak（x86_64） | [OrcaSlicer-Linux-flatpak_V2.5.2_x86_64.flatpak]({{L8}}) |
| Linux Flatpak（aarch64） | [OrcaSlicer-Linux-flatpak_V2.5.2_aarch64.flatpak]({{L9}}) |
| Windows 调试符号（供开发者使用） | [Debug_PDB_V2.5.2_for_developers_only.7z]({{L10}}) |

## 🌊 新功能与改进 [[en:🌊 New Features & Improvements]]

- **为 Type 1 擦拭塔设置每种耗材丝的预挤出体积**（[17424]({{L11}})）

## 🛠️ 错误修复 [[en:🛠️ Bug Fixes]]

### 崩溃 [[en:Crashes]]

- **2.4 能切片的某些项目不再在切片时崩溃**（[17599]({{L12}})、[17600]({{L13}})）
- **带擦拭塔且首层为空时不再崩溃**（[17565]({{L14}})）
- **3D 视图无法启动 OpenGL 时不再崩溃**（[17441]({{L15}})）
- **项目把耗材丝分配给不存在的喷嘴时不再崩溃**（[17476]({{L16}})）

### 切片与打印质量 [[en:Slicing & Print Quality]]

- **顶面单层墙让顶部填充不再压到内墙上**（[17597]({{L17}})）
- **精细分辨率下平滑填充中的细碎移动更少**（[17630]({{L19}})）
- **混合树状支撑的首层扩展保持在热床上**（[17700]({{L21}})、[Wiki]({{L22}})）
- **盘的裙边起始点会随项目保存**（[17457]({{L23}})）
- **最大体积流量测试从设定的起始流量开始**（[17699]({{L24}})、[Wiki]({{L25}})）
- **G-code 中的首层时间注释报告的是首层**（[17328]({{L26}})）

### 导入、排列与工具 [[en:Import, Arrange & Tools]]

- **STEP 文件导入时保留所有面**（[17720]({{L27}})）
- **几乎与热床一样宽的零件重新可以排列**（[17416]({{L28}})）
- **测量和装配工具可用于拉伸过的对象**（[17549]({{L29}})、[17552]({{L30}})）
- **在空白处右击不再影响切割工具**（[17200]({{L31}})）
- **纹理置换工具只显示选中的对象**（[17656]({{L32}})）
- **点击工具栏图标之间的空隙不会穿透工具栏**（[15548]({{L33}})）

### 界面修复 [[en:Interface Fixes]]

- **捷克语和俄语下数字输入框不再显示末尾多余的零**（[17704]({{L34}})）
- **深色模式下同步喷嘴状态对话框能完整容纳表格**（[17607]({{L35}})）

### 插件 [[en:Plugins]]

- **Windows 上云端插件可以更新**（[17462]({{L36}})）
- **从溢出选项卡切换插件页面正常**（[17626]({{L37}})）
- **Windows 上文件路径较长的纹理包也能显示**（[17730]({{L38}})）

### Linux、macOS 与 Windows [[en:Linux, macOS & Windows]]

- **AppImage 在 Wayland 下不再卡死**（[17399]({{L39}})）
- **VirtualGL 下 3D 视图保持正常绘制**（[17508]({{L40}})）
- **OrcaSlicer 未运行时，macOS 上的"在 OrcaSlicer 中打开"链接也能使用**（[16769]({{L41}})）
- **macOS 上"查看原因"面板布局正确**（[17366]({{L42}})）

### 打印机连接 [[en:Printer Connectivity]]

- **设备选项卡只在你打开它时才加载打印机页面**（[17580]({{L43}})）
- **耗材丝同步重新能读取 Creality SPARKX i7 上的 CFS Lite**（[17702]({{L44}})）

## 🧰 平台与构建 [[en:🧰 Platform & Build]]

- **从源代码构建重新可用**（[17742]({{L45}})、[17743]({{L46}})、[17725]({{L47}})、[17596]({{L48}})、[17601]({{L49}})）

## 🖨️ 打印机与耗材丝配置 [[en:🖨️ Printer & Filament Profiles]]

### 配置更新与修复 [[en:Profile Updates & Fixes]]

- **Prusa CORE One 预设在合适的悬垂处降速**（[17605]({{L50}})）
- **Snapmaker U1 的横杆间隙改用 Snapmaker 官方测量值**（[17276]({{L51}})、[17099]({{L52}})）
- **AnkerMake M5 打印机显示正确的打印时间**（[17548]({{L53}})）

## 🗪 本地化 [[en:🗪 Localization]]

- 全部 22 种语言都翻译了 2.5.2 中的所有新字符串，由 @HanifKoh 完成（[7324a6f]({{L54}})）

- 韩语左右挤出机标签中的"extruder"改用与其他地方相同的译词，由 @rlarjsdn-kgw 完成（[17612]({{L55}})）

## ❤️ 支持 OrcaSlicer [[en:❤️ Support OrcaSlicer]]

> **OrcaSlicer 是、并将一直是免费的开源软件。**
>
> 每一次发布背后都有大量幕后工作：开发功能、修复错误、验证配置，并在真实的机器上测试。
>
> 如果 OrcaSlicer 帮助你把想法变成现实，请考虑支持这个项目。捐款用于支持帮助构建和维护 OrcaSlicer 的开源贡献者，以及支付服务器、开发工具、测试机器、耗材丝、打印机零件和其他基础设施等项目开支。
>
> 你的支持帮助我们为所有人持续改进 OrcaSlicer，同时让这个项目保持免费、开放、由社区驱动。
>
> **感谢你参与 OrcaSlicer 的旅程。** 🙏

<p align="center">
  <a href="{{L56}}">{{I11}}</a>
</p>
<p align="center">
  <a href="{{L57}}">{{I12}}</a>
</p>
