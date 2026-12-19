# HiFive 课程库

[浏览课程](./courses) · [新增课程](./CONTRIBUTING.md) · [主程序](https://github.com/Aoody743/hifive)

每门课都有中英文教学提示词、首页例题和可下载的学习资料。选课后，HiFive 会在对话中使用该课的提示词和资料。这里的练习是学习示例，不代表学校的评分标准。

## 一门课里有什么

以 [AP 微观经济学](./courses/ap-microeconomics) 为例，`course.json` 决定课程如何展示，[独立提示词](./courses/ap-microeconomics/prompt.zh.md)规定教学方式、需要核对的教师要求、核心术语和资料用法，[课程资料](./courses/ap-microeconomics/files)则提供可供 AI 参考和学生阅读的练习。[AP 微积分 BC](./courses/ap-calculus-bc/prompt.zh.md) 展示了如何按题型分别指定运动问题和级数问题的参考文件。

## 参与编写

- **修改已有课程**　打开对应的课程目录，选中文件，点击 GitHub 的铅笔图标。可以只改一段讲解或一道题，提交 Pull Request 即可。
- **补充学习资料**　在该课的 `files/` 中添加 Markdown 或纯文本。比如在 [AP 微观经济学](./courses/ap-microeconomics/files) 增加一份弹性练习。
- **创建新课程**　复制[天文观测入门模板](./template)到 `courses/你的课程ID/`，按[投稿指南](./CONTRIBUTING.md)替换内容。课程 ID 用小写英文。无需修改主程序或登记总表。

## 示例目录

| 内容 | 示例 |
| --- | --- |
| 课名、年级、学科、例题 | [Y10 物理](./courses/physics-2/course.json) |
| 教学提示词 | [AP 微积分 BC 中文](./courses/ap-calculus-bc/prompt.zh.md) · [English](./courses/ap-calculus-bc/prompt.en.md) |
| 课程资料 | [税负分担练习](./courses/ap-microeconomics/files/guide.zh.md) · [Tax incidence](./courses/ap-microeconomics/files/guide.en.md) |

这里是公开仓库。请只提交本人编写或获准公开的内容，勿上传学生信息、个人笔记、账号凭证、未公开试卷或整本教材。提交后先做格式检查与人工审核。主程序更新课程版本并重新部署后，学生就能在应用内使用。
