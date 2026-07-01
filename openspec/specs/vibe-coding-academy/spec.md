# Vibe Coding Academy 规格说明

## Purpose

本规格定义 **Vibe Coding Academy / Vibe Coding 学院** MVP 的产品、内容、信息架构、国际化、视觉体验、可访问性、SEO、内容管理与验收行为。

本规格是面向实现与验收的行为契约，来源于：

- `DESIGN.md`
- `docs/plans/2026-07-01-vibe-coding-academy-design.md`
- `docs/superpowers/plans/2026-07-01-vibe-coding-academy-mvp.md`

本规格采用 OpenSpec 风格：以需求和场景描述系统应表现出的可观察行为；实现细节、任务步骤和架构取舍继续保留在设计文档与实现计划中。

## Scope

### In Scope

- 面向国际开发者的中英双语内容学院网站。
- 默认英文站点与 `/zh` 中文站点。
- Home、Academy、Build、Tools、Concepts、Playbooks、About 顶层页面。
- 内容详情页，包括课程、主线项目文章、工具页、概念页、playbook 页。
- MDX 文件驱动内容管理。
- 内容状态：`available`、`draft`、`planned`、`coming-soon`。
- 至少 5 篇首发可阅读内容。
- AI Research Notebook 作为贯穿式主线教学项目。
- Newsletter / waitlist 转化入口。
- 基础 SEO、sitemap、robots、Open Graph、canonical、hreflang。
- 响应式布局、可访问性、可验证视觉体验。

### Out of Scope

- 用户登录。
- 学习进度保存。
- 付费系统。
- 评论系统。
- 内置社区。
- 重型 CMS 后台。
- 课程视频播放系统。
- AI Research Notebook 的真实 SaaS 产品能力。
- 一次性写完整课程体系。

## Requirements

### Requirement: 产品必须清晰表达学院定位

系统必须在首页首屏清晰表达：Vibe Coding Academy 是一个帮助开发者用 AI 构建真实软件的系统学习平台。

#### Scenario: 用户首次访问英文首页

- GIVEN 用户访问 `/`
- WHEN 页面加载完成
- THEN 用户必须看到品牌名 `Vibe Coding Academy`
- AND 用户必须看到核心主张 `Build real software with AI`
- AND 用户必须看到与学习、主线项目或订阅相关的主要行动入口

#### Scenario: 用户首次访问中文首页

- GIVEN 用户访问 `/zh`
- WHEN 页面加载完成
- THEN 用户必须看到中文品牌表达 `Vibe Coding 学院` 或等价中文表达
- AND 用户必须看到核心主张 `用 AI 构建真实软件` 或等价中文表达
- AND 页面不得表现为单纯工具百科或零散 prompt 集合

### Requirement: 网站必须以 Academy 为主线，以真实项目构建为支撑

系统必须以结构化课程学院作为主形态，并通过 AI Research Notebook 的公开构建路径支撑真实项目学习。

#### Scenario: 用户从首页选择系统学习

- GIVEN 用户位于首页
- WHEN 用户点击 Academy 入口
- THEN 系统必须展示系统课程路径
- AND 课程路径必须体现从基础认知到工作流、工具链、主线项目和进阶模式的学习顺序

#### Scenario: 用户从首页选择跟随项目构建

- GIVEN 用户位于首页
- WHEN 用户点击 Build 或 Explore the Build 入口
- THEN 系统必须展示 AI Research Notebook 的项目目标、构建路线和当前内容状态
- AND 用户必须能理解主线项目与课程学习之间的关系

### Requirement: 顶层导航必须覆盖核心内容域

系统必须提供稳定的顶层导航：Academy、Build、Tools、Concepts、Playbooks、About。

#### Scenario: 用户浏览任意公共页面

- GIVEN 用户位于任意公共页面
- WHEN 用户查看页面导航
- THEN 系统必须展示 Academy、Build、Tools、Concepts、Playbooks、About 入口
- AND 导航入口必须能跳转到对应页面

#### Scenario: 用户在移动端浏览

- GIVEN 用户使用窄屏设备访问站点
- WHEN 用户打开导航
- THEN 系统必须提供可用的移动导航
- AND 每个导航项必须具备足够的触控区域
- AND 导航不得造成横向滚动

### Requirement: 国际化必须支持英文默认与中文完整切换

系统必须以英文作为默认语言，并提供 `/zh` 中文版本。中英文页面应使用共享英文 slug。

#### Scenario: 用户访问默认语言站点

- GIVEN 用户访问 `/academy`
- WHEN 页面加载完成
- THEN 系统必须展示英文内容
- AND URL 不得包含 `/en` 前缀

#### Scenario: 用户访问中文语言站点

- GIVEN 用户访问 `/zh/academy`
- WHEN 页面加载完成
- THEN 系统必须展示中文内容
- AND 中文 URL 必须保留英文 slug 结构

#### Scenario: 用户切换语言

- GIVEN 用户位于一个有对应本地化版本的页面
- WHEN 用户点击语言切换控件
- THEN 系统必须跳转到同一内容的另一语言版本
- AND 如果对应内容尚不存在，系统应提供可理解的降级页面或返回对应语言的目录页

### Requirement: 内容必须由 MDX 文件驱动

系统必须从仓库内 MDX 文件读取课程、工具、概念、playbook 和主线项目内容。

#### Scenario: 系统读取已发布内容

- GIVEN 一个 MDX 文件 frontmatter 中 `status` 为 `available`
- WHEN 系统生成列表页或详情页
- THEN 该内容必须可被公开浏览
- AND 列表页必须显示标题、描述、状态、难度或类型等必要元信息

#### Scenario: 系统读取草稿内容

- GIVEN 一个 MDX 文件 frontmatter 中 `status` 为 `draft`
- WHEN 系统生成公开页面
- THEN 该内容不得出现在公开列表页中
- AND 直接访问该内容路径时不得展示草稿正文

#### Scenario: 系统读取计划中内容

- GIVEN 一个内容条目状态为 `planned` 或 `coming-soon`
- WHEN 用户在目录或 roadmap 中看到该条目
- THEN 系统必须清晰标记其状态
- AND 系统不得让用户误以为该内容已经完整发布

### Requirement: 内容元数据必须可支撑目录、关联与 SEO

每篇 MDX 内容必须具备可验证 frontmatter，以支撑列表、详情、关联内容与 SEO。

#### Scenario: 内容文件具备完整元数据

- GIVEN 一个公开内容 MDX 文件
- WHEN 系统解析 frontmatter
- THEN frontmatter 必须包含 `title`、`description`、`locale`、`slug`、`type`、`section`、`status`、`order`、`updatedAt`
- AND 课程内容必须包含 `module`
- AND 可选关联字段必须能表达相关 concepts、tools、playbooks

#### Scenario: 内容元数据非法

- GIVEN 一个 MDX 文件缺少必要 frontmatter 或字段值非法
- WHEN 系统构建站点
- THEN 构建过程必须失败或输出明确错误
- AND 系统不得静默发布结构错误的内容

### Requirement: Academy 必须呈现系统课程结构

Academy 页面必须展示完整课程体系，并区分已发布、计划中和即将推出内容。

#### Scenario: 用户访问 Academy 页面

- GIVEN 用户访问 `/academy` 或 `/zh/academy`
- WHEN 页面加载完成
- THEN 页面必须展示 Foundations、Workflow、Tools、Build AI Research Notebook、Advanced Patterns 或等价模块结构
- AND 用户必须能识别推荐学习路径

#### Scenario: 用户查看课程卡片

- GIVEN 用户位于 Academy 页面
- WHEN 用户查看课程卡片
- THEN 卡片必须展示课程标题、简介、状态、难度或模块信息
- AND 已发布课程必须可点击进入详情页

### Requirement: Build 页面必须呈现 AI Research Notebook 主线项目

Build 页面必须解释 AI Research Notebook 的产品目标、教学价值、构建路线图和当前进度。

#### Scenario: 用户访问 Build 页面

- GIVEN 用户访问 `/build` 或 `/zh/build`
- WHEN 页面加载完成
- THEN 用户必须看到 AI Research Notebook 的一句话定义
- AND 用户必须看到项目构建路线图
- AND 用户必须看到已发布或计划中的构建内容

#### Scenario: 用户理解主线项目差异化

- GIVEN 用户阅读 Build 页面
- WHEN 用户查看项目介绍
- THEN 系统必须表达该项目面向开发者和知识工作者
- AND 系统必须表达该项目强调深度研究、技术学习和构建过程透明

### Requirement: Tools 页面必须按能力地图组织工具内容

Tools 页面必须帮助用户理解工具适用场景，而不是堆砌工具名称。

#### Scenario: 用户访问 Tools 页面

- GIVEN 用户访问 `/tools` 或 `/zh/tools`
- WHEN 页面加载完成
- THEN 系统必须展示 Claude Code、Codex、Trae、Hermes、openclaw、zcode 等工具入口或状态卡片
- AND 页面必须解释工具选择或组合方式
- AND coming soon 工具必须清晰标记

#### Scenario: 用户访问工具详情页

- GIVEN 用户打开某个工具详情页
- WHEN 内容加载完成
- THEN 页面应说明该工具解决什么问题、适合什么场景、不适合什么场景、基础使用路径、常见坑和推荐工作流

### Requirement: Concepts 页面必须作为概念词典

Concepts 页面必须以概念解释和关联学习为主，不得变成冗长博客集合。

#### Scenario: 用户访问概念列表

- GIVEN 用户访问 `/concepts` 或 `/zh/concepts`
- WHEN 页面加载完成
- THEN 系统必须展示 MCP、ACP、skills、OpenSpec、superpowers、loop engineering、Harness engineering 等概念入口或计划状态
- AND 概念必须按基础、工作流、工具协议或工程实践等逻辑分组

#### Scenario: 用户访问概念详情页

- GIVEN 用户打开某个概念详情页
- WHEN 内容加载完成
- THEN 页面必须解释该概念是什么、为什么重要、什么时候使用、在 AI Research Notebook 中的例子和相关课程

### Requirement: Playbooks 页面必须提供可复用工作流

Playbooks 页面必须提供面向开发者实际操作的工作流模板。

#### Scenario: 用户访问 Playbooks 页面

- GIVEN 用户访问 `/playbooks` 或 `/zh/playbooks`
- WHEN 页面加载完成
- THEN 系统必须展示 spec、debug、review、verification、shipping 等可复用工作流入口或计划状态
- AND 用户必须能理解每个 playbook 的适用场景

#### Scenario: 用户访问 playbook 详情页

- GIVEN 用户打开某个 playbook 详情页
- WHEN 内容加载完成
- THEN 页面必须包含适用场景、输入、步骤、可复制 prompt 或命令、验收方式、常见失败模式和关联课程

### Requirement: About 页面必须承担信任与转化职责

About 页面必须解释项目愿景、作者/品牌方向、订阅入口和未来课程或社群可能性。

#### Scenario: 用户访问 About 页面

- GIVEN 用户访问 `/about` 或 `/zh/about`
- WHEN 页面加载完成
- THEN 用户必须能理解为什么做 Vibe Coding Academy
- AND 用户必须看到订阅或 waitlist 入口
- AND 页面可以预告未来课程、训练营、社群或工具，但不得暗示 MVP 已提供这些能力

### Requirement: 首页必须包含明确转化路径

首页必须提供 Start Learning、Follow the Build、Subscribe for Updates 三类核心行动路径或等价表达。

#### Scenario: 用户希望开始学习

- GIVEN 用户位于首页
- WHEN 用户点击 Start Learning
- THEN 系统必须进入 Academy 页面

#### Scenario: 用户希望跟随项目构建

- GIVEN 用户位于首页
- WHEN 用户点击 Follow the Build 或 Explore the Build
- THEN 系统必须进入 Build 页面

#### Scenario: 用户希望订阅更新

- GIVEN 用户位于首页或 About 页面
- WHEN 用户点击订阅入口
- THEN 系统必须提供 newsletter、waitlist 或邮件订阅方式
- AND 如果尚未选择正式 provider，系统必须提供明确的临时替代方式

### Requirement: 视觉风格必须体现清晰工程学院与轻 AI 未来感

系统 UI 必须呈现专业、清晰、克制、工程化、学院感，并带有轻微 AI-native 点缀。

#### Scenario: 用户访问首页

- GIVEN 用户访问首页
- WHEN 页面渲染完成
- THEN 页面必须呈现结构化布局、清晰视觉层级和可信的工程感
- AND 页面不得呈现泛 AI 营销站的夸张视觉

#### Scenario: 系统使用品牌视觉元素

- GIVEN 页面包含 hero、roadmap 或文章元信息区域
- WHEN 页面展示视觉装饰
- THEN 系统应使用 `workflow trace` 动线或等价视觉语言表达 `idea -> spec -> tasks -> code -> verification -> ship`
- AND 该视觉元素不得干扰阅读

### Requirement: 设计 token 必须约束颜色、字体、间距与状态

系统必须使用可维护的设计 token 或等价 Tailwind 主题约束，避免在组件中散落任意视觉值。

#### Scenario: 开发者实现新组件

- GIVEN 开发者创建新的 UI 组件
- WHEN 组件需要颜色、间距、字号或状态样式
- THEN 组件应优先使用既有 token 或 Tailwind 主题值
- AND 不应在多个组件中重复硬编码相同视觉值

#### Scenario: 内容状态显示

- GIVEN 内容状态为 `available`、`planned`、`coming-soon` 或 `draft`
- WHEN 状态 badge 渲染
- THEN 每种状态必须有一致的视觉表达
- AND `available/verified` 应使用成功语义，`planned/in-progress` 应使用警示或进度语义

### Requirement: 页面必须具备良好阅读体验

系统必须保证文章页和内容详情页在桌面与移动端都适合长文阅读。

#### Scenario: 用户阅读英文文章

- GIVEN 用户打开英文文章详情页
- WHEN 页面加载完成
- THEN 正文行长应控制在适合阅读的范围内
- AND 标题、段落、列表、代码块、引用或 prompt 块必须具有清晰层级

#### Scenario: 用户阅读中文文章

- GIVEN 用户打开中文文章详情页
- WHEN 页面加载完成
- THEN 中文正文必须具备合适行距和段落间距
- AND 英文术语与中文解释必须可读且一致

### Requirement: 页面必须响应式适配主流视口

系统必须支持移动端、平板和桌面浏览，不得出现横向溢出或不可操作导航。

#### Scenario: 用户使用移动端访问首页

- GIVEN 视口宽度约为 390px
- WHEN 用户访问首页
- THEN 页面必须单列显示核心内容
- AND 导航、CTA 和语言切换必须可点击
- AND 页面不得出现横向滚动

#### Scenario: 用户使用平板访问列表页

- GIVEN 视口宽度约为 768px
- WHEN 用户访问 Academy、Tools 或 Concepts 页面
- THEN 卡片布局应合理利用屏幕宽度
- AND 内容不得过密或过宽

#### Scenario: 用户使用桌面访问文章页

- GIVEN 视口宽度约为 1440px
- WHEN 用户打开文章详情页
- THEN 正文宽度必须受到约束
- AND 辅助元信息或目录可以在不影响阅读的前提下持久展示

### Requirement: 可访问性必须达到公共内容站基本标准

系统必须以 WCAG 2.1 AA 意图设计公共页面。

#### Scenario: 用户使用键盘导航

- GIVEN 用户不使用鼠标
- WHEN 用户通过键盘浏览页面
- THEN 所有导航、卡片链接、CTA、语言切换和文章控制必须可聚焦
- AND 当前焦点必须可见

#### Scenario: 用户使用屏幕阅读器

- GIVEN 用户使用屏幕阅读器访问页面
- WHEN 页面被读取
- THEN 页面必须具备合理 heading 层级、语义化 landmark 和描述性链接文本
- AND 页面语言属性必须能区分英文与中文内容

#### Scenario: 用户偏好减少动态效果

- GIVEN 用户系统设置了 `prefers-reduced-motion: reduce`
- WHEN 页面渲染或交互发生
- THEN 系统必须减少或禁用非必要动画
- AND 不得依赖动画传达唯一状态信息

### Requirement: 交互状态必须清晰且克制

系统必须提供清晰的 hover、focus、disabled、empty、error 和 success 状态。

#### Scenario: 用户悬停或聚焦内容卡片

- GIVEN 一个可点击内容卡片
- WHEN 用户 hover 或 keyboard focus 该卡片
- THEN 系统必须提供明确反馈
- AND keyboard focus 不得只依赖阴影或位移表达

#### Scenario: 用户访问空内容分区

- GIVEN 某个分区暂时没有已发布内容
- WHEN 用户访问该分区页面
- THEN 系统必须展示 roadmap、coming soon 信息或订阅 CTA
- AND 不得显示空白页面

#### Scenario: 用户访问不存在的内容

- GIVEN 用户访问不存在的内容 URL
- WHEN 系统无法找到内容
- THEN 系统必须展示可理解的 not found 页面
- AND 页面应引导用户返回相关目录或首页

### Requirement: SEO 必须支持国际化内容发现

系统必须为公开页面生成基础 SEO 元数据，并支持中英双语关联。

#### Scenario: 系统生成页面 metadata

- GIVEN 一个公开页面或内容详情页
- WHEN 页面构建完成
- THEN 页面必须包含 title、description、canonical URL 和 Open Graph 基础信息

#### Scenario: 系统生成双语关联

- GIVEN 一个有中英双语版本的页面
- WHEN 页面 metadata 生成
- THEN 系统必须包含英文与中文版本的 alternate/hreflang 信息

#### Scenario: 搜索引擎访问站点地图

- GIVEN 搜索引擎访问 `/sitemap.xml`
- WHEN sitemap 生成
- THEN sitemap 必须包含主要公开页面和已发布内容页面
- AND 不得包含 draft 内容

### Requirement: MVP 必须包含首发内容集合

MVP 必须包含至少 5 篇可阅读首发内容，覆盖基础认知、工作流、工具选择、主线项目和验证习惯。

#### Scenario: MVP 内容发布检查

- GIVEN MVP 准备上线
- WHEN 内容清单被检查
- THEN 英文站点必须至少包含 5 个 `available` 内容条目
- AND 中文站点必须至少包含对应的 5 个 `available` 内容条目
- AND 首发内容必须包含或覆盖以下主题：What Is Vibe Coding、From Prompting to Spec-First Development、Choosing Your AI Coding Tool、AI Research Notebook: Product Definition、Verification Before Completion

### Requirement: MVP 必须明确排除未实现能力

系统不得让用户误以为登录、付费、进度、社区或真实 AI Research Notebook SaaS 能力已经可用。

#### Scenario: 用户看到未来功能预告

- GIVEN 页面提到 future cohort、community、paid course、AI Research Notebook product 或类似未来方向
- WHEN 用户阅读该区域
- THEN 系统必须以预告、roadmap 或 coming soon 的方式呈现
- AND 不得展示可操作但实际不可用的虚假入口

### Requirement: 构建与部署必须可验证

MVP 必须能通过类型检查、lint、构建和基础页面验收，为 Vercel 部署做好准备。

#### Scenario: 开发者运行质量检查

- GIVEN 项目依赖已安装
- WHEN 开发者运行 `npm run typecheck`、`npm run lint` 和 `npm run build`
- THEN 命令必须成功完成
- AND 构建不得因为内容 schema、路由或 MDX 渲染错误失败

#### Scenario: 开发者进行视觉 QA

- GIVEN MVP 页面已可本地访问
- WHEN 开发者检查约 390px、768px、1440px 三类宽度
- THEN Home、Academy、一个列表页和一个文章页必须无横向溢出
- AND 正文必须可读
- AND 移动导航必须可用
- AND focus 状态必须可见

## Non-Functional Requirements

### Performance

- 系统应优先静态生成公共内容页面。
- 系统应尽量减少客户端 JavaScript。
- 系统不应为了 MVP 引入重型运行时 CMS 或复杂状态管理。

### Maintainability

- 内容必须以文件和 frontmatter 表达，便于版本控制。
- 视觉约束必须来自设计 token 或 Tailwind 主题，而不是散落硬编码。
- 组件必须职责清晰、类型明确，并优先组合而非大型万能组件。

### Accessibility

- 公共页面应符合 WCAG 2.1 AA 意图。
- 所有关键交互必须可键盘访问。
- 触控目标应至少 44x44px。

### Internationalization

- 英文为默认站点。
- 中文必须作为完整切换版本存在。
- URL slug 使用英文，避免中文 slug 带来的分享和维护成本。

## Acceptance Checklist

- [ ] `/` 英文首页可访问。
- [ ] `/zh` 中文首页可访问。
- [ ] 顶层导航包含 Academy、Build、Tools、Concepts、Playbooks、About。
- [ ] `/academy`、`/build`、`/tools`、`/concepts`、`/playbooks`、`/about` 可访问。
- [ ] `/zh/academy`、`/zh/build`、`/zh/tools`、`/zh/concepts`、`/zh/playbooks`、`/zh/about` 可访问。
- [ ] 至少 5 篇英文首发内容可阅读。
- [ ] 至少 5 篇中文首发内容可阅读。
- [ ] `draft` 内容不公开展示。
- [ ] `planned` 和 `coming-soon` 内容状态清晰。
- [ ] AI Research Notebook 主线项目页解释产品目标、路线图和教学价值。
- [ ] Newsletter / waitlist 或临时邮件订阅入口存在。
- [ ] 页面 metadata、sitemap、robots、canonical、hreflang 可生成。
- [ ] 移动端、平板、桌面基础视觉 QA 通过。
- [ ] `npm run typecheck` 通过。
- [ ] `npm run lint` 通过。
- [ ] `npm run build` 通过。
