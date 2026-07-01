# Vibe Coding Academy

Vibe Coding Academy（Vibe Coding 学院）是一个面向全球开发者的中英双语学习平台，目标是帮助开发者系统掌握如何使用 AI 从想法构建到真实软件上线。

## 产品定位

核心主张：**Build real software with AI, from idea to production.**

网站以结构化 Academy 为主线，并通过公开构建一个真实 AI 产品 **AI Research Notebook** 来讲清楚现代 AI 辅助开发中的工作流、工具链和工程习惯。

## 当前仓库状态

当前仓库处于产品设计与规格阶段，尚未初始化 Next.js 应用代码。

已完成：

- `DESIGN.md`：UI/UX/frontend 设计源文档
- `docs/plans/2026-07-01-vibe-coding-academy-design.md`：产品设计记录
- `docs/superpowers/plans/2026-07-01-vibe-coding-academy-mvp.md`：MVP 实现计划
- `openspec/specs/vibe-coding-academy/spec.md`：中文版 SPEC 规范

## MVP 范围

第一版目标是上线一个高质量、可持续扩展的双语内容学院。

包含：

- Home
- Academy
- Build
- Tools
- Concepts
- Playbooks
- About
- MDX 文件驱动内容
- 中英双语路由：英文默认 `/`，中文 `/zh`
- 基础 SEO、sitemap、robots、canonical、hreflang
- Newsletter / waitlist CTA

暂不包含：

- 用户登录
- 学习进度
- 付费系统
- 评论系统
- 内置社区
- 重型 CMS
- AI Research Notebook 真实 SaaS 功能

## 技术方向

计划技术栈：

- Next.js App Router
- TypeScript
- MDX
- Tailwind CSS
- Vercel

## 设计与规范入口

推荐阅读顺序：

1. [`DESIGN.md`](./DESIGN.md)
2. [`openspec/specs/vibe-coding-academy/spec.md`](./openspec/specs/vibe-coding-academy/spec.md)
3. [`docs/plans/2026-07-01-vibe-coding-academy-design.md`](./docs/plans/2026-07-01-vibe-coding-academy-design.md)
4. [`docs/superpowers/plans/2026-07-01-vibe-coding-academy-mvp.md`](./docs/superpowers/plans/2026-07-01-vibe-coding-academy-mvp.md)

## 后续开发

按 `docs/superpowers/plans/2026-07-01-vibe-coding-academy-mvp.md` 的任务顺序实现 MVP。
