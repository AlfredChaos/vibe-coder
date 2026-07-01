# Vibe Coding Academy Product Design

## Status
Approved product direction as of 2026-07-01. This document captures the product-management decisions from discovery and should guide the first implementation plan.

## Product definition
**Vibe Coding Academy** is a bilingual learning platform for developers who want to build real full-stack software with AI.

The academy teaches the workflows, tools, and engineering habits behind modern AI-assisted development through a real project: **AI Research Notebook**.

Chinese name: **Vibe Coding 学院**.

## Core promise
English: **Build real software with AI, from idea to production.**

Chinese: **用 AI 从想法构建到上线。**

Expanded promise: Learn vibe coding by building a real AI research and learning product step by step.

## Target users
Primary: Developers with real development experience who have not yet built a systematic AI-assisted development workflow.

Secondary:
- Beginners interested in vibe coding who need clear explanations.
- Advanced AI-coding users who want spec, agent, MCP, skills, loop, and harness practices.

The product should be understandable to beginners, valuable for intermediate developers, and have advanced paths for experienced users.

## Strategic shape
The selected strategy is **Academy mainline + build-in-public support**.

- Academy provides systematic learning paths.
- Build follows the real AI Research Notebook project.
- Tools, Concepts, and Playbooks support reusable knowledge.

This avoids both failure modes: a scattered blog and a tool encyclopedia.

## Main teaching project
**AI Research Notebook** is a developer-focused AI research and learning workspace.

It helps developers and knowledge workers turn scattered sources into structured understanding, study paths, and actionable conclusions.

The product is similar in broad category to NotebookLM, but differentiated by:
- Serving developers and knowledge workers more directly.
- Emphasizing deep research, technical learning, and engineering knowledge.
- Making the build process transparent as the teaching vehicle.

## Content format
The site is an academy-style learning product, not a normal tutorial blog.

The first version should launch fast and grow in public:
- Professional homepage.
- Complete content architecture and roadmap.
- A small number of high-quality launch articles.
- Continuous updates after launch.

## Top-level navigation
- Academy: systematic course paths and modules.
- Build: AI Research Notebook project roadmap and build lessons.
- Tools: Claude Code, Codex, Trae, Hermes, openclaw, zcode, and tool-combination guides.
- Concepts: MCP, ACP, skills, OpenSpec, superpowers, loop engineering, Harness engineering, and related concepts.
- Playbooks: reusable workflows for spec, debug, review, verification, and shipping.
- About: vision, author, subscription, future cohort/community direction.

## Course structure
Recommended modules:

1. **Foundations**
   - What Is Vibe Coding?
   - AI-Assisted Development vs Traditional Development
   - The New Role of Human Developers
   - From Prompting to Collaborating
   - Common Mistakes in AI Coding
   - How to Think in Specs, Tasks, and Feedback Loops

2. **Workflow**
   - Idea to Product Brief
   - Requirements Clarification with AI
   - Spec-First Development
   - Task Breakdown and Execution Loops
   - Context Engineering
   - AI-Assisted Debugging
   - AI-Assisted Code Review
   - Verification Before Completion

3. **Tools**
   - Choosing Your AI Coding Tool
   - Claude Code for Deep Codebase Work
   - Codex for Agentic Coding Workflows
   - Trae / zcode / openclaw for IDE-Native AI Workflows
   - Hermes and Workflow-Oriented AI Tools
   - When to Use MCP
   - When to Use Skills and Superpowers
   - Tool Combination Patterns

4. **Build AI Research Notebook**
   - Product Definition
   - User Stories and Scope
   - Information Architecture
   - Tech Stack: Next.js + Vercel
   - Data Model
   - Auth and User Workspace
   - Source Import
   - AI Summary Pipeline
   - Knowledge Organization
   - Question Answering
   - Study Path Generation
   - Evaluation Harness
   - Internationalization
   - Deployment
   - Observability and Iteration

5. **Advanced Patterns**
   - MCP Integration Patterns
   - ACP and Agent Communication
   - Skill-Based Workflow Design
   - OpenSpec for Requirement Changes
   - Multi-Agent Development Loops
   - Harness Engineering for AI Features
   - Building Reusable AI Coding Playbooks
   - From Solo Vibe Coding to Team Workflow

## MVP scope
The MVP is a high-quality bilingual content academy.

Must include:
- Home.
- Academy overview.
- Build overview.
- Tools overview.
- Concepts overview.
- Playbooks overview.
- About / Subscribe page.
- Detail pages for content.
- At least five launch articles.
- Coming-soon/planned content status.
- English default routes and Chinese `/zh` routes.
- Newsletter or waitlist CTA.

Must not include:
- User login.
- Learning progress.
- Paid course system.
- Comments.
- Built-in community.
- Heavy CMS.
- Video course platform.
- Real AI Research Notebook SaaS features.

## Launch content
Recommended first five articles:
1. What Is Vibe Coding?
2. From Prompting to Spec-First Development
3. Choosing Your AI Coding Tool
4. AI Research Notebook: Product Definition
5. Verification Before Completion

Recommended first concepts:
- Vibe Coding
- Spec-First Development
- Context Engineering
- MCP
- Skills
- Harness Engineering

Recommended first tools:
- Claude Code
- Codex
- Trae

Other tools may appear as coming-soon cards.

## Internationalization
- `/` is English default.
- `/zh` is Chinese.
- Use shared English slugs for both languages.
- Support SEO metadata, canonical URLs, and hreflang.
- Do not simply machine-translate; use the same structure with language-native polish.

## Content model
MVP content is MDX file driven.

Recommended frontmatter fields:
- `title`
- `description`
- `locale`
- `slug`
- `type`
- `section`
- `module`
- `status`: `available`, `draft`, `planned`, or `coming-soon`
- `level`: `beginner`, `builder`, or `advanced`
- `order`
- `updatedAt`
- `related.concepts`
- `related.tools`
- `related.playbooks`

## Technical direction
- Next.js App Router.
- TypeScript.
- MDX.
- Tailwind CSS.
- Lightweight local components or shadcn/ui where useful.
- Vercel deployment.
- Static-first content generation.
- Sitemap, robots.txt, Open Graph, canonical URLs, and hreflang.

## Visual direction
The visual style is **clear engineering academy with light AI-native accents**.

Use:
- Structured card layouts.
- Clear status badges.
- Excellent article readability.
- Copyable code and prompt blocks.
- Calm neutral palette with blue/violet/cyan accents.
- Subtle grid or gradient accents.

Avoid:
- Overly flashy AI visuals.
- Generic course-platform templates.
- Dense tool-name walls.

## Growth model
MVP conversion goal: newsletter / waitlist subscription.

Initial CTAs:
- Start Learning.
- Follow the Build.
- Subscribe for Updates.

Long-term value:
- Personal brand and content influence.
- Future course, cohort, or workshop monetization.
- Optional later paths into tools, templates, open-source examples, or community.

## Operating cadence
After MVP launch, publish weekly:
- One main Build article, or
- One tool/concept/playbook article.

Recommended long-term content mix:
- 40% main project lessons.
- 25% workflow/playbooks.
- 20% tool tutorials.
- 15% concept explanations.

## Acceptance criteria for MVP
- English default site is fully browsable.
- Chinese route structure is complete.
- Home, Academy, Build, Tools, Concepts, Playbooks, and About pages are available.
- At least five launch articles are readable.
- Coming-soon and planned content states are clear.
- Mobile navigation and article reading are usable.
- Vercel deployment is possible.
- Basic SEO metadata, sitemap, robots.txt, canonical, and hreflang are implemented.
