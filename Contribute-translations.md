无需会编程，也可以通过 GitHub 网页修改 Rename Studio 的翻译。AI 辅助修改请参阅 [Agents 版](https://github.com/runoobjerry/Rename_Studio/wiki/Contribute-translations-(Agents))。

## 找到要改的文件

打开 [语言文件夹](https://github.com/runoobjerry/Rename_Studio/tree/feature/i18n-support/frontend/src/locales)：

- `en-US`：英文（默认及回退语言）。
- `zh-CN`：简体中文。

每种语言都有六个翻译文件：

| 文件 | 负责的内容 |
| --- | --- |
| `common.json` | 保存、取消、加载等通用文字 |
| `settings.json` | 设置、连接、授权、重置 |
| `files.json` | 文件列表、选择、预览、执行、进度 |
| `rules.json` | 重命名规则名称、字段与说明 |
| `providers.json` | 云存储服务、账号与配置字段 |
| `errors.json` | 错误提示 |

另有 `meta.json` 用于显示语言名称。

## 修改已有翻译（不用安装软件）

1. 登录 GitHub，打开项目，点击 **Fork** 创建自己的副本；如果出现 **Copy the main branch only**，取消勾选，以便保留 `feature/i18n-support` 分支。
2. 在自己的副本中切换到 **`feature/i18n-support`** 分支，进入 `frontend/src/locales/` 下的目标语言文件夹。
3. 打开要修改的 `.json` 文件，点击铅笔图标 **Edit this file**。
4. 只修改引号中的译文，检查标点与占位符，再选择 **Commit changes** 保存到自己的分支。
5. 修改完成后创建 **Pull request（PR，合并申请）**，目标选原项目 `runoobjerry/Rename_Studio` 的 `feature/i18n-support` 分支。

例如，把 `common.json` 中的 `"save": "Save"` 翻译成法语：

```json
{
  "save": "Enregistrer"
}
```

这里的 `save` 是程序识别用的键名，**不能翻译**；只能修改右边的文字。示例只是片段，不要用它覆盖整个现有文件。

## 添加一种新语言

以下以法语 `fr-FR` 为例。在自己的 `feature/i18n-support` 分支上，使用 GitHub 的 **Add file → Create new file**，依次创建：

```text
frontend/src/locales/fr-FR/
├── meta.json
├── common.json
├── settings.json
├── files.json
├── rules.json
├── providers.json
└── errors.json
```

`meta.json` 的内容：

```json
{"code":"fr-FR","name":"Français"}
```

- `fr-FR` 换成实际的标准语言代码（如 `de-DE`），与文件夹名称完全一致；名称用该语言的本地写法。
- 参照 `en-US` 的同名文件翻译文字，**不要改动键名或层级**。
- 尚未翻译的词条可以不写，程序会显示英文；单个暂未翻译的命名空间可写成 `{}`。**六个文件必须都存在**，不要留下空字符串，也不要把英文原文原样复制成“已翻译”。
- 不需要修改语言注册表、React 页面或 Python 代码。新增语言会自动被识别。

## 提交前检查

- 文件是合法 JSON：英文双引号、逗号正确，没有注释或重复键。
- 不要修改 `{{count}}`、`{{name}}` 等花括号变量；数量也要相同。不要翻译品牌名、用户文件名、路径或账号名称。
- 译文自然简洁；检查按钮、菜单和窄窗口是否会因文字过长而难以使用。
- 新增语言须包含 `meta.json` 和全部六个命名空间文件。新增**程序词条**则要同时补齐 `en-US` 和 `zh-CN`。

懂得使用 Node.js 的贡献者，可在项目的 `frontend` 目录执行：

```bash
npm ci
npm run i18n:check
npm run check
npm run dev
```

`npm run dev` 用于在浏览器中切换语言、查看页面效果。没有本地环境也可以提交 PR，让 CI 提供基础检查反馈，但**CI 不能代替实际界面检查**；请在 PR 中说明哪些检查尚未完成。

## 提交 PR 时写清楚

按下面的简短模板填写 PR 描述：

```text
语言：fr-FR（法语）
范围：新增语言 / 修正已有翻译；涉及哪些 JSON 文件
未翻译词条：数量（不知道可写“待检查”）
检查结果：i18n:check / check / 页面检查（注明已完成或未运行）
```

如果 CI 报错，点进失败的检查查看日志，修正文件后再提交。不必为了翻译修改其他业务代码。
