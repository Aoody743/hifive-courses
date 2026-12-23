# HiFive Course Library

[Browse courses](./courses) · [Contributing guide](./CONTRIBUTING.md) · [Course template](./template) · [Main app](https://github.com/Aoody743/hifive) · [中文](./README.md)

Each course has its own bilingual teaching prompts and example Q&A. Once you select a course, HiFive explains things using that course's prompts. Prompts and examples are written by the community and do not represent the official requirements of any school, teacher, or exam board.

## Contributing on GitHub

| What you want to do | Open a form | Edit files directly |
| --- | --- | --- |
| Add a course that is not listed yet | [Suggest a new course](https://github.com/Aoody743/hifive-courses/issues/new?template=new-course.yml) | [Copy the three template files](./CONTRIBUTING.md#添加课程) |
| Improve how a topic is taught | [Contribute teaching prompts](https://github.com/Aoody743/hifive-courses/issues/new?template=teaching-prompt.yml) | [Edit an existing course](./CONTRIBUTING.md#修改教学提示词) |
| Add official materials | [Submit an official source](https://github.com/Aoody743/hifive-courses/issues/new?template=official-material.yml) | [Check the source and reuse permission](./CONTRIBUTING.md#补充官方资料) |

If a source and its reuse permission have not been verified, the app shows "No official materials yet". A public link is enough to submit a lead — you do not need to upload the original document.

Take [AP Microeconomics](./courses/ap-microeconomics) as an example: the course name, grades, and example are in [course.json](./courses/ap-microeconomics/course.json), while the teaching approach lives in the [Chinese prompt](./courses/ap-microeconomics/prompt.zh.md) and the [English prompt](./courses/ap-microeconomics/prompt.en.md).

All contributions are public. Do not submit student information, private notes, account credentials, unpublished exam questions, or content you are not licensed to share. After a course change passes validation and human review and is merged into the library, the main app still needs to update its course version and republish before the change takes effect.

## Course contributors

[Franky100-pig](https://github.com/Franky100-pig) contributed the honors linear algebra course and improved the bilingual teaching prompts for AP Calculus BC and AP World History.
