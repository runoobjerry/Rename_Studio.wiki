# 具体配置说明

## 本地连接

在“设置”中添加 Local Files 连接，填写连接名称和已有根目录；也可使用系统文件夹选择器。浏览受所配置根目录约束，后端进程需要相应文件系统权限。首次默认连接不可删除，其他连接可以独立添加、修改和删除。

## 启动选项

Windows 在发布包目录执行：

```powershell
.\Start.ps1
.\Start.ps1 -PythonPath 'C:\Path To Python\python.exe'
.\Start.ps1 -NoBrowser
```

macOS 使用交互式终端：

```bash
bash "/项目完整路径/Start.sh"
bash "/项目完整路径/Start.sh" --python "/Python完整路径/python3"
bash "/项目完整路径/Start.sh" --no-browser
```

发布模式固定监听 `127.0.0.1:8000`，页面为 `http://localhost:8000`，OAuth 回调为 `http://localhost:8000/auth/storage/callback`。启动器仅对后端子进程覆盖前端 Origin 和 OAuth 回调。

## 可选环境变量

复制仓库 `.env.example` 为根目录 `.env`，按需修改：

```dotenv
LOCAL_STORAGE_ROOT=D:/rename-test
FRONTEND_ORIGIN=http://localhost:5173
STORAGE_REDIRECT_URI=http://localhost:8000/auth/storage/callback
```

`LOCAL_STORAGE_ROOT` 指定首次初始化与恢复默认设置时的本地目录，不覆盖已有连接。其余两项用于开发环境；自定义开发回调时需同步 OAuth 应用注册。发布启动器使用上文固定值。

## 连接 OneDrive 个人账号

1. 在 Microsoft Entra 管理中心注册支持个人 Microsoft 账户的应用。
2. 在“身份验证”的移动和桌面应用程序配置中添加回调 `http://localhost:8000/auth/storage/callback`，启用“允许公共客户端流”。
3. 配置 Microsoft Graph 委托权限 `Files.ReadWrite` 和 `User.Read`。
4. 在应用“设置”中点击“添加连接”，选择 OneDrive，填写连接名称与 App ID 并保存。编辑该连接，点击“登录账号”完成授权；若浏览器拦截弹窗，先允许此站点打开登录窗口。OneDrive 无需客户端密钥，每个连接独立授权。
5. 在侧栏选择已连接的 OneDrive，通过文件夹、面包屑和上级按钮浏览。

当前授权使用个人账户端点、授权码流程与 PKCE，请求 `offline_access`、`Files.ReadWrite` 和 `User.Read`。断开账号会清除该连接的登录凭据并保留 App ID；重新登录可选择其他账号。云盘操作需要联网。

## 连接 Google Drive

需要自行创建 Google Desktop OAuth 客户端，并同时配置 **Client ID 和 Client Secret**：

1. 在 [Google Cloud 控制台](https://console.cloud.google.com/) 创建或选择项目，启用 **Google Drive API**。
2. 在 Google Auth platform 配置应用信息和 OAuth 同意屏幕。个人使用选择 External（外部）；处于 Testing（测试）状态时，在 Audience 的 Test users 中添加准备登录的 Google 账号。详细设置见 [Google 官方同意屏幕说明](https://developers.google.com/workspace/guides/configure-oauth-consent)。
3. 在 Data Access 中添加 `https://www.googleapis.com/auth/drive.metadata`。应用固定请求该权限，用于读取目录与名称等元数据并重命名，不读取或修改文件内容。Google 将它归为受限权限，授权仍受项目发布状态及账号策略限制，见 [Drive 权限说明](https://developers.google.com/workspace/drive/api/guides/api-specific-auth)。
4. 在 Clients 中创建 OAuth 客户端，应用类型选择 **Desktop app（桌面应用）**，下载客户端 JSON。从其中的 `installed.client_id` 和 `installed.client_secret` 取得两项值；创建步骤见 [Google 官方桌面客户端说明](https://developers.google.com/workspace/drive/api/quickstart/python#authorize_credentials_for_a_desktop_application)。
5. 在 Rename Studio“设置”中添加 Google Drive 连接，填写连接名称、Google Client ID 与 Google Client Secret，点击“保存连接”。可以先保存不完整草稿，补齐两项并保存后才能登录。
6. 编辑刚保存的连接，点击“登录账号”，在浏览器选择 Google 账号并完成授权；允许登录弹窗。应用默认回调为 `http://localhost:8000/auth/storage/callback`，授权期间保持应用运行。完成后在侧栏选择该连接。

Google Client Secret 输入框以明文显示本次输入；重新打开编辑窗口时不会回显已保存密钥，**留空保存会保留原密钥**。更改 Client ID 或密钥后需要重新登录；“退出登录”保留客户端配置，各连接独立授权。外部项目处于 Testing 时，该权限的刷新令牌会在七天后过期，届时重新登录，见 [Google 令牌有效期说明](https://developers.google.com/identity/protocols/oauth2#expiration)。

使用范围与名称约定：

- 仅支持“我的云端硬盘”及其普通子文件夹，通过根目录和文件夹 ID 导航，不支持路径字符串定位，也不提供“与我共享”独立入口或共享云端硬盘。
- 普通文件、文件夹及 Google 文档/表格/演示文稿按真实标题重命名，不生成导出扩展名；标题含句点时仍遵循前述规则的扩展名处理方式，请核对预览。
- 快捷方式仅展示，不进入、不重命名，也不修改其目标。已知不能重命名的项目不可选择，只读文件夹仍可进入浏览。
- Google 目标名区分大小写；已有同名项目可以保持不变，本次操作新产生的同目录重名会被阻止。Google 允许重名，其他客户端在检查后产生的并发变化仍可能导致冲突或部分失败。

## 状态文件

连接配置、Google 客户端密钥、刷新令牌、账号标识和应用偏好默认保存在 `backend/settings.json`，采用 v3 JSON 状态文档。它是未加密文件，含长期登录凭据，不应随发布包分发或公开分享。访问令牌仅驻留内存；详见[隐私政策](https://github.com/runoobjerry/Rename_Studio/wiki/Privacy-Policy)。

当前不读取旧版独立配置或 v1/v2 状态文档。已保存状态无效时明确报错，不静默覆盖或恢复默认值；请先保留原件和备份，再排查。不要在服务运行时手工编辑状态。

返回[用户文档首页](https://github.com/runoobjerry/Rename_Studio/wiki/Home) · [使用帮助](https://github.com/runoobjerry/Rename_Studio/wiki/Usage-Guide) · [常见问题](https://github.com/runoobjerry/Rename_Studio/wiki/FAQ)
