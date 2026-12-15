# Ed Web：隐私优先的纯前端 Ed Discussion 阅读器

[![在线使用](https://img.shields.io/badge/在线使用-app-1e5eff?style=for-the-badge)](https://monashed.secureview.tech/app/)
[![隐私](https://img.shields.io/badge/隐私-只在浏览器端-2ea44f?style=for-the-badge)](#隐私模型)
[![后端](https://img.shields.io/badge/后端-无-black?style=for-the-badge)](#公开展示版与私有-companion)
[![检查](https://img.shields.io/github/actions/workflow/status/Waldo0926/ed-web/check.yml?branch=main&style=for-the-badge&label=检查)](https://github.com/Waldo0926/ed-web/actions/workflows/check.yml)
[![文档](https://img.shields.io/badge/文档-docs.secureview.tech-1e5eff?style=for-the-badge)](https://docs.secureview.tech/zh-cn/ed-web/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

[English](README.md) · **中文**

一个隐私优先、完全在浏览器端运行的 Ed Discussion 课程论坛工具，用于抓取、整理、搜索和总结课程帖子。

线上： https://monashed.secureview.tech/app/

备用镜像（GitHub Pages）： https://waldo0926.github.io/ed-web/

![一门课的帖子按分类排列，每条有一句话结论，老师回复的帖子有标记](docs/screenshots/threads-zh.png)

本页截图是对着一个假的 Ed 接口拍的，课程、人名和帖子都是编的。带图的使用说明：[docs.secureview.tech/zh-cn/ed-web](https://docs.secureview.tech/zh-cn/ed-web/)。

## 隐私模型

这个页面是**纯静态**的，没有应用后端。具体来说：

- 你的 Ed token 只存储在当前浏览器中（`sessionStorage`，关闭标签页后即清除），并且仅会**直接发送给 Ed 官方的 `edstem.org` API**用于身份验证。它不会发送到 `monashed.secureview.tech` 或任何第三方后端。
- 抓取下来的帖子存放在浏览器的 **IndexedDB** 中，不会上传到本站。本地另外只存一个深浅色偏好（`localStorage`）。
- 页面直接从你的浏览器调用 `edstem.org/api/*`。Ed 的 API 返回 `Access-Control-Allow-Origin: *`，因此不需要经过中间代理。

这个仓库保持公开，就是为了让你可以自行核对数据流。全文搜索 `fetch(` 可以看到，请求目标只有 Ed 官方 API、Ed 的课程文件（`static.edusercontent.com`，一键下载资料时拉 PDF 用，不带 token）和应用自身的相对路径。

## 怎么用

1. 打开 https://monashed.secureview.tech/app/
2. 粘贴你的 Ed token。两种拿法，页面上都有步骤：
   - **浏览器 token**：在任意 Ed 页面的控制台里跑 `copy(localStorage.authToken)`。约 14 天过期，页面会显示还剩几天。
   - **API 令牌**：在 edstem.org/au/settings/api-tokens 生成，不过期，在那里可以随时吊销。浏览器能不能用它取决于 Ed 的跨域设置，不行的话页面会提示，换回浏览器 token 即可。
3. 勾选需要抓取的课程，然后点击「开始抓取」
4. 按分类浏览、搜索（多个词都要出现，回复也算），每篇帖子有一句话结论。正文保留排版：链接、粗体、代码块、图片和附件都能点。筛选按钮：新内容、待解答、有提醒（截止、换教室、出成绩）、老师已答、公告、有未读回复（Ed 记的未读数）、我发的、收藏
5. 想更新就点「↻ 刷新」：只重新读帖子列表，指纹（更新时间、回复数、是否已答）变了的帖子才重抓正文，平时一次刷新只有几十个请求。上次刷新之后出现的帖子和回复会标「新」或「+N 新回复」
6. 打开「课程内容」标签页，可以按模块看每门课的 lesson、完成状态、每节的 PDF 和网页附件、Ed 自己的阅读页正文，以及测验题（Ed 不给学生看答案）；上面的按钮可以只看未开始、进行中、临近截止、已截止或「有资料」的 lesson
![课程内容：每周的 lesson、完成状态、截止时间、附件、阅读正文和测验题](docs/screenshots/lessons-zh.png)

7. 点「一键下载资料」，会把这门课的 PDF、Lesson正文页里由 `edusercontent.com` 托管的附件和网页链接打成一个 zip：解压后按 Ed 页面顺序编号分周文件夹（`01 Week 1 - ...`，Week 10 不会排到 Week 2 前面），文件名就是页面上的标题。全程在浏览器里完成
8. 「导出 JSON」把全部数据存成文件，首页的「载入之前导出的 JSON」可以在另一台机器上读回来

顶栏的数字角标和侧栏的四块数字都是按课程算的：上次刷新后的新内容、待解答、有未读回复的帖子、没完成的课程内容。点一下就是对应的筛选。

## 总结是怎么做的

不用 LLM，纯规则：

- 有老师/助教回复的帖子 → 取**最后一条**教职工回复的头一两句（老师最后怎么说的），并标记「老师答」
- 没有的话 → 取第一条像样的同学回答（「同学答」），再没有就取正文第一句
- 关键词标签：截止/延期、时间地点变动、成绩发布、考试安排
- 未解答的提问和 48 小时内的新帖会单独高亮；刷新过一次之后，「新」指的就是「上次刷新之后出现的」

质量当然不如 AI 生成的摘要，但对于大量只有简短教职工回复的帖子，这已经足够帮助你快速判断是否需要打开原帖。

## 公开展示版与私有 companion

`ed-web` 同时也是我另一个私人学习工作流项目的**公开、隐私安全展示版**。

私人 companion 里还包含一些不适合连同真实课程数据一起公开的工程组件：SQLite 持久化、服务器上的定时任务、给 AI 用的只读 MCP 服务、静态 dashboard 生成，以及仅手动触发的 AI 整理。`ed-web` 里的增量同步、正文渲染和课程内容抓取用的是和 companion 一样的规则。这个公开仓库会刻意排除生产凭据、服务器地址、部署路径、原始论坛内容、私密帖子、学生信息、会议密码、签到码、token 和生成数据库。

脱敏后的整体架构与设计取舍见 **[ARCHITECTURE.zh-CN.md](ARCHITECTURE.zh-CN.md)**。

## 升级替代与相关工具

如果你平时已经在使用 AI 客户端（Claude、ChatGPT、Codex、Cursor 或 Hermes Agent），推荐使用后续演进的 **[Monash Study Kit](https://github.com/Waldo0926/monash-study-kit)**（[使用指南](https://docs.secureview.tech/zh-cn/study-kit/)）。它在这一工作流基础上补齐了 Moodle、OnTrack/Doubtfire、本地全文检索、按Token预算打包课程上下文，以及可选的学校邮箱和签到码辅助。

`ed-web` 继续作为零安装纯前端版本维护，适合只想在浏览器里快速浏览 Ed 或一键打包单门课资料的场景。

## 静态托管

全部文件（`index.html`、`app.js`、`style.css`）均为纯静态资源。`.github/workflows/pages.yml` 会在推送到 `main` 时自动将 `_site/` 发布到 GitHub Pages（`https://waldo0926.github.io/ed-web/`）；你也可以直接将这三个文件托管在 Cloudflare Pages 或任意静态空间。

## 许可证

基于 [MIT License](LICENSE) 开源。
