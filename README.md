<div align="center">

<img src="./assets/alis-banner.jpg" width="100%" alt="ALIS / CH0334 — Windows Live Wallpaper &amp; 3D Desktop Companion" />

<br/>

# ALIS

**ALIS / CH0334 的 Windows 动态壁纸与 3D 桌宠便携体验套件**

[![Latest Release](https://img.shields.io/github/v/release/MIKUSCAT/ALIS?style=for-the-badge&color=39C5BB&labelColor=0D1D24&label=Release)](https://github.com/MIKUSCAT/ALIS/releases/latest)
[![Platform](https://img.shields.io/badge/Windows_10%2F11_x64-0D1D24?style=for-the-badge&logo=windows&logoColor=8AE6DF)](https://github.com/MIKUSCAT/ALIS/releases/latest)
[![Portable](https://img.shields.io/badge/Portable-解压即用-39C5BB?style=for-the-badge&labelColor=0D1D24)](#快速开始)
[![Fan-Made](https://img.shields.io/badge/Unofficial-Fan--Made-E12885?style=for-the-badge&labelColor=0D1D24)](#版权与免责声明)

[下载最新版](https://github.com/MIKUSCAT/ALIS/releases/latest) · [完整使用说明](./docs/usage.md) · [反馈问题](https://github.com/MIKUSCAT/ALIS/issues) · [版权说明](./NOTICE.md)

</div>

---

> 本公开仓库仅用于发布 Windows 便携体验包、使用文档、版权声明与问题反馈，核心实现源码不在此仓库公开。

## 套件内容

最新 Release 提供**两个独立运行的 Windows x64 便携包**，按需下载其一或同时使用，均自带运行库与必要资源，无需安装 Unity 或游戏客户端：

| 套件 | 压缩包 | 入口程序 | 简介 |
| :--- | :--- | :--- | :--- |
| **ALIS Pet3D** | `ALIS-Pet3D-Windows-x64-*.zip` | `ALIS Pet3D.exe` | 透明背景 3D 桌面伴侣，含专注检修台、原声陪伴与独立演出 |
| **ALIS Wallpaper** | `ALIS-Wallpaper-Windows-x64-*.zip` | `ALIS Wallpaper.exe` | 记忆大厅 Spine 动态壁纸，支持桌面穿透与沉浸互动双模式 |

### ALIS Pet3D · 3D 桌宠亮点

- **官方咖啡厅光影与通透辉光**：复刻官方三色环境光与 6.5° 透视镜头，启用 HDR 四步辉光与 Windows DWM 纯加法预乘处理——深色壁纸下光环与喷口通透明亮，纯白/浅色背景零灰雾晕边。
- **六页独立右键操作台**：单击右键唤出，分为 **专注 · 记录 · 陪伴 · 设置 · 互动 · 演出** 六页，不占用系统托盘；通过“结束今天”平滑道别并保存进度。
- **专注检修台与陪伴成长**：复用官方检修台与机械臂时间轴，支持原地开启或先飞抵保存位再展开；记录今日/近 7 天专注、实际陪伴时长、见面天数与 1～20 级羁绊成长。
- **原声字幕与口型适配**：收录 74 组、110 条已核对中文字幕的原声对白，支持羁绊解锁记忆大厅对白与语音节奏口型；支持与壁纸端轮流发声、互不抢断。
- **15 项独立演出与自然交互**：支持呼号、飞行收势、双人胜利互动、EX1～EX5、两套 Cutin、轻装待机与轨道炮、窗边陪伴等完整演出；日常待机支持鼠标视线跟随、自主喷气巡航与空闲自动降帧省电。

### ALIS Wallpaper · 动态壁纸亮点

- **桌面壁纸 / 沉浸互动双模式**：壁纸模式下保留桌面图标与鼠标穿透；切入沉浸模式可左键按住互动、看向鼠标、摸头及触发原声对白。
- **完整官方入场 & 日常轻入场**：保留官方镜头、前景特效、景深与五段原音效，可在托盘菜单随时重看、跳过或切换轻入场。
- **超宽屏构图与多语字幕**：内置自动适配、铺满屏幕、保留完整构图（带边缘模糊延展）及位置微调；字幕支持 `中文 / 日本語 / 关闭` 三档切换。
- **精细音频与托盘控制**：背景音乐、角色语音、入场音效可独立调音，支持“说话时轻压背景音乐”与“与桌宠协调发声”。

---

## 快速开始

1. 前往 [**GitHub Releases**](https://github.com/MIKUSCAT/ALIS/releases/latest) 下载需要的便携压缩包（可配合同名 `.zip.sha256` 校验完整性）。
2. 将压缩包**完整解压**到一个独立且路径简短的文件夹（例如 `D:\ALIS`），请勿直接在压缩包预览窗口中双击运行。
3. 分别双击运行：
   - 3D 桌宠：`ALIS Pet3D.exe`
   - 动态壁纸：`ALIS Wallpaper.exe`

> **注意**：不要把 `.exe` 单独拖出来运行，也不要删除同目录下的 `*_Data`、`GameAssembly.dll` / 运行库、资源目录与许可文件。升级新版时请先退出旧版，再解压到新目录运行（存档与设置会自动沿用）。

---

## 常用操作与快捷键

### ALIS Pet3D（桌宠）

| 操作 | 效果 |
| :--- | :--- |
| 左键轻点头部 / 身体 | 触发摸头爱心、连续反应表情或身体动作 |
| 按住左键拖动 | 拎起角色并播放对应原声，松手放下 |
| 单击右键 | 打开 / 收起六页独立操作台 |
| 按住右键拖动 | 自由移动桌宠窗口位置 |
| 按住中键拖动 | 旋转观察视角（检修与演出期间同样可用，松手自动回正） |
| 再次双击 `ALIS Pet3D.exe` | 唤回已在运行中的桌宠到主屏（不打断专注计时） |
| 操作台“结束今天” | 保存记录、播放道别并渐隐退出 |

### ALIS Wallpaper（动态壁纸）

| 操作 / 快捷键 | 效果 |
| :--- | :--- |
| 左键托盘图标 / `Ctrl+Alt+Shift+B` | 在桌面壁纸与沉浸互动模式间切换 |
| 右键托盘图标 / 沉浸画面右键 | 打开控制菜单（音量、字幕、入场、构图、自启动） |
| `Ctrl+Alt+Shift+S` | 开关开机自启动 |
| `Ctrl+Alt+Shift+Q` | 退出动态壁纸 |
| `T` | 沉浸模式下单独开关背景音乐 |
| `Esc` | 沉浸模式下返回桌面壁纸（菜单打开时先关闭菜单） |

---

## 常见问题

<details>
<summary><b>运行环境有什么要求？</b></summary>

- Windows 10 / Windows 11 64 位系统
- 支持 DirectX 11 的显卡与正常安装的显卡驱动
- 无需安装 Unity、Python 或游戏客户端

</details>

<details>
<summary><b>双击 exe 没反应，或者提示 Windows 安全确认？</b></summary>

1. 请确认已经**完整解压**整个 ZIP，而不是在压缩软件里直接双击，且没有单独移动 `.exe`。
2. 建议将壁纸解压到较短目录（如 `D:\ALIS`），避免多层嵌套文件夹触发 Windows 默认路径长度限制。
3. 首次运行未签名的独立程序时，Windows Defender SmartScreen 可能会提示安全确认；请核对文件来自本仓库 Releases 且 `.zip.sha256` 校验一致后再允许运行。

</details>

<details>
<summary><b>升级版本或更换电脑时，陪伴与专注记录会丢失吗？</b></summary>

不会。桌宠的设置与进度保存在当前 Windows 用户目录：
`%USERPROFILE%\AppData\LocalLow\Local\ALIS Pet3D\`（`alis-pet-settings.json` 与 `alis-pet-progress.json`）。升级时只需退出旧版并运行新版即可自动继承；换电脑时在程序退出后复制上述文件即可迁移。更多细节请参阅 [完整使用说明](./docs/usage.md)。

</details>

---

## 反馈问题

如果遇到无法启动、黑屏/显示异常、动画或音频问题，欢迎在 [Issues](https://github.com/MIKUSCAT/ALIS/issues) 中反馈，并尽量附上：

- Windows 版本与显卡型号
- 下载的 Release 版本与对应套件（Pet3D / Wallpaper）
- 复现步骤、截图或相关日志

---

## 版权与免责声明

本项目为非官方粉丝向桌面工具，与 **NEXON**、**Yostar** 及《蔚蓝档案》（Blue Archive）官方无任何从属、授权或合作关系。

Release 包内包含运行所需的《蔚蓝档案》相关角色、模型、Spine、贴图、语音、音乐及文本等官方游戏资源，相关版权均归原权利方所有，不属于本项目授权范围，严禁用于商业用途或二次拆分分发。如权利方提出下架要求，将立即移除对应发布内容。

本仓库未选择开源许可证，自制文档与整理内容保留所有权利；完整声明请见 [NOTICE.md](./NOTICE.md)。
