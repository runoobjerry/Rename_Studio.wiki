# 隐私政策

[项目主页](https://github.com/runoobjerry/Rename_Studio) · [开发文档索引](https://github.com/runoobjerry/Rename_Studio/blob/main/docs/README.md) · [浏览器扩展使用说明](https://github.com/runoobjerry/Rename_Studio/blob/main/docs/browser-extensions/README.md)

本页说明 Rename Studio 桌面应用（含内置本地服务与浏览器工作台）及 Rename Studio Browser 扩展如何处理数据。

## 应用处理哪些数据

- **文件元数据**：浏览、预览和重命名时，应用读取文件或文件夹的名称、路径或位置标识、项目 ID、类型（文件或文件夹）、大小、修改时间、MIME 类型和重命名权限标识。重命名时不读取或上传本地文件内容，也不下载云盘文件内容。
- **规则与操作结果**：应用在当前会话中处理规则链、预览名称和逐项执行结果，不持久化重命名历史。
- **文件来源与账号信息**：应用处理本地根目录路径、云盘应用配置（Client ID 或 AppKey、Client Secret 或 SecretKey）、云盘账号 ID、显示名称、邮箱（OneDrive 与 Google Drive）以及刷新令牌（`refresh_token`）。
- **应用偏好**：应用保存界面语言、外观主题、简洁 UI 模式（`compact_rule_editor`）以及各云盘账号绑定的默认目录。

## 数据保存在哪里

| 保存位置 | 保存内容 | 说明 |
| --- | --- | --- |
| `settings.json` | 文件来源配置、云盘应用密钥、刷新令牌、账号信息与应用偏好 | 采用 `schema_version: 3` 原子写入；发布版 Windows（及 Linux）默认位于可执行文件同级目录，macOS `.app` 默认位于 `~/Library/Application Support/Rename Studio`，也可通过 `--data-dir`、`RENAME_STUDIO_DATA_DIR` 或 `STORAGE_STATE_FILE` 指定。Unix 下以 `0600` 权限保存。 |
| 应用进程内存 | 短期访问令牌（`access_token`）、OAuth 临时会话状态（`state` 与 PKCE `code_verifier`）、目录列表缓存、预览快照与执行进度 | 仅在进程运行期间保留，进程退出或重启后清空；`access_token` 不写入磁盘。 |
| 浏览器当前标签页 `sessionStorage` | 当前选中的文件来源、各来源上次成功打开的目录位置，以及校验用的连接 `revision` 与账号 ID | 仅在当前标签页会话内生效；不保存密钥、令牌、文件选择或重命名历史。 |
| `.runtime/session.json` | 发布版单实例复用所需的本地运行实例信息 | 位于 `<data-dir>/.runtime/session.json`，正常退出时自动删除。 |
| `.runtime/logs/session-*/app.log` | 应用启停、连接与授权事件、目录读取与改名摘要、错误及排查字段 | 仅记录路由模板与摘要信息，不记录访问令牌、`client_secret`、授权码、原始文件路径、查询参数或请求体。可通过 `--no-log` 关闭文件日志；新会话启动时保留当前会话及最近 9 个已正常关闭的会话目录（共 10 个）。 |

`settings.json` 未加密各云盘的刷新令牌。后端接口不会向前端回显已保存的密钥，仅返回是否已保存的状态；在编辑连接配置时，新输入或修改的密钥当前在输入框中以明文显示。

## 数据会发送给谁

- **本机通信**：发布版默认仅在 `127.0.0.1:8000`（`http://localhost:8000`）提供服务，浏览器工作台仅与本机后端通信。应用不包含遥测、广告或第三方统计，不向项目维护者发送文件列表、配置或凭据，运行期间也不主动访问软件源或检查更新。
- **第三方云盘服务**：授权并连接云盘后，应用仅向对应服务商发送授权、目录读取和重命名所需的请求与目标名称。OneDrive 的 `Files.ReadWrite` 与百度网盘的 `netdisk` 权限在服务商侧包含文件读写能力，本应用仅用于读取目录元数据与执行重命名。

| 云盘服务 | 通信端点 | 请求的权限范围 | 读取的账号信息 |
| --- | --- | --- | --- |
| OneDrive 个人版 | `login.microsoftonline.com`、`graph.microsoft.com` | `offline_access`、`Files.ReadWrite`、`User.Read` | 账号 ID、显示名称、邮箱或 UPN |
| Google Drive | `accounts.google.com`、`oauth2.googleapis.com`、`www.googleapis.com/drive/v3` | `https://www.googleapis.com/auth/drive.metadata` | 账号 ID（`permissionId`）、显示名称、邮箱地址 |
| 百度网盘 | `pan.baidu.com` | `basic,netdisk`（校验包含 `netdisk`） | 账号 ID（`uk`）、显示名称 |

- **外部链接**：仅在用户主动点击仓库链接或访问 GitHub 页面时，浏览器才会向 GitHub 发起请求。

## 浏览器扩展

Rename Studio Browser 扩展支持 **OneDrive 个人版**（`https://onedrive.live.com`「我的文件」）和 **Google Drive**（`https://drive.google.com`「我的云端硬盘」）。

- **最小权限范围**：扩展仅申请 `scripting` 权限及显式声明的站点范围（`https://onedrive.live.com/*`、`https://drive.google.com/*`、`http://localhost/*`），运行时精确核对工作台来源（发布版 `http://localhost:8000`，开发版 `http://localhost:5173`），不申请 `all_urls`、`cookies`、`debugger`、`webRequest`、`activeTab` 或 `tabs` 权限。
- **数据处理方式**：点击云盘网页上的悬浮按钮时，扩展提取当前账号标识（OneDrive CID 或 Google 邮箱）和目录位置，并通过浏览器同源消息发送给同一浏览器中的 Rename Studio 工作台；OneDrive 网页登录态仅用于在 `onedrive.live.com` 同源内只读查询当前目录。扩展不保存账号、目录、浏览历史或原始响应，也不向 Rename Studio 传递云盘网页的 Cookie 或登录令牌。详情见[浏览器扩展许可与隐私说明](https://github.com/runoobjerry/Rename_Studio/blob/main/docs/browser-extensions/README.md#许可与隐私)。

## 如何清理数据

- **退出登录**：在存储设置中选择「退出登录」，移除该连接保存的账号信息与刷新令牌，保留已填写的 Client ID / AppKey 与密钥。
- **删除来源或重置应用**：删除对应文件来源，或在设置中使用「重置应用」，移除已添加的连接、本地保存的密钥、刷新令牌、云盘默认目录与界面偏好（默认本地连接恢复为默认配置）。
- **撤销第三方授权**：在对应的 Microsoft、Google 或百度账号授权管理页面移除本应用的访问权限。
- **清理浏览器与运行态文件**：清理应用站点的浏览器 `sessionStorage` 可清除目录浏览记忆；退出应用后，可手动删除 `<data-dir>/.runtime/logs/` 下的日志文件或 `settings.json`。
- **真实文件边界**：退出登录、删除来源或重置应用均不会删除本地或云盘中的真实文件，也不会撤销已执行的重命名。

## 许可与项目归属

本项目按 [GNU AGPL v3](https://github.com/runoobjerry/Rename_Studio/blob/main/LICENSE) 许可证发布，为独立开源项目，与 Microsoft、Google、百度等第三方服务商无官方关联。
