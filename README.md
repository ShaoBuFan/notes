# Notes

我的个人学习网站，内容仅做分享，请勿商业化。

这里只放我自己写完的东西，状态如实标注，不凑数。

## 如何更新笔记

1. 在 `posts/` 文件夹里新建一个 `.md` 文件，文件名用英文小写加连字符，如 `agent-harness-runtime.md`（可以复制 `posts/_template.md` 改）。
2. 文件开头写 front matter：`title`（标题）、`date`（日期，决定排序）、`status`（已完成 / 在写 / 设计中 / 计划）、`desc`（一句话简介）、`tags`（标签）。
3. 正文用普通 Markdown 写。
4. 在 `posts/index.json` 清单里加一行新文件名（如 `"my-new-note.md"`）。
5. 提交并推送到 `master` 分支，网页会按清单静态读取 `posts/` 里的文件生成列表，点开即渲染，不需要改任何代码。（不用 GitHub API，避免未登录限流。）

文件名以下划线 `_` 开头的文件（如 `_template.md`）不会出现在列表里。

- 个人网站：https://shaobufan.github.io
- GitHub：https://github.com/ShaoBuFan

文章仅代表我当前的理解，欢迎交流。转载请注明出处，请勿用于商业用途。
