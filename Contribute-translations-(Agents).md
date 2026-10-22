> [!WARNING] 
如果你使用 AI 辅助翻译，请务必和它一起阅读此文档。适用任务：修订现有翻译、补充缺失词条、添加新语言。

## 读取与定位

1. 先读取根目录 `AGENTS.md`、`frontend/AGENTS.md`、`docs/TRANSLATING.md` 和涉及的 `frontend/src/locales/` 文件。
2. 将 `frontend/src/locales/en-US/` 作为词条结构基准；`zh-CN` 与 `en-US` 都必须保持完整。
3. 确定任务属于**修订译文**、**补缺**、**新语言**还是**新增 UI 词条**，仅修改相关文件。

## 按任务执行

**修订译文／补缺**

- 只修改目标语言的对应 JSON 中的字符串值；保留键名和嵌套结构。
- 对社区语言，无法可靠翻译的叶子键直接省略，由 `en-US` 回退；不要用空字符串或未经翻译的英文凑数。

**添加新语言**

1. 选规范 BCP 47 代码，例如 `fr-FR`（不使用 `auto`、下划线或重复代码）。
2. 创建 `frontend/src/locales/<code>/meta.json`，且仅包含 `code` 与 `name`：

   ```json
   {"code":"fr-FR","name":"Français"}
   ```

3. 必须创建六个文件：`common.json`、`settings.json`、`files.json`、`rules.json`、`providers.json`、`errors.json`。
4. 按 `en-US` 对应键及层级翻译；暂缺键可省略，整个命名空间暂无翻译时使用 `{}`。
5. 不修改 `src/i18n` 的语言发现逻辑、注册列表、React 入口或后端语言枚举；语言资源自动发现。

**新增 UI 词条／Rule／Provider**

- 新 UI 键先同时加入 `en-US` 和 `zh-CN`，社区语言可随后补充。
- Rule 使用 `rules:types.<type>.name` / `.description`。
- Provider 使用 `providers:<provider_type>.name`、`.accountLabel`、`.fields.<key>.label`；确有需要再补 `.createLabel`、`.help`、`.createHelp`、`.savedHelp`。
- 不把译文当作业务 ID，不按 `provider_type` 增加前端业务判断。

## 必须保持的约束

- `meta.json` 的 `code` 与目录名完全一致且唯一，`name` 为语言自称；不增加其他属性。
- JSON 仅包含对象与**非空字符串**叶子；禁止数组、数字、`null`、重复键及包含 `.` / `:` 的属性名。允许用空对象 `{}` 表示尚无译文。
- 保留每条译文中 `{{count}}`、`{{name}}`、`{{message}}` 等所有占位符及各自出现次数；可调整顺序，不改变格式指令。
- 不插入 HTML，不翻译用户数据（文件名、路径、账号、连接名、配置 key/value）或官方品牌名。
- 沿用原词典术语：connection（连接）、storage service（存储服务）、rule（规则）、preview（预览）、execute（执行）、task（任务）。
- 不为纯翻译工作改动 API、后端、页面业务逻辑、依赖或无关测试；不降低现有检查强度。

## 核对与交付

1. 静态核对全部 JSON、六个命名空间、目录代码、词条结构及占位符；可按 `en-US` 统计社区语言缺失的叶子键数。
2. **不要擅自运行** `npm ci`、测试、构建或浏览器验收；遵守仓库 `AGENTS.md` 的人工验证要求。交付用户运行的命令（在 `frontend/` 目录）：

   ```bash
   npm ci
   npm run i18n:check
   npm run check
   npm run dev
   ```

3. 提醒人工切换语言检查设置、文件工作区、规则、Provider 表单、通知、长文字、窄窗口和英文回退。CI 通过不等于界面验收通过。
4. 在交付说明中列出：目标语言、修改文件、翻译范围、尚缺词条数量、静态核对结果、用户待执行的检查、建议 Commit 信息；没有执行的命令明确写“未运行”。
5. **Commit 与 Push 分别等待用户明确批准**；不得直接 Push `main`，不得自行合并 PR。没有批准时停在工作区改动和交付说明阶段。

## 任务完成标准

目标译文已写入对应 JSON；新语言包含合法 `meta.json` 和六个命名空间；结构、占位符及回退规则未被破坏；报告如实区分静态检查与用户待执行的运行验证。
