# Vibe Coding Academy MVP Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the first bilingual Next.js MVP for Vibe Coding Academy: a static-first content academy with homepage, learning architecture, MDX content, English/Chinese routes, SEO, and newsletter/waitlist CTA.

**Architecture:** Use Next.js App Router with locale-prefixed Chinese routes and English default routes. Store all educational content as MDX files under `content/en` and `content/zh`, with typed frontmatter helpers that power listing pages, detail pages, related content, and status badges.

**Tech Stack:** Next.js App Router, TypeScript, Tailwind CSS, MDX, static generation, Vercel deployment.

## Global Constraints

- Brand: Vibe Coding Academy / Vibe Coding 学院.
- Core promise: Build real software with AI, from idea to production.
- Default locale: English at `/`.
- Chinese locale: `/zh`.
- Slugs: English slugs shared across locales.
- MVP content source: MDX files in repo, no CMS.
- MVP excludes: login, payment, learning progress, comments, internal community, video platform, and real AI Research Notebook SaaS features.
- Primary navigation: Academy, Build, Tools, Concepts, Playbooks, About.
- Design source of truth: `DESIGN.md`.

---

## File Structure

Create the following project structure:

```text
app/
  [locale]/
    academy/[module]/[slug]/page.tsx
    academy/page.tsx
    build/[slug]/page.tsx
    build/page.tsx
    concepts/[slug]/page.tsx
    concepts/page.tsx
    playbooks/[slug]/page.tsx
    playbooks/page.tsx
    tools/[slug]/page.tsx
    tools/page.tsx
  about/page.tsx
  academy/[module]/[slug]/page.tsx
  academy/page.tsx
  build/[slug]/page.tsx
  build/page.tsx
  concepts/[slug]/page.tsx
  concepts/page.tsx
  layout.tsx
  not-found.tsx
  page.tsx
  playbooks/[slug]/page.tsx
  playbooks/page.tsx
  robots.ts
  sitemap.ts
  tools/[slug]/page.tsx
  tools/page.tsx
components/
  article/
  cards/
  layout/
  sections/
content/
  en/
    academy/foundations/what-is-vibe-coding.mdx
    academy/workflow/from-prompting-to-spec-first-development.mdx
    academy/workflow/verification-before-completion.mdx
    build/ai-research-notebook-product-definition.mdx
    concepts/*.mdx
    tools/choosing-your-ai-coding-tool.mdx
    tools/claude-code.mdx
    tools/codex.mdx
    tools/trae.mdx
  zh/
    ...matching slugs...
lib/
  content.ts
  i18n.ts
  seo.ts
  site.ts
styles/
  globals.css
```

If `create-next-app` creates a different route skeleton, preserve equivalent responsibilities while keeping the public routes above.

---

### Task 1: Scaffold the Next.js application shell

**Files:**
- Create: `package.json`
- Create: `next.config.mjs`
- Create: `tsconfig.json`
- Create: `postcss.config.mjs`
- Create: `tailwind.config.ts`
- Create: `app/layout.tsx`
- Create: `app/page.tsx`
- Create: `styles/globals.css`

**Interfaces:**
- Produces: runnable Next.js app with root layout and homepage placeholder.
- Produces: npm scripts `dev`, `build`, `lint`, `typecheck`.

- [ ] **Step 1: Initialize dependencies**

Run the equivalent of:

```bash
npm init -y
npm install next react react-dom @next/mdx gray-matter zod reading-time
npm install -D typescript @types/node @types/react @types/react-dom tailwindcss postcss autoprefixer eslint eslint-config-next
```

Expected: `package.json` contains dependencies and no install errors.

- [ ] **Step 2: Add scripts to `package.json`**

Use these scripts:

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "lint": "next lint",
    "typecheck": "tsc --noEmit"
  }
}
```

Expected: package scripts are available through `npm run`.

- [ ] **Step 3: Configure global app shell**

Create `app/layout.tsx` with metadata and global CSS import:

```tsx
import "../styles/globals.css";
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "Vibe Coding Academy",
  description: "Build real software with AI, from idea to production.",
};

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

Expected: the root app renders without runtime errors.

- [ ] **Step 4: Add temporary homepage**

Create `app/page.tsx`:

```tsx
export default function HomePage() {
  return <main>Vibe Coding Academy</main>;
}
```

Expected: `/` renders `Vibe Coding Academy`.

- [ ] **Step 5: Verify scaffold**

Run:

```bash
npm run typecheck
npm run build
```

Expected: both commands pass.

---

### Task 2: Add site config and i18n routing helpers

**Files:**
- Create: `lib/site.ts`
- Create: `lib/i18n.ts`
- Modify: `app/layout.tsx`

**Interfaces:**
- Produces: `locales`, `defaultLocale`, `type Locale`, `getLocalizedPath(path: string, locale: Locale): string`.
- Consumes: global route strategy from `DESIGN.md`.

- [ ] **Step 1: Add site constants**

Create `lib/site.ts`:

```ts
export const siteConfig = {
  name: "Vibe Coding Academy",
  zhName: "Vibe Coding 学院",
  description: "Build real software with AI, from idea to production.",
  url: "https://example.com",
  navigation: ["academy", "build", "tools", "concepts", "playbooks", "about"] as const,
};
```

- [ ] **Step 2: Add locale helpers**

Create `lib/i18n.ts`:

```ts
export const locales = ["en", "zh"] as const;
export type Locale = (typeof locales)[number];
export const defaultLocale: Locale = "en";

export function isLocale(value: string): value is Locale {
  return locales.includes(value as Locale);
}

export function getLocalizedPath(path: string, locale: Locale) {
  const normalized = path.startsWith("/") ? path : `/${path}`;
  return locale === defaultLocale ? normalized : `/zh${normalized === "/" ? "" : normalized}`;
}
```

- [ ] **Step 3: Keep root HTML language stable**

Do not make `app/layout.tsx` parse params. Use page-level metadata and links for localized content until a later refactor proves a nested locale layout is needed.

- [ ] **Step 4: Verify helpers**

Run:

```bash
npm run typecheck
```

Expected: TypeScript passes.

---

### Task 3: Implement MDX content model and reader

**Files:**
- Create: `lib/content.ts`
- Create: `content/en/academy/foundations/what-is-vibe-coding.mdx`
- Create: `content/zh/academy/foundations/what-is-vibe-coding.mdx`

**Interfaces:**
- Produces: `ContentStatus`, `ContentType`, `ContentMeta`, `getAllContent(locale?: Locale)`, `getContentBySlug(params)`.
- Consumes: content files under `content/{en,zh}`.

- [ ] **Step 1: Define content schema**

Create `lib/content.ts` with Zod schema fields:

```ts
import fs from "node:fs";
import path from "node:path";
import matter from "gray-matter";
import { z } from "zod";
import { type Locale, locales } from "./i18n";

export const contentStatusSchema = z.enum(["available", "draft", "planned", "coming-soon"]);
export type ContentStatus = z.infer<typeof contentStatusSchema>;

export const contentTypeSchema = z.enum(["lesson", "build", "tool", "concept", "playbook"]);
export type ContentType = z.infer<typeof contentTypeSchema>;

export const contentMetaSchema = z.object({
  title: z.string(),
  description: z.string(),
  locale: z.enum(locales),
  slug: z.string(),
  type: contentTypeSchema,
  section: z.string(),
  module: z.string().optional(),
  status: contentStatusSchema,
  level: z.enum(["beginner", "builder", "advanced"]).optional(),
  order: z.number().default(999),
  updatedAt: z.string(),
  related: z
    .object({
      concepts: z.array(z.string()).default([]),
      tools: z.array(z.string()).default([]),
      playbooks: z.array(z.string()).default([]),
    })
    .default({ concepts: [], tools: [], playbooks: [] }),
});

export type ContentMeta = z.infer<typeof contentMetaSchema> & {
  path: string;
};

const contentRoot = path.join(process.cwd(), "content");
```

- [ ] **Step 2: Add file walker and parser**

Append to `lib/content.ts`:

```ts
function walk(dir: string): string[] {
  if (!fs.existsSync(dir)) return [];
  return fs.readdirSync(dir, { withFileTypes: true }).flatMap((entry) => {
    const fullPath = path.join(dir, entry.name);
    return entry.isDirectory() ? walk(fullPath) : entry.name.endsWith(".mdx") ? [fullPath] : [];
  });
}

export function getAllContent(locale?: Locale): ContentMeta[] {
  const localeDirs = locale ? [locale] : locales;
  return localeDirs
    .flatMap((item) => walk(path.join(contentRoot, item)))
    .map((filePath) => {
      const raw = fs.readFileSync(filePath, "utf8");
      const parsed = matter(raw);
      const meta = contentMetaSchema.parse(parsed.data);
      return { ...meta, path: filePath };
    })
    .filter((item) => item.status !== "draft")
    .sort((a, b) => a.order - b.order || a.title.localeCompare(b.title));
}

export function getContentBySlug(params: {
  locale: Locale;
  section: string;
  slug: string;
  module?: string;
}) {
  const items = getAllContent(params.locale);
  return items.find(
    (item) =>
      item.section === params.section &&
      item.slug === params.slug &&
      (params.module ? item.module === params.module : true),
  );
}
```

- [ ] **Step 3: Add first English MDX file**

Create `content/en/academy/foundations/what-is-vibe-coding.mdx`:

```mdx
---
title: "What Is Vibe Coding?"
description: "Understand the core idea behind vibe coding and how it changes software development."
locale: "en"
slug: "what-is-vibe-coding"
type: "lesson"
section: "academy"
module: "foundations"
status: "available"
level: "beginner"
order: 1
updatedAt: "2026-07-01"
related:
  concepts: ["vibe-coding", "spec-first-development"]
  tools: []
  playbooks: []
---

# What Is Vibe Coding?

Vibe coding is a way of building software with AI as an active collaborator, while the human developer remains responsible for intent, judgment, architecture, and verification.

It is not about blindly accepting generated code. It is about turning ideas into specs, specs into tasks, tasks into code, and code into verified software.
```

- [ ] **Step 4: Add matching Chinese MDX file**

Create `content/zh/academy/foundations/what-is-vibe-coding.mdx`:

```mdx
---
title: "什么是 Vibe Coding？"
description: "理解 vibe coding 的核心思想，以及它如何改变软件开发。"
locale: "zh"
slug: "what-is-vibe-coding"
type: "lesson"
section: "academy"
module: "foundations"
status: "available"
level: "beginner"
order: 1
updatedAt: "2026-07-01"
related:
  concepts: ["vibe-coding", "spec-first-development"]
  tools: []
  playbooks: []
---

# 什么是 Vibe Coding？

Vibe coding 是一种把 AI 作为主动协作者的软件构建方式，但人类开发者仍然负责意图、判断、架构和验证。

它不是盲目接受 AI 生成的代码，而是把想法变成 spec，把 spec 拆成任务，把任务实现成代码，再把代码验证成可交付的软件。
```

- [ ] **Step 5: Verify content parsing**

Run:

```bash
npm run typecheck
```

Expected: TypeScript passes and the content schema has no type errors.

---

### Task 4: Build shared layout and navigation components

**Files:**
- Create: `components/layout/site-header.tsx`
- Create: `components/layout/site-footer.tsx`
- Create: `components/layout/language-switcher.tsx`
- Create: `components/cards/status-badge.tsx`
- Modify: `app/layout.tsx`

**Interfaces:**
- Produces: `SiteHeader`, `SiteFooter`, `LanguageSwitcher`, `StatusBadge`.
- Consumes: `siteConfig`, `getLocalizedPath`, `Locale`.

- [ ] **Step 1: Implement `StatusBadge`**

Create `components/cards/status-badge.tsx`:

```tsx
import type { ContentStatus } from "../../lib/content";

const labels: Record<ContentStatus, string> = {
  available: "Available",
  draft: "Draft",
  planned: "Planned",
  "coming-soon": "Coming soon",
};

export function StatusBadge({ status }: { status: ContentStatus }) {
  return <span className={`status-badge status-${status}`}>{labels[status]}</span>;
}
```

- [ ] **Step 2: Implement `LanguageSwitcher`**

Create `components/layout/language-switcher.tsx`:

```tsx
import Link from "next/link";

export function LanguageSwitcher({ currentPath = "/" }: { currentPath?: string }) {
  const normalized = currentPath.replace(/^\/zh/, "") || "/";
  return (
    <div className="language-switcher" aria-label="Language switcher">
      <Link href={normalized}>EN</Link>
      <span aria-hidden="true">/</span>
      <Link href={normalized === "/" ? "/zh" : `/zh${normalized}`}>中文</Link>
    </div>
  );
}
```

- [ ] **Step 3: Implement `SiteHeader`**

Create `components/layout/site-header.tsx`:

```tsx
import Link from "next/link";
import { siteConfig } from "../../lib/site";
import { LanguageSwitcher } from "./language-switcher";

const nav = [
  ["Academy", "/academy"],
  ["Build", "/build"],
  ["Tools", "/tools"],
  ["Concepts", "/concepts"],
  ["Playbooks", "/playbooks"],
  ["About", "/about"],
] as const;

export function SiteHeader() {
  return (
    <header className="site-header">
      <Link href="/" className="brand">
        {siteConfig.name}
      </Link>
      <nav aria-label="Primary navigation">
        {nav.map(([label, href]) => (
          <Link key={href} href={href}>{label}</Link>
        ))}
      </nav>
      <LanguageSwitcher />
    </header>
  );
}
```

- [ ] **Step 4: Implement `SiteFooter`**

Create `components/layout/site-footer.tsx`:

```tsx
import { siteConfig } from "../../lib/site";

export function SiteFooter() {
  return (
    <footer className="site-footer">
      <p>{siteConfig.name} — Build real software with AI.</p>
    </footer>
  );
}
```

- [ ] **Step 5: Wire layout**

Modify `app/layout.tsx` to render header/footer:

```tsx
import "../styles/globals.css";
import type { Metadata } from "next";
import { SiteFooter } from "../components/layout/site-footer";
import { SiteHeader } from "../components/layout/site-header";

export const metadata: Metadata = {
  title: "Vibe Coding Academy",
  description: "Build real software with AI, from idea to production.",
};

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <SiteHeader />
        {children}
        <SiteFooter />
      </body>
    </html>
  );
}
```

- [ ] **Step 6: Verify layout**

Run:

```bash
npm run typecheck
npm run build
```

Expected: both commands pass and `/` renders with header/footer.

---

### Task 5: Build homepage and section components

**Files:**
- Create: `components/sections/hero-section.tsx`
- Create: `components/sections/problem-section.tsx`
- Create: `components/sections/learning-path-section.tsx`
- Create: `components/sections/main-project-section.tsx`
- Create: `components/sections/cta-section.tsx`
- Modify: `app/page.tsx`
- Create: `app/[locale]/page.tsx`

**Interfaces:**
- Produces: English and Chinese home pages.
- Consumes: locale route convention and product copy from `docs/plans/2026-07-01-vibe-coding-academy-design.md`.

- [ ] **Step 1: Create reusable hero section**

Create `components/sections/hero-section.tsx`:

```tsx
import Link from "next/link";

export function HeroSection({ locale = "en" }: { locale?: "en" | "zh" }) {
  const isZh = locale === "zh";
  return (
    <section className="hero-section">
      <p className="eyebrow">Vibe Coding Academy</p>
      <h1>{isZh ? "用 AI 构建真实软件。" : "Build real software with AI."}</h1>
      <p className="hero-copy">
        {isZh
          ? "跟随 AI Research Notebook 的完整构建过程，系统学习 vibe coding 工作流。"
          : "Learn the workflows behind vibe coding by building an AI Research Notebook from scratch."}
      </p>
      <div className="hero-actions">
        <Link href={isZh ? "/zh/academy" : "/academy"}>Start Learning</Link>
        <Link href={isZh ? "/zh/build" : "/build"}>Explore the Build</Link>
      </div>
    </section>
  );
}
```

- [ ] **Step 2: Create remaining sections**

Create concise static components for problem, learning paths, main project, and CTA using the approved copy:

```tsx
export function ProblemSection({ locale = "en" }: { locale?: "en" | "zh" }) {
  const items = locale === "zh"
    ? ["工具很多，但缺少系统工作流", "prompt 很多，但缺少工程化方法", "demo 很多，但缺少真实项目闭环"]
    : ["Too many tools, not enough workflow.", "Too many prompts, not enough engineering.", "Too many demos, not enough production thinking."];
  return <section className="section"><h2>{locale === "zh" ? "为什么需要这个学院" : "Why this academy exists"}</h2><ul>{items.map((item) => <li key={item}>{item}</li>)}</ul></section>;
}
```

Use the same simple pattern for the other section files.

- [ ] **Step 3: Compose English homepage**

Modify `app/page.tsx`:

```tsx
import { HeroSection } from "../components/sections/hero-section";
import { ProblemSection } from "../components/sections/problem-section";

export default function HomePage() {
  return (
    <main>
      <HeroSection />
      <ProblemSection />
    </main>
  );
}
```

- [ ] **Step 4: Compose Chinese homepage**

Create `app/[locale]/page.tsx` and validate only `zh` locale:

```tsx
import { notFound } from "next/navigation";
import { HeroSection } from "../../components/sections/hero-section";
import { ProblemSection } from "../../components/sections/problem-section";

export default function LocalizedHomePage({ params }: { params: { locale: string } }) {
  if (params.locale !== "zh") notFound();
  return (
    <main>
      <HeroSection locale="zh" />
      <ProblemSection locale="zh" />
    </main>
  );
}
```

- [ ] **Step 5: Verify pages**

Run:

```bash
npm run typecheck
npm run build
```

Expected: `/` and `/zh` are statically generated.

---

### Task 6: Build listing pages for Academy, Build, Tools, Concepts, and Playbooks

**Files:**
- Create: `components/cards/content-card.tsx`
- Create: `app/academy/page.tsx`
- Create: `app/build/page.tsx`
- Create: `app/tools/page.tsx`
- Create: `app/concepts/page.tsx`
- Create: `app/playbooks/page.tsx`
- Create: matching `app/[locale]/.../page.tsx` files for Chinese routes

**Interfaces:**
- Produces: route-level list pages for each content section.
- Consumes: `getAllContent(locale)` and `ContentMeta`.

- [ ] **Step 1: Create content card**

Create `components/cards/content-card.tsx`:

```tsx
import Link from "next/link";
import type { ContentMeta } from "../../lib/content";
import { StatusBadge } from "./status-badge";

export function ContentCard({ item, href }: { item: ContentMeta; href: string }) {
  return (
    <article className="content-card">
      <div className="card-meta">
        <StatusBadge status={item.status} />
        {item.level ? <span>{item.level}</span> : null}
      </div>
      <h3><Link href={href}>{item.title}</Link></h3>
      <p>{item.description}</p>
    </article>
  );
}
```

- [ ] **Step 2: Implement one section page pattern**

Create `app/academy/page.tsx`:

```tsx
import { ContentCard } from "../../components/cards/content-card";
import { getAllContent } from "../../lib/content";

export default function AcademyPage() {
  const items = getAllContent("en").filter((item) => item.section === "academy");
  return (
    <main className="page-shell">
      <h1>Academy</h1>
      <p>Follow the systematic path from foundations to production-ready AI-assisted development.</p>
      <div className="card-grid">
        {items.map((item) => (
          <ContentCard key={`${item.module}-${item.slug}`} item={item} href={`/academy/${item.module}/${item.slug}`} />
        ))}
      </div>
    </main>
  );
}
```

- [ ] **Step 3: Repeat for Build, Tools, Concepts, and Playbooks**

Use section filters:

```ts
item.section === "build"
item.section === "tools"
item.section === "concepts"
item.section === "playbooks"
```

Use href patterns:

```ts
`/build/${item.slug}`
`/tools/${item.slug}`
`/concepts/${item.slug}`
`/playbooks/${item.slug}`
```

- [ ] **Step 4: Add Chinese listing pages**

For each Chinese route, use `getAllContent("zh")`, Chinese heading copy, and `/zh/...` hrefs.

- [ ] **Step 5: Verify route generation**

Run:

```bash
npm run typecheck
npm run build
```

Expected: all listing pages build even when some sections have no available content yet.

---

### Task 7: Build MDX detail pages

**Files:**
- Create: `components/article/article-layout.tsx`
- Create: detail route files for Academy, Build, Tools, Concepts, and Playbooks in English and Chinese.
- Modify: `next.config.mjs` if needed for MDX support.

**Interfaces:**
- Produces: static detail pages for available MDX content.
- Consumes: `getContentBySlug` and MDX source files.

- [ ] **Step 1: Configure MDX support**

Configure `next.config.mjs` with `@next/mdx`:

```js
import createMDX from "@next/mdx";

const withMDX = createMDX({ extension: /\.mdx?$/ });

/** @type {import('next').NextConfig} */
const nextConfig = {
  pageExtensions: ["js", "jsx", "md", "mdx", "ts", "tsx"],
};

export default withMDX(nextConfig);
```

- [ ] **Step 2: Create article layout**

Create `components/article/article-layout.tsx`:

```tsx
import type { ContentMeta } from "../../lib/content";
import { StatusBadge } from "../cards/status-badge";

export function ArticleLayout({ meta, children }: { meta: ContentMeta; children: React.ReactNode }) {
  return (
    <main className="article-shell">
      <header>
        <StatusBadge status={meta.status} />
        <h1>{meta.title}</h1>
        <p>{meta.description}</p>
        <p>Updated {meta.updatedAt}</p>
      </header>
      <article className="prose">{children}</article>
    </main>
  );
}
```

- [ ] **Step 3: Implement Academy detail page**

Create `app/academy/[module]/[slug]/page.tsx` that resolves the content metadata and imports/renders matching MDX. If direct dynamic MDX imports are too brittle, use a single MDX renderer library such as `next-mdx-remote/rsc` and document the choice in the file comment.

Required behavior:
- Unknown content returns `notFound()`.
- Draft content is not publicly rendered.
- Available content shows `ArticleLayout`.

- [ ] **Step 4: Implement other detail route patterns**

Repeat the same behavior for:
- `app/build/[slug]/page.tsx`
- `app/tools/[slug]/page.tsx`
- `app/concepts/[slug]/page.tsx`
- `app/playbooks/[slug]/page.tsx`
- Chinese `/zh` equivalents under `app/[locale]/...`.

- [ ] **Step 5: Verify MDX pages**

Run:

```bash
npm run typecheck
npm run build
```

Expected: `/academy/foundations/what-is-vibe-coding` and `/zh/academy/foundations/what-is-vibe-coding` build and render.

---

### Task 8: Add launch content and coming-soon roadmap data

**Files:**
- Create: launch MDX files under `content/en` and `content/zh`.
- Create: planned/coming-soon MDX placeholders for major modules, concepts, and tools.

**Interfaces:**
- Produces: at least five readable launch articles and visible roadmap cards.
- Consumes: content schema from `lib/content.ts`.

- [ ] **Step 1: Add five English launch articles**

Create available content for:
- `what-is-vibe-coding`
- `from-prompting-to-spec-first-development`
- `choosing-your-ai-coding-tool`
- `ai-research-notebook-product-definition`
- `verification-before-completion`

Each article must include:
- Clear definition or outcome.
- Why it matters.
- How it connects to AI Research Notebook.
- A verification or next-step section.

- [ ] **Step 2: Add matching Chinese launch articles**

Create matching Chinese MDX files with identical slugs and localized body copy.

- [ ] **Step 3: Add first concept pages**

Create available or coming-soon concept pages for:
- Vibe Coding
- Spec-First Development
- Context Engineering
- MCP
- Skills
- Harness Engineering

- [ ] **Step 4: Add first tool pages**

Create available or coming-soon tool pages for:
- Claude Code
- Codex
- Trae
- Hermes
- openclaw
- zcode

- [ ] **Step 5: Verify content completeness**

Run a small Node script or page build that confirms:
- At least five English `available` content items.
- At least five Chinese `available` content items.
- No mismatched slug for launch articles.

Then run:

```bash
npm run build
```

Expected: build passes and listing pages show content cards.

---

### Task 9: Add SEO, sitemap, robots, and hreflang metadata

**Files:**
- Create: `lib/seo.ts`
- Create: `app/sitemap.ts`
- Create: `app/robots.ts`
- Modify: page files to export metadata.

**Interfaces:**
- Produces: metadata helpers, sitemap, robots, canonical and alternate language links.
- Consumes: `siteConfig`, route map, and content metadata.

- [ ] **Step 1: Add SEO helper**

Create `lib/seo.ts`:

```ts
import type { Metadata } from "next";
import { siteConfig } from "./site";

export function createMetadata(input: {
  title: string;
  description: string;
  path: string;
  locale?: "en" | "zh";
}): Metadata {
  const url = `${siteConfig.url}${input.path}`;
  return {
    title: input.title === siteConfig.name ? input.title : `${input.title} | ${siteConfig.name}`,
    description: input.description,
    alternates: {
      canonical: url,
      languages: {
        en: `${siteConfig.url}${input.path.replace(/^\/zh/, "") || "/"}`,
        zh: `${siteConfig.url}/zh${input.path.replace(/^\/zh/, "") === "/" ? "" : input.path.replace(/^\/zh/, "")}`,
      },
    },
    openGraph: {
      title: input.title,
      description: input.description,
      url,
      siteName: siteConfig.name,
      locale: input.locale === "zh" ? "zh_CN" : "en_US",
      type: "website",
    },
  };
}
```

- [ ] **Step 2: Add sitemap**

Create `app/sitemap.ts` that returns static top-level routes and available content routes for both locales.

- [ ] **Step 3: Add robots**

Create `app/robots.ts`:

```ts
import type { MetadataRoute } from "next";
import { siteConfig } from "../lib/site";

export default function robots(): MetadataRoute.Robots {
  return {
    rules: { userAgent: "*", allow: "/" },
    sitemap: `${siteConfig.url}/sitemap.xml`,
  };
}
```

- [ ] **Step 4: Add metadata to major pages**

Each major page should export metadata through `createMetadata`.

- [ ] **Step 5: Verify SEO build**

Run:

```bash
npm run build
```

Expected: sitemap and robots routes are generated without errors.

---

### Task 10: Add newsletter/waitlist CTA and final styling pass

**Files:**
- Create: `components/sections/newsletter-cta.tsx`
- Modify: homepage, Build page, About page.
- Modify: `styles/globals.css`

**Interfaces:**
- Produces: low-coupling subscription CTA without custom backend.
- Consumes: provider placeholder URL or static mailto fallback.

- [ ] **Step 1: Implement CTA component**

Create `components/sections/newsletter-cta.tsx`:

```tsx
export function NewsletterCta({ locale = "en" }: { locale?: "en" | "zh" }) {
  const isZh = locale === "zh";
  return (
    <section className="newsletter-cta">
      <h2>{isZh ? "订阅后续构建过程" : "Follow the build"}</h2>
      <p>{isZh ? "获取新课程、工具指南和 AI Research Notebook 构建更新。" : "Get new lessons, tool guides, and AI Research Notebook build updates."}</p>
      <a href="mailto:hello@example.com?subject=Subscribe%20to%20Vibe%20Coding%20Academy">
        {isZh ? "邮件订阅" : "Subscribe by email"}
      </a>
    </section>
  );
}
```

Replace the mailto link with the selected newsletter provider when available.

- [ ] **Step 2: Add CTA to key pages**

Add `NewsletterCta` to:
- Home bottom.
- Build overview.
- About page.

- [ ] **Step 3: Add global styles**

In `styles/globals.css`, define:
- Color variables.
- Body typography.
- Header/footer layout.
- Hero layout.
- Card grid.
- Article width and prose readability.
- Status badge colors.
- Mobile breakpoints.

- [ ] **Step 4: Verify responsive basics**

Run the local dev server and manually inspect:
- `/`
- `/zh`
- `/academy`
- `/zh/academy`
- one English article
- one Chinese article

Expected: pages are readable on desktop and narrow viewport.

---

### Task 11: Final verification and deployment readiness

**Files:**
- Modify: `README.md`
- Modify: `.gitignore`
- Review: all created app/content files.

**Interfaces:**
- Produces: project usage docs and deploy-ready app.

- [ ] **Step 1: Add README**

Create `README.md` with:
- Project purpose.
- Tech stack.
- Local development commands.
- Content authoring guide.
- Deployment notes for Vercel.

- [ ] **Step 2: Add `.gitignore`**

Include:

```gitignore
.next
node_modules
.env*.local
.vercel
.DS_Store
```

- [ ] **Step 3: Run quality gates**

Run:

```bash
npm run typecheck
npm run lint
npm run build
```

Expected: all pass.

- [ ] **Step 4: Acceptance check**

Confirm:
- English default site is browsable.
- Chinese routes are present.
- Home, Academy, Build, Tools, Concepts, Playbooks, and About pages exist.
- At least five launch articles render.
- Coming-soon/planned content states are visible.
- Newsletter/waitlist CTA appears on key pages.
- Sitemap and robots exist.
- App can be deployed to Vercel.

---

## Self-Review

### Spec coverage
- Product positioning: covered by `DESIGN.md`, homepage task, and README task.
- Bilingual routing: covered by Tasks 2, 5, 6, 7, and 9.
- MDX content: covered by Tasks 3 and 8.
- Academy/build/tools/concepts/playbooks IA: covered by Tasks 4, 6, and 8.
- SEO and Vercel readiness: covered by Tasks 9 and 11.
- Newsletter/waitlist: covered by Task 10.
- Excluded MVP features: captured in global constraints and omitted from tasks.

### Placeholder scan
No implementation task relies on TBD behavior. The only intentionally replaceable value is `siteConfig.url` and the newsletter provider URL; both have explicit MVP-safe placeholders and replacement instructions.

### Type consistency
The plan consistently uses `Locale`, `ContentStatus`, `ContentType`, `ContentMeta`, `getAllContent`, `getContentBySlug`, `StatusBadge`, `ContentCard`, and `createMetadata` with matching names across tasks.
