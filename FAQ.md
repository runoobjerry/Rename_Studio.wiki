# 常见问题

[用户文档首页](https://github.com/runoobjerry/Rename_Studio/wiki/Home) · [使用帮助](https://github.com/runoobjerry/Rename_Studio/wiki/Usage-Guide) · [配置说明](https://github.com/runoobjerry/Rename_Studio/wiki/Configuration)

## 下载后无法启动

从[发布页](https://github.com/runoobjerry/Rename_Studio/releases)下载文件名带 `windows.zip` 或 `macos.zip` 的附件，并完整解压到可写目录。GitHub 自动附带的 Source code ZIP 缺少运行所需的前端页面。

发布包需要已安装的 Python 3.12 或更新版本。首次启动需要联网安装依赖。若启动器找不到 Python，可指定解释器路径。安装失败时先查看发布包中的 `.runtime/logs`。见[启动选项](https://github.com/runoobjerry/Rename_Studio/wiki/Configuration#启动选项)。

## Windows 禁止运行脚本

确认 ZIP 来自项目发布页后，在发布包目录的 PowerShell 中运行以下命令。这个选项只影响这次启动使用的 PowerShell 进程。

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Start.ps1
```

## 端口 8000 被占用

如果已经运行同一个 Rename Studio，可直接在浏览器中打开 `http://localhost:8000`。如果是另一个服务占用端口，请先正常退出该服务，再启动 Rename Studio。只关闭浏览器标签页会保留正在运行的服务。

## 移动目录或更换 Python 后无法启动

退出应用，保留 `backend/settings.json` 和自建的 `.env`。把 `.runtime/venv` 移到发布包目录之外，再启动应用重建运行环境。Windows、macOS 和不同 CPU 架构需要各自创建运行环境。

## 无法打开本地目录选择器

系统文件夹选择器需要在运行 Rename Studio 的电脑上打开桌面窗口。也可在文件来源设置中手动填写绝对路径。检查文件夹是否仍存在，以及运行应用的系统账号是否有权限访问。

## 登录窗口打不开或一直等待授权

1. 允许浏览器为 `http://localhost:8000` 打开弹窗。
2. 在设置里检查客户端信息是否已保存。OneDrive 需要支持个人 Microsoft 账号的 App ID，并登记回调地址。Google Drive 需要 Desktop app 的 Client ID 和 Client Secret，处于 Testing 状态时还应添加测试用户。见 [OneDrive 配置](https://github.com/runoobjerry/Rename_Studio/wiki/Configuration#连接-onedrive-个人账号)或 [Google Drive 配置](https://github.com/runoobjerry/Rename_Studio/wiki/Configuration#连接-google-drive)。
3. 保持主应用运行，在弹窗中完成登录。窗口关闭后，可在设置中查看授权状态。新版若仍显示「等待授权…」，可按「停止授权」后重新发起。

如果提示同一账号已授权给另一文件来源，请选用提示中的已有来源。如果应用无法读取授权状态，先检查网络并再次查看状态。

## Google Client Secret 保存后变成空白

重新打开编辑窗口时，应用会隐藏已保存的密钥。若界面显示已保存，留空即可沿用原值。更换 Client ID 或密钥并保存后，需要重新登录。

## Google Drive 隔几天就需要重新登录

如果 Google 项目设为 External 并处于 Testing，Rename Studio 使用的 Drive 权限对应的刷新令牌会在 7 天后过期。撤销授权或账号策略变化也可能使凭据失效。请重新登录，并查看 Google 项目的授权设置。见 [Google 刷新令牌说明](https://developers.google.com/identity/protocols/oauth2#expiration)。

## 云盘找不到文件夹或没有显示最新文件

应用浏览的是已授权账号的目录。先核对文件来源和账号，再点击文件列表的刷新按钮。目录仍打不开时，从路径栏回到根目录，再进入目标文件夹。

Google Drive 支持「我的云端硬盘」及其中的普通子文件夹。「与我共享」和共享云端硬盘没有独立入口。快捷方式只供查看。具有读取权限的普通子文件夹可进入浏览，已知无法重命名的项目无法选择。

## 预览失效或刷新后找不到原来的结果

预览默认保存 10 分钟。选择、规则、排序、目录、文件来源或授权变化后，请重新预览。应用重启会使已有预览失效，刷新页面只恢复可用的浏览位置。预览和执行结果没有持久化历史。

从 `v1.0.0-alpha4` 起，每次预览直接使用当前选择。旧版每批 1000 项上限和固定任务成员已移除，可以按需要调整选择后重新预览。

## 修改失败或结果待核对时怎么办

1. 界面仍显示执行进度时，等待当前操作结束。
2. 刷新对应文件来源的目录，或在本地文件管理器、相应云盘网页中核对项目的实际名称。应用可能已修改一部分文件，超时也可能发生在写入之后。
3. 确认哪些项目仍需处理后，再选择这些项目生成新预览。复核前请勿重新提交整批操作。

报告问题时可提供应用版本、错误提示和脱敏日志。请保留密钥、令牌和完整设置文件在本机。

## 可以撤销重命名吗

当前没有历史撤销功能，部分失败时已完成的改名会保留。「重置应用」只恢复应用设置，并清理额外文件来源、本地授权和当前规则。需要还原时，请根据实际文件名手动恢复，或使用自己的备份。

## 浏览器扩展找不到 Rename Studio

在同一个桌面 Chrome 或 Edge 浏览器配置文件的普通窗口中，先打开 `http://localhost:8000`，只保留一个可用的应用标签页。用已在应用中授权的云盘账号打开支持的目录。更新扩展后，按安装指南刷新应用页和云盘页。见[扩展下载与安装说明](https://github.com/runoobjerry/Rename_Studio/releases/tag/browser-v0.3.0)。
