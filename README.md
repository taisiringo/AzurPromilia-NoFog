<!-- AP_ANTI_CENSOR_LATEST:1.2.10 -->

<h1 align="center">蓝色星原 · 言音绘助手 v1.2</h1>

<p align="center">
  <strong>简中汉化　·　中文配音　·　画面调整</strong><br>
  国服 / 日服 / 台服　·　Windows 10 / 11 x64　·　免费免安装
</p>

<p align="center">
  <a href="https://yanyinhui.pages.dev/#download"><strong>下载言音绘助手 v1.2　↓　102.95 MiB</strong></a>
 　·　<a href="https://yanyinhui.pages.dev/#guide">使用指南</a>
 　·　<a href="https://yanyinhui.pages.dev/feedback/">问题反馈</a>
</p>

**1.1.3 用户**　请按助手内的强制更新提示升级到 1.2。若未能自动完成，可按下方步骤手动升级。

**1.1.2 及更早版本、旧版 TAG 和反和谐助手用户**　请到 QQ 群 **1137756117** 或 [GitHub 下载 1.2 完整包](https://github.com/taisiringo/AzurPromilia-NoFog/releases/download/gui-v1.2.10/AzurPromilia-YYH-1.2.zip)。旧版在线下载已停用，即使仍有更新按钮，也请勿反复点击。

手动升级时先关闭旧助手，保留原有资源库和备份。将 ZIP 完整解压到游戏目录外的新空文件夹，保留主程序旁的 `_internal` 文件夹。启动新版后核对版本号，重新创建助手快捷方式。

## 1.2 主要改进

- 修正日服仍在使用上一批完整汉化时，中文配音可能被误判为部分挂载的问题。汉化和中配可以分开管理。
- 改进目录识别、资源库迁移和找回、写入前备份以及异常中断后的恢复提示。确认前可展开查看修改范围。
- 优化启动核对、立绘转场和弹窗响应，修复检查窗口关闭后立即重开无响应、双击误关的问题。
- 日服、台服完整汉化包支持助手内下载。游戏版本高于适配范围时暂停资源下载。日服中配底包仍通过夸克或百度网盘导入。
- 新增[问题反馈](https://yanyinhui.pages.dev/feedback/)和[工单查询](https://yanyinhui.pages.dev/ticket/)。诊断报告可能含个人信息，请先检查。长报告可转为 TXT 附件，确认后才会上传。请勿公开报告或工单号。

**原「蓝色星原全区服反和谐助手 / 言音绘 TAG」已全面重构升级为「蓝色星原·言音绘助手 v1.2」。** 现在打开一个助手，就能切换区服、查看当前状态，按需开启或还原功能。只想调整画面或创建游戏快捷方式，可以直接使用，无需下载语言资源。

## 安全声明

**言音绘是非官方玩家工具。修改客户端文件可能触发游戏校验，也可能带来账号风险。** 请先了解所在区服的使用规则，再决定是否使用。任何人都无法保证使用后不会受到处罚。

- **游戏外操作。** 助手会检查游戏和启动器是否正在运行。它处理本地资源文件，不向游戏进程注入 DLL，不读写游戏运行内存。完成修改后可以关闭助手，无需在游玩时保持运行。
- **先检查，再确认。** 进入控制台会自动核对当前区服和目录。修改前请退出游戏和启动器。遇到未知文件或未完成的操作，请保留记录与备份，按助手提示处理。
- **联网与隐私。** 确认免费声明后，助手每次启动会联网检查程序版本。获取资源时会核验签名清单和文件摘要。游戏路径与操作记录保存在本机，助手无需游戏账号、密码或验证码。
- **下载防骗。** 助手免费。请认准[正式下载站](https://yanyinhui.pages.dev/)，核对下方的 SHA-256。中配基底包请从助手内的网盘入口获取，勿运行压缩包里的旧脚本。

## 我的区服能用哪些功能？

| 功能 | 国服 | 日服 | 台服 |
| --- | :---: | :---: | :---: |
| 角色反虚化、恢复过场图、隐藏 UID | 支持 | 支持 | 支持 |
| 创建游戏直启快捷方式 | 支持 | 支持 | 支持 |
| 简中汉化 | — | 游戏本体、可选启动器 | 游戏正文 |
| 中文配音 | — | 支持，需先汉化 | — |

画面功能可单独开关。比如拍照前隐藏左下角 UID，拍完再恢复显示，原来的镜头设置会保留。

## 界面预览

以下为 TAG 1.0 实际界面，游戏目录已隐藏。点击图片可查看原图。

| 01　选择区服 | 02　角色反虚化 |
| :---: | :---: |
| [![日服、国服和台服的区服选择页](https://raw.githubusercontent.com/taisiringo/AzurPromilia-NoFog/f355753c90556c55f7c99f4a6a25fdc59e69d418/tag-v1.0/01-regions.png)](https://raw.githubusercontent.com/taisiringo/AzurPromilia-NoFog/f355753c90556c55f7c99f4a6a25fdc59e69d418/tag-v1.0/01-regions.png) | [![控制台中独立的反虚化开关和状态检查](https://raw.githubusercontent.com/taisiringo/AzurPromilia-NoFog/f355753c90556c55f7c99f4a6a25fdc59e69d418/tag-v1.0/02-camera.png)](https://raw.githubusercontent.com/taisiringo/AzurPromilia-NoFog/f355753c90556c55f7c99f4a6a25fdc59e69d418/tag-v1.0/02-camera.png) |
| 三服分别记住游戏目录 | 单独开启或还原镜头效果 |
| **03　简中汉化** | **04　中文配音** |
| [![日服简中汉化页的资源获取、修复与启动器入口](https://raw.githubusercontent.com/taisiringo/AzurPromilia-NoFog/f355753c90556c55f7c99f4a6a25fdc59e69d418/tag-v1.0/03-language.png)](https://raw.githubusercontent.com/taisiringo/AzurPromilia-NoFog/f355753c90556c55f7c99f4a6a25fdc59e69d418/tag-v1.0/03-language.png) | [![中配页显示 164 份音频已就绪并提示先开启汉化](https://raw.githubusercontent.com/taisiringo/AzurPromilia-NoFog/f355753c90556c55f7c99f4a6a25fdc59e69d418/tag-v1.0/04-voice.png)](https://raw.githubusercontent.com/taisiringo/AzurPromilia-NoFog/f355753c90556c55f7c99f4a6a25fdc59e69d418/tag-v1.0/04-voice.png) |
| 按需下载，也可导入已有资源 | 先完成汉化，再启用中配 |
| **05　恢复过场图** | **06　隐藏 UID** |
| [![过场图页的大图预览和出现位置入口](https://raw.githubusercontent.com/taisiringo/AzurPromilia-NoFog/f355753c90556c55f7c99f4a6a25fdc59e69d418/tag-v1.0/05-art.png)](https://raw.githubusercontent.com/taisiringo/AzurPromilia-NoFog/f355753c90556c55f7c99f4a6a25fdc59e69d418/tag-v1.0/05-art.png) | [![隐藏 UID 页的独立开关与预览效果](https://raw.githubusercontent.com/taisiringo/AzurPromilia-NoFog/f355753c90556c55f7c99f4a6a25fdc59e69d418/tag-v1.0/06-uid.png)](https://raw.githubusercontent.com/taisiringo/AzurPromilia-NoFog/f355753c90556c55f7c99f4a6a25fdc59e69d418/tag-v1.0/06-uid.png) |
| 查看插画预览和出现位置 | 隐藏左下角 UID，保留网络延迟 |

## 第一次使用

1. 在[下载页](https://yanyinhui.pages.dev/#download)获取 **蓝色星原·言音绘助手-v1.2.zip**。完整解压到游戏和启动器以外的新文件夹，保留 `_internal` 目录。
2. 等游戏更新完成，退出游戏和启动器，再运行 **蓝色星原·言音绘助手.exe**。首次打开请阅读免费声明，5 秒后确认。
3. 点击顶部区服按钮。如果没有自动找到游戏，请点「手动选择游戏目录」，选择同时包含游戏主程序和对应数据文件夹的目录。
4. 进入功能页查看核对结果，确认要修改的项目后再操作。

**从原反和谐助手迁移的玩家**也请使用上面的完整包，原有游戏文件与备份请保留。

<details>
<summary><strong>如何校验下载的 ZIP？</strong></summary>

在 ZIP 所在文件夹打开 PowerShell，运行以下命令。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\蓝色星原·言音绘助手-v1.2.zip"
```

文件大小为 **107,946,637 字节**。完整 SHA-256 如下。

```text
079df00c6d96b3ae9bc42139d32ed4bd5555e954e6bac9d2a57b055172064118
```

如果结果不一致，请勿解压或运行。请重新下载，并核对是否选中了正确的 ZIP。

</details>

## 汉化与配音怎么装？

日服和台服优先使用内置轻量汉化。需要完整包时，可从资源导入页选择「助手内下载」，或导入已有 ZIP。游戏刚更新时请先等待游戏资源准备完毕，再重新核对。

只想看简体中文的玩家不需要安装中配。日服中文配音需先启用简中汉化。中配底包仅通过助手提供的夸克或百度网盘获取，直接导入完整 ZIP。已有本地音频时，先核对是否可复用。

## 常见问题

<details>
<summary><strong>游戏更新后，原来的修改失效了怎么办？</strong></summary>

先等游戏更新完成，退出游戏和启动器，回到助手点「重新检查」。日服汉化页如果出现「重新应用汉化」，按提示确认即可。遇到暂未适配的版本或未知修改，请保留记录和备份，不要用旧版文件覆盖新版本。

</details>

<details>
<summary><strong>日服提示热更资源异常，应该在哪里修复？</strong></summary>

启动日服游戏，等待更新完成。看到中央的蓝色水晶和底部的「开始旅程」后，先别进入游戏世界。点击右侧从上往下第 2 个图标，认准铃铛上方交叉的扳手与锤子。按提示完成资源检查和修复，再退出游戏与启动器，回助手重新检查。

启动器的「修复游戏」无法代替这一步。也可以在助手里打开「资源检查图解」查看位置。

</details>

<details>
<summary><strong>下载或中配操作中断了，需要重装吗？</strong></summary>

助手下载中断或重开后仍提示更新时，请从[下载站](https://yanyinhui.pages.dev/)手动获取完整包。中配操作中断时，按助手中的恢复提示继续，保留原目录与备份。

</details>

## 交流与反馈

免费交流 QQ 群 **1137756117**。请勿提供密码、验证码或远程控制权限。

需要排查时，请在助手里打开「诊断报告」，移除个人信息再提交到[问题反馈](https://yanyinhui.pages.dev/feedback/)。凭完整工单号可[查询进度和回信](https://yanyinhui.pages.dev/ticket/)，请单独保管，不要在群聊或公开 Issue 发布报告或工单号。

作者 **taisiringo**　·　[历史版本](https://github.com/taisiringo/AzurPromilia-NoFog/releases)
