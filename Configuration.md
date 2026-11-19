# 配置说明

[用户文档首页](https://github.com/runoobjerry/Rename_Studio/wiki/Home) · [使用帮助](https://github.com/runoobjerry/Rename_Studio/wiki/Usage-Guide) · [常见问题](https://github.com/runoobjerry/Rename_Studio/wiki/FAQ)

在「设置」的「文件来源」中管理本地文件和云盘。`v1.0.0-alpha4` 中的入口称为「连接设置」。添加云盘前需要为相应服务创建应用并准备客户端信息。

## 本地文件

1. 在「设置」中点击「添加」，存储服务选择「本地文件」，填写名称。
2. 使用文件夹选择器选取根目录，或填写已有文件夹的绝对路径。
3. 保存后返回工作台，在左侧选择该文件来源。系统账号需要有访问目标目录的权限。

只需更换默认本地目录时，可直接在工作台点击「浏览…」。默认本地文件来源可更改目录，删除其他来源只会移除其配置和本地授权。

## 连接 OneDrive 个人账号

1. 在 [Microsoft Entra 管理中心](https://entra.microsoft.com/)注册支持个人 Microsoft 账户的应用，记下「应用程序（客户端）ID」。
2. 在应用的「身份验证」中添加「移动和桌面应用程序」平台，登记回调地址 `http://localhost:8000/auth/storage/callback`，启用「允许公共客户端流」。见 [Microsoft 回调地址说明](https://learn.microsoft.com/en-us/entra/identity-platform/reply-url)。
3. 添加 Microsoft Graph 的委派权限 `Files.ReadWrite` 和 `User.Read`。应用还会请求 `offline_access`，以便在授权有效期间续用账号。
4. 在 Rename Studio 中添加 OneDrive 文件来源，填写名称和 OneDrive App ID，保存。OneDrive 只需 App ID。
5. 编辑刚添加的文件来源，点击「登录账号」。允许浏览器打开登录窗口，使用个人 Microsoft 账号完成授权。随后在工作台左侧选择该来源。

## 连接 Google Drive

1. 在 [Google Cloud 控制台](https://console.cloud.google.com/)创建或选择项目，启用 Google Drive API。
2. 在 Google Auth platform 中配置应用及授权确认页面。个人使用时将 Audience 设为 External，处于 Testing 状态时将自己的 Google 账号加入 Test users。见 [Google 授权确认页面说明](https://developers.google.com/workspace/guides/configure-oauth-consent)。
3. 在 Data Access 中添加 `https://www.googleapis.com/auth/drive.metadata`。应用使用该权限查看目录和改名。Google 将其列为受限权限，授权还受账号和项目设置影响。见 [Google Drive 权限说明](https://developers.google.com/workspace/drive/api/guides/api-specific-auth)。
4. 在 Clients 中创建类型为 Desktop app 的客户端。从下载的 JSON 中取得 `installed.client_id` 和 `installed.client_secret`。见 [Google 桌面应用凭据说明](https://developers.google.com/workspace/drive/api/quickstart/python#authorize_credentials_for_a_desktop_application)。
5. 在 Rename Studio 中添加 Google Drive 文件来源，填写名称、Google Client ID 和 Google Client Secret 并保存。客户端信息可稍后补齐，登录前需保存两项。
6. 编辑刚添加的文件来源，点击「登录账号」，在弹窗中完成 Google 授权。随后在工作台左侧选择该来源。

只需编辑名称等配置时，可将已有密钥的输入框留空，保存时会沿用原值。输入框会明文显示本次填入的密钥。更改客户端 ID 或密钥后，请重新登录。

使用范围为「我的云端硬盘」及其普通子文件夹。Google 文档、表格和演示文稿按现有标题改名，应用不会为它们添加导出扩展名。标题中含句点时，请核对规则预览。普通子文件夹可通过列表逐级打开，Google 快捷方式只供查看。Google Drive 允许同名项目，应用会检查本次操作新产生的同名冲突。其他客户端在检查后更改目录仍可能导致部分失败。

## 云盘账号管理

同一账号出现「已授权给其他文件来源」时，请使用界面提示的已有来源。点击「退出登录」可移除应用本地保存的账号授权，客户端配置会保留。需要完全撤销应用对云盘的访问时，另在 Microsoft 或 Google 账号中移除应用授权。

## 启动选项

发布版打开 `http://localhost:8000`，云盘授权完成后返回 `http://localhost:8000/auth/storage/callback`。启动时若需指定 Python 或关闭自动开网页，可用以下选项。每行是独立的启动方式，请选择一行。

在 Windows 的 PowerShell 中进入解压后的发布包目录。

```powershell
.\Start.ps1 -PythonPath 'C:\Path To Python\python.exe'
.\Start.ps1 -NoBrowser
```

在 macOS 的终端中使用脚本的完整路径。

```bash
bash "/项目完整路径/Start.sh" --python "/Python完整路径/python3"
bash "/项目完整路径/Start.sh" --no-browser
```

启用 `-NoBrowser` 或 `--no-browser` 后，请自行在浏览器中打开 `http://localhost:8000`。如需在首次启动或重置前预先指定默认本地目录，可以在发布包根目录的 `.env` 中设置 `LOCAL_STORAGE_ROOT`。已有文件来源的目录请通过界面更改。

## 设置与凭据的备份

设置默认保存在 `backend/settings.json`，其中含未加密的云盘凭据。备份文件请留在自己控制的目录。若应用提示无法读取设置，先退出应用并保留原文件和备份，再排查或从兼容备份恢复。早期版本的独立配置及 v1/v2 状态文件不受支持。更多说明见[隐私政策](https://github.com/runoobjerry/Rename_Studio/wiki/Privacy-Policy)。
