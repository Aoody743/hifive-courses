# 课程投稿指南

不熟悉 GitHub 文件编辑也能投稿。可以直接[建议新课程](https://github.com/Aoody743/hifive-courses/issues/new?template=new-course.yml)、[贡献教学提示词](https://github.com/Aoody743/hifive-courses/issues/new?template=teaching-prompt.yml)或[提交官方资料来源](https://github.com/Aoody743/hifive-courses/issues/new?template=official-material.yml)。表单和文件都会公开，请勿粘贴私人对话、学生信息、账号凭证或未获授权的内容。

## 添加课程

1. 搜索[课程目录](./courses)，确认同一门课还没有收录。
2. 点击 **Fork** 创建自己的副本，按 `.` 打开 GitHub 网页编辑器。把 [template](./template) 复制到 `courses/` 下，改成简短的英文目录名，如 `astronomy`。
3. 把模板中的课程信息、例题和两份提示词换成你的内容。没有官方资料时，只需以下三个文件，不建 `files/`，也不填写 `materials`。
4. 在网页编辑器中提交并推送改动，回到自己的副本，点击 **Contribute → Open pull request**，目标选择 `Aoody743/hifive-courses` 的 `main`。无需登记总表或修改主程序。

```text
courses/astronomy/
  course.json
  prompt.zh.md
  prompt.en.md
```

### 课程信息

复制 [course.json 示例](./template/course.json)，使用 UTF-8 和标准 JSON，不加注释或尾逗号。目录名是课程 ID，最多 64 个字符，以小写字母开头，只用小写字母、数字和分隔单词的连字符。保留已发布课程的 ID，旧对话和笔记才能继续关联。

| 字段 | 填写方法 |
| --- | --- |
| `zh`、`en` | 中英文课名，最长分别为 80 和 100 个字符。单年级版本可用 `Y10 ` 作前缀。 |
| `subject` | 从 `english`、`math`、`science`、`society`、`other` 选一个，决定学科筛选。 |
| `group` | 普通课程可用 `general`。其他分组为 `ap`、`stem`、`english`、`chinese`、`languages`。 |
| `grades` | 从 `Y9` 到 `Y12` 按升序列出，至少一个，不重复。跨年级课程共用一个目录。 |
| `example.zh`、`example.en` | 每种语言包含 `question` 和 `answer`，分别不超过 240 和 640 个字符。用于首页预览和练习入口。请用原创例题。 |
| `keywords` | 可选，最多 12 个搜索别名，每项最多 50 个字符。 |
| `y10Program` | 可选，仅限包含 Y10 的课程。填数字 3 或 4 可限定学制。省略时 Y10 的 AP 默认限四年制，其余两种均可。 |
| `order` | 可选，0 到 99999 的整数。一般新课省略，默认追加并按 ID 排序。 |
| `materials` | 可选，仅登记已核实且允许公开转载的官方资料。每份文件对应一个条目。 |

## 修改教学提示词

在[课程目录](./courses)打开要修改的文件，点击铅笔图标即可提议修改。也可以在自己的副本里同时编辑多个文件，再提交一个 Pull Request。

参照 [prompt.zh.md](./template/prompt.zh.md) 与 [prompt.en.md](./template/prompt.en.md) 编写。每份最多 4096 字节，两种语言的教学目标应一致。提示词和例题都是社区教学建议，不代表官方要求。

| 章节 | 建议写法 |
| --- | --- |
| 教学方式 | 写出本课的解题步骤、常见误区，以及学生卡住时怎么提示。 |
| 需要向老师确认的事项 | 需要确认的作业要求请学生核对原文。不要猜测教师偏好、评分标准或提交规则。 |
| 核心术语 | 给出常用术语、符号、目标语言对照和易混概念。 |
| 资料使用（可选） | 有官方资料时说明何时参考哪一份文件、核对什么。没有资料时省略这一节，应用会显示「暂无官方资料」。 |

请勿加入账号操作、修改平台规则、索取个人信息或调用第三方服务的指令。

## 补充官方资料

**只有公开链接或不确定转载许可时，先[提交官方来源](https://github.com/Aoody743/hifive-courses/issues/new?template=official-material.yml)。** 请提供发布机构和该机构的公开文件或发布页链接，不要复制正文或上传附件。公开可读并不意味着可转载。

已核实官方出处并确认允许公开转载、在应用中展示和供模型参考后，才可以提交正文。请在 Pull Request 中说明授权依据和适用版本。不要把自编练习、课堂笔记或未经官方确认的译文当作官方资料。

1. 在该课的 `files/` 第一层放入正文。在 `course.json` 的 `materials` 数组中为每个文件添加一个对象，字段见下表。
2. 如需在提示词中引用资料，使用 `[标题](files/guide.zh.md)` 这样的相对链接。只能引用本课程、当前语言可用的文件。改名时同步更新文件名、登记条目和链接。
3. 可以只提供一种语言的文件。另一种语言没有匹配资料时，应用会显示「暂无官方资料」。不必创建空文件、占位资料或自行补译。

| 每条资料的字段 | 填写方法 |
| --- | --- |
| `file` | 文件名，例如 `guide.zh.md`，不含 `files/` 前缀。 |
| `publisher` | 实际发布机构的全称。 |
| `source` | 指向该机构公开文件或发布页的真实 HTTPS 链接。不要使用带登录凭证或临时令牌的链接。 |

文件名用小写字母、数字和连字符，含后缀最多 80 个字符。可用 `.md` 或 `.txt`，如 `guide.zh.md`、`guide.en.txt`。无语言标记的文件会用于两种界面，仅在正文确实通用时使用。

- Markdown 首行写 `# 标题`，纯文本首行写标题，最多 100 个字符。另起一行写正文。
- 每课最多 16 份，每份最多 12 KiB，每种语言载入的资料合计最多 16 KiB。匹配的正文会随课程对话发给模型。
- 正文只作参考。请把教学指令写在提示词里。

## 检查和发布

提交后在 Pull Request 的 **Checks** 中查看格式检查结果。要先在本地检查，可在带有课程子模块的[主程序](https://github.com/Aoody743/hifive)中把课程放入 `course-library/courses/`，在主程序根目录执行 `npm ci` 和 `npm run courses:check`。

课程库维护者会审核内容、来源和授权。合并后，主程序还需更新课程子模块版本并重新构建发布，应用才会使用新内容。
