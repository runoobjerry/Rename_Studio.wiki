# 常见问题

## 下载源码后为什么无法启动？

启动脚本不会下载或构建前端。普通用户应下载对应系统的完整发布 ZIP，而不是 GitHub 自动生成的源码 ZIP。源码用户先按 README 的开发说明安装依赖并执行前端构建，生成完整 `frontend/dist`。

## 找不到 Python 或首次安装失败怎么办？

最低要求 Python 3.12，建议使用 3.12；发布包不包含 Python 或运行环境。首次安装依赖需要网络和可写项目目录。可通过 `-PythonPath`（Windows）或 `--python`（macOS）指定解释器；错误详情见 `.runtime/logs`。修复网络或 pip 配置后重试，不要删除用户状态。

## Windows 提示禁止运行脚本怎么办？

确认发布包可信后，可仅对本次 PowerShell 进程使用：

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Start.ps1
```

启动脚本不修改系统执行策略，也不请求管理员权限。

## 端口 8000 被占用怎么办？

若是同一项目已启动，可直接打开 `http://localhost:8000`。若是开发后端或其他项目副本，先正常退出对应服务；启动脚本不会自动换端口或终止占用程序。关闭浏览器不会停止后端。

## 无法打开目录选择器怎么办？

选择器使用后端所在电脑的桌面会话；当前正式支持 Windows 和 macOS。在连接设置中手动输入已有目录的绝对路径，并确认后端进程具有访问权限。目录已删除或权限变化时，修复配置后重试。

## 更换 Python 或移动项目后环境失效怎么办？

退出应用，将 `.runtime/venv` 移走，再启动重新创建。保留 `backend/settings.json`、用户 `.env` 与备份。不要跨 Windows/macOS 或 CPU 架构复制虚拟环境。

## 登录窗口没有打开或授权失败怎么办？

允许应用站点弹窗，保存完整配置后再点击“登录账号”。核对应用注册、账号类型和回调 `http://localhost:8000/auth/storage/callback`；授权期间保持应用运行。OneDrive 使用个人账号；Google Drive 需要 Desktop app 的 Client ID 与 Client Secret，测试状态还需配置测试用户。详见[具体配置](https://github.com/runoobjerry/Rename_Studio/wiki/Configuration)。

## Google 密钥框为什么能看到输入，保存后却是空白？

输入框以明文显示本次输入，但服务端不会回传已保存密钥。重新编辑时留空表示保留原密钥，不表示密钥未保存；更改客户端 ID 或密钥后需重新登录。草稿关闭后清空当前密钥输入。

## Google Drive 为什么过几天需要重新登录？

Google 外部 OAuth 项目处于 Testing 状态且请求本应用使用的权限时，刷新令牌七天后过期；撤销授权或账号策略也可能令凭据失效。重新登录，并核对 Google 项目配置。依据见 [Google 令牌有效期说明](https://developers.google.com/identity/protocols/oauth2#expiration)。

## 为什么有些 Google 文件不能选择，或找不到共享云端硬盘？

仅支持“我的云端硬盘”及普通子文件夹；不提供共享云端硬盘或“与我共享”的独立入口。快捷方式只展示，不进入或重命名，已知没有重命名权限的项目不可选择；只读文件夹仍可进入。导航使用文件夹 ID，不支持路径字符串定位。

## 为什么预览过期、修改配置后无法执行，或刷新后任务消失？

预览默认有效期为 10 分钟，绑定连接版本与当前文件状态，执行后不能重复使用。后端重启后预览失效；页面刷新仅恢复有效浏览位置，不恢复规则任务和旧预览。重新生成预览后再执行。

## 超过 1000 项如何继续？

应用先预览、处理首批最多 1000 项；该批结束后使用“待处理”筛选，继续选择和预览剩余项目。每批单独确认，不会自动递归处理子目录。

## 超时、部分失败或“结果未知”后可以直接重试吗？

先查询进度并核对真实文件及当前名称。请求失败不等于写入没有发生；不要盲目重放整批或回滚未知项。保留结果与日志，并在状态明确后决定后续操作。提交问题时不要包含令牌、客户端密钥或完整状态文件。

## 能撤销重命名或用重置恢复文件名吗？

目前没有历史撤销/重做功能。“恢复默认设置”清理应用连接、凭据、偏好和工作台状态，不会恢复文件名，也不会删除真实文件。操作重要数据前自行备份。

返回[用户文档首页](https://github.com/runoobjerry/Rename_Studio/wiki/Home) · [使用帮助](https://github.com/runoobjerry/Rename_Studio/wiki/Usage-Guide) · [具体配置](https://github.com/runoobjerry/Rename_Studio/wiki/Configuration) · [隐私政策](https://github.com/runoobjerry/Rename_Studio/wiki/Privacy-Policy)
