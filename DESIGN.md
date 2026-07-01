# Design

## Source of truth
- Status: Active
- Last refreshed: 2026-07-01
- Primary product surfaces: Home, Academy, Build, Tools, Concepts, Playbooks, About, bilingual content detail pages.
- Evidence reviewed: Repository is currently an empty project shell with local skills and OMX state only; no existing product UI, README, design docs, package files, or application code were present during discovery. Design review also used `.agents` skills: `frontend-design`, `visual-design-foundations`, `responsive-design`, `interaction-design`, `web-component-design`, and `design-system-patterns`.

## Brand
- Personality: Professional, calm, systematic, developer-friendly, and lightly AI-native.
- Trust signals: Clear learning paths, real project build-through, explicit verification habits, updated timestamps, difficulty levels, content status badges, and reusable playbooks.
- Avoid: Hype-heavy AI marketing, tool-name keyword stuffing, vague prompt collections, and a generic documentation-site look with no academy identity.

## Product goals
- Goals:
  - Teach developers how to build real full-stack software with AI from idea to production.
  - Use a real AI product, AI Research Notebook, as the main teaching vehicle.
  - Provide bilingual English-first and Chinese-complete content for an international audience.
  - Build personal brand and future course/cohort monetization potential through high-quality educational content.
- Non-goals:
  - No user login, paid course system, learning progress, comments, community features, or custom CMS in MVP.
  - No real SaaS implementation of AI Research Notebook in the first website MVP.
  - No exhaustive tool encyclopedia detached from project workflows.
- Success signals:
  - Visitors understand within 10 seconds that this is a systematic vibe coding academy.
  - Visitors can start from Academy, follow the Build, or subscribe for updates.
  - MVP has complete English and Chinese route structure, visible content status, and at least five high-quality launch articles.

## Personas and jobs
- Primary personas:
  - Experienced developers who have tried AI coding tools but lack a systematic workflow.
  - Beginner-friendly developers who are interested in vibe coding and need clear concepts.
  - Advanced AI-coding users who want patterns for specs, agents, MCP, skills, loops, and validation.
- User jobs:
  - Learn what vibe coding is and how it changes software development.
  - Choose and combine AI coding tools effectively.
  - Follow a realistic full-stack AI product build from product definition to deployment.
  - Reuse playbooks for spec-first development, debugging, review, and verification.
- Key contexts of use: Desktop-first developer learning, mobile reading support, international sharing, SEO discovery, and newsletter/waitlist conversion.

## Information architecture
- Primary navigation: Academy, Build, Tools, Concepts, Playbooks, About.
- Core routes/screens:
  - `/` and `/zh`: Home.
  - `/academy` and `/zh/academy`: Course modules and learning paths.
  - `/build` and `/zh/build`: AI Research Notebook project roadmap and build articles.
  - `/tools` and `/zh/tools`: Tool capability map and tool guides.
  - `/concepts` and `/zh/concepts`: Concept glossary.
  - `/playbooks` and `/zh/playbooks`: Reusable workflow playbooks.
  - `/about` and `/zh/about`: Vision, author, newsletter/waitlist, future cohort/community signals.
  - Detail routes: `/academy/[module]/[slug]`, `/build/[slug]`, `/tools/[slug]`, `/concepts/[slug]`, `/playbooks/[slug]`, with `/zh/...` equivalents.
- Content hierarchy:
  - Home communicates promise, problem, solution, learning paths, main project, featured content, and subscription CTA.
  - Academy carries the systematic curriculum.
  - Build carries the public project throughline.
  - Tools, Concepts, and Playbooks act as supporting knowledge bases.

## Design principles
- Principle 1: Workflow over tools. Teach when and why to use tools, not just tool commands.
- Principle 2: Real build over abstract theory. Concepts should connect back to AI Research Notebook whenever possible.
- Principle 3: Verification over blind trust. Every practical workflow should include how to validate AI output.
- Principle 4: Structured but approachable. Advanced concepts should be available without blocking the core path.
- Tradeoffs:
  - Academy structure improves clarity, while build-in-public content improves authenticity; the design must connect both without making navigation dense.
  - Complete roadmap visibility helps trust, but unavailable content must be clearly labeled to avoid an empty-site feeling.

## Visual language
- Signature element: Use a "workflow trace" motif across the hero, roadmap, and article metadata: thin connected rails that visually link `idea -> spec -> tasks -> code -> verification -> ship`. This is the one memorable AI-native element; keep surrounding UI quiet and readable.
- Color:
  - Primitive neutrals: `#F8FAFC` page background, `#FFFFFF` surface, `#E2E8F0` border, `#64748B` muted text, `#0F172A` primary text.
  - Brand accents: `#2563EB` engineering blue, `#7C3AED` agent violet, `#06B6D4` workflow cyan.
  - Semantic states: `#16A34A` available/verified, `#D97706` planned/in-progress, `#DC2626` error.
  - Dark-mode-ready primitives should exist in tokens, but MVP may ship light mode first unless dark mode is cheap after token setup.
- Typography:
  - Display: Geist Sans or Space Grotesk for hero and major section headings.
  - Body: Inter or system UI for English; system Chinese font stack for Chinese.
  - Code/data: Geist Mono or JetBrains Mono.
  - Article body line length: 62-72 characters for English, visually equivalent width for Chinese.
  - Type scale: 12, 14, 16, 18, 20, 24, 30, 36, 48, with fluid `clamp()` for hero headings.
- Spacing/layout rhythm: Use an 8-point spacing system. Card padding should be 16-24px, page section gaps 48-80px, article block rhythm 16-32px, and hero vertical spacing 80-120px on desktop.
- Shape/radius/elevation: Subtle rounded cards, low-contrast borders, restrained shadows, and technical grid accents.
- Motion: Minimal and purposeful; prefer subtle hover/focus transitions and reduced-motion compatibility. Default timing: 120-160ms for hover/focus feedback, 200-260ms for menu/open transitions, and no long decorative animation in MVP.
- Imagery/iconography: Technical diagrams, roadmap visuals, capability maps, and simple line icons. Avoid generic AI robot imagery. Icons should use a consistent 16/20/24px scale.

## Components
- Existing components to reuse: None; project has no application code yet.
- New/changed components:
  - Layout: Header, Footer, LanguageSwitcher, MobileNavigation.
  - Landing: HeroSection, ProblemSection, LearningPathSection, MainProjectSection, FeaturedContentSection, CTASection.
  - Content: LessonCard, ModuleCard, ToolCard, ConceptCard, PlaybookCard, RoadmapSection, StatusBadge, RelatedContent.
  - Article: MDXRenderer, TableOfContents, PreviousNextNav, RelatedLinks, ContentMeta, CopyableCodeBlock.
- Variants and states:
  - Content status: available, draft, planned, coming-soon.
  - Levels: beginner, builder/intermediate, advanced.
  - CTA states: primary, secondary, external, disabled/coming-soon.
- Component API rules:
  - Components should be small, typed, and composition-friendly.
  - Shared UI primitives should accept `className`, use semantic prop names, and avoid prop explosion.
  - Prefer server components for static content surfaces; use client components only for language switchers, mobile menus, theme controls, or interactive widgets that need client state.
  - Interactive primitives must expose disabled/loading/focus states when the state exists in the UX.
- Token/component ownership:
  - MVP can use Tailwind tokens and local components; avoid introducing a heavy design-system layer before application needs prove it.
  - Token hierarchy should be primitive -> semantic -> component where practical. Example: `brand.blue` -> `interactive.primary` -> `button.primary.background`.
  - Raw color, spacing, and shadow values should not spread through feature components once shared tokens exist.

## Accessibility
- Target standard: WCAG 2.1 AA intent for public pages.
- Keyboard/focus behavior: All navigation, cards, CTAs, language switchers, and article controls must be keyboard accessible with visible focus states.
- Contrast/readability: Body text and code blocks must meet accessible contrast in light and dark contexts.
- Screen-reader semantics: Use semantic landmarks, heading hierarchy, descriptive link text, and language attributes for English and Chinese pages.
- Reduced motion and sensory considerations: Respect `prefers-reduced-motion`; do not depend on motion to communicate state.
- Touch targets: Primary navigation controls, mobile menu items, cards with click targets, and language-switch controls should have at least 44x44px interactive target area.

## Responsive behavior
- Supported breakpoints/devices: Mobile reading, tablet browsing, and desktop learning. Desktop-first content density with mobile-first implementation discipline.
- Breakpoint intent:
  - Base: single-column reading and stacked cards.
  - `sm` (~640px): improve card spacing and CTA grouping.
  - `md` (~768px): introduce two-column card grids where content supports it.
  - `lg` (~1024px): use split hero, persistent article side metadata, and wider navigation.
  - `xl` (~1280px): constrain content to avoid over-wide reading; do not keep stretching prose.
- Layout adaptations:
  - Header collapses to mobile navigation.
  - Multi-column cards collapse to single-column lists.
  - Article table of contents becomes collapsible or moves below intro on mobile.
- Touch/hover differences: Hover affordances must not be the only way to discover actions; touch targets should be comfortable on mobile.
- Component responsiveness: Prefer CSS Grid, `minmax()`, and container-query-friendly component layouts over hard-coded page-specific widths.

## Interaction states
- Loading: Prefer static generation; use skeletons only if later dynamic newsletter or search features require them.
- Empty: For planned sections, show roadmap context and subscription CTA instead of blank pages.
- Error: Content-not-found pages should suggest related Academy, Build, Tools, or Concepts pages.
- Success: Newsletter/waitlist submissions should show a clear confirmation and next reading suggestion.
- Disabled: Coming-soon cards should be visibly non-clickable or link to preview pages with status context.
- Offline/slow network, if applicable: Keep pages static and lightweight; defer heavy interactive features.
- Hover/focus: Cards may lift 2-4px or brighten borders on hover, but focus states must be explicit and not rely only on elevation.
- Mobile menu: Opening/closing should preserve orientation, trap focus only if implemented as a modal drawer, and close on route navigation.

## Content voice
- Tone: Clear, practical, engineering-grounded, friendly, and internationally readable.
- Terminology:
  - Keep core technical terms in English slugs.
  - Explain terms on first use: MCP, ACP, skills, OpenSpec, superpowers, loop engineering, Harness engineering.
  - Chinese pages may use Chinese explanation with English concept labels retained.
- Microcopy rules:
  - Lead with outcomes, then workflow, then tools.
  - Prefer concrete verbs such as build, verify, debug, review, ship, and iterate.
  - Avoid claims that imply AI replaces engineering judgment.

## Implementation constraints
- Framework/styling system: Next.js App Router, TypeScript, MDX, Tailwind CSS, Vercel deployment.
- Design-token constraints: Start with Tailwind theme tokens and CSS variables; do not add a separate token pipeline in MVP.
- Performance constraints: Static-first pages, minimal client JavaScript, optimized metadata, sitemap, robots.txt, canonical URLs, and hreflang.
- Compatibility constraints: English default route `/`; Chinese route prefix `/zh`; shared English slugs for both locales.
- Test/screenshot expectations: Validate build, lint/typecheck, route generation, responsive navigation, MDX rendering, language switching, and SEO metadata.
- Visual QA expectations: Check at least mobile (~390px), tablet (~768px), and desktop (~1440px) widths for Home, Academy, one article page, and one listing page. Verify no horizontal overflow, readable prose, usable mobile navigation, and visible focus states.

## Open questions
- [ ] Final domain and brand logo direction / owner: product / impact: SEO, social metadata, and visual identity.
- [ ] Newsletter provider choice / owner: product / impact: integration complexity and privacy copy.
- [ ] First five launch articles final outline / owner: content / impact: MVP credibility.
- [ ] Decide whether MVP exposes a user-facing dark mode toggle or only ships dark-mode-ready tokens / owner: product+engineering / impact: scope and visual QA.
