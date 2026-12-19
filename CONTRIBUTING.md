# 在 GitHub 上添加课程

1. 打开[课程目录](./courses)，确认没有同一门课。若已有课程，可直接在原目录中编辑提示词或补充资料。
2. 点击 **Fork**，在自己的副本中按键盘上的 `.` 打开 GitHub 网页编辑器。复制整个 [template](./template) 到 `courses/` 下，重命名为简短的英文 ID，例如 `astronomy`。也可以通过 **Add file → Create new file** 逐个新建下方文件。
3. 改写课名、年级、示例、提示词和资料。切勿把模板中的天文内容留在别的课里。用网页编辑器的 Source Control 提交并推送改动。
4. 回到自己的副本，点 **Contribute → Open pull request**，目标选 `Aoody743/hifive-courses` 的 `main`。说明课程适用对象和资料来源，查看 Checks 中的格式检查。

```text
courses/astronomy/
  course.json
  prompt.zh.md
  prompt.en.md
  files/
    guide.zh.md
    guide.en.md
```

## 课程信息

复制 [course.json 示例](./template/course.json)。用 UTF-8 和标准 JSON，不加注释或尾逗号。目录名是唯一 ID，须以小写字母开头，只用小写字母、数字及分隔单词的连字符，最多 64 个字符。发布后保留原 ID，以便旧对话和笔记找到课程。

| 字段 | 填写方法 |
| --- | --- |
| `zh`、`en` | 中英文课名，最长分别为 80 和 100 个字符。单年级版本可用 `Y10 ` 作前缀。 |
| `subject` | 从 `english`、`math`、`science`、`society`、`other` 选一个，决定学科筛选。 |
| `group` | 普通新课可用 `general`。其他分组为 `ap`、`stem`、`english`、`chinese`、`languages`。 |
| `grades` | 从 `Y9` 到 `Y12` 按升序列出，至少一个，不重复。跨年级课程共用一个目录即可。 |
| `example.zh`、`example.en` | 每种语言都包含 `question` 和 `answer`，分别不超过 240 和 640 个字符。用于首页预览和练习入口。 |
| `keywords` | 可选，最多 12 个搜索别名，每项最多 50 个字符。 |
| `y10Program` | 可选，仅限包含 Y10 的课程。填数字 3 或 4 可限定学制。省略时 Y10 的 AP 默认限四年制，其余两种均可。 |
| `order` | 可选，0 到 99999 的整数。一般新课省略，默认追加并按 ID 排序。 |

## 提示词与资料

两份 `prompt.*.md` 使用对应语言写清解题步骤、常见错误和反馈方式。每份最多 4096 字节。提示词仅用于教学，请勿加入账号操作、平台规则修改、索取个人信息或调用第三方服务的指令。

资料放在 `files/` 第一层，共 1 到 16 个文件。文件名用小写字母、数字和连字符，含后缀最多 80 个字符。支持以下形式。

- `practice.zh.md` 和 `practice.en.md` 分别用于中英文界面。每种语言至少要有一份可用资料。
- `observations.txt` 或 `notes.md` 不标语言，两种界面都会加载，可只提供一份通用文件。
- Markdown 第一行写 `# 标题`，纯文本第一行写标题。标题最多 100 字符，后面另起一行写正文。应用按文件名排序，首页展示对应语言的首份资料。
- 每份最多 12 KiB，每种语言载入的资料合计最多 16 KiB。所有匹配的资料都随课程对话发送给模型，建议只保留必要的学习内容。图片、外部链接、HTML 和脚本不用于应用内预览。

请只使用可以公开分享的内容。提交前核算例题，说明引用来源。不要上传学生个人数据、凭证或未获授权的教材和试题。

## 可选的本地检查

在带有课程子模块的[主程序](https://github.com/Aoody743/hifive)中，把你的课程目录放进 `course-library/courses/`。在主程序根目录执行 `npm ci` 和 `npm run courses:check`。只通过 GitHub 投稿可以直接看 Pull Request 的检查结果。

合并到课程库后，主程序维护者会审核版本差异、更新子模块并重新构建发布。模板本身不出现在学生的课程列表里。
