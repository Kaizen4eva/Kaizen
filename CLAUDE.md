# CLAUDE.md — Kaizen OS

## Project Overview

Kaizen OS is an HR/Service Operations analytics dashboard built with Next.js 15, React 19, and TypeScript. It tracks KPIs, service health, automation metrics, costs, and organizational maturity assessments. The project uses a dark theme with neon accents optimized for monitoring dashboards.

**Stage:** Early scaffold — types and utilities defined, no application pages yet.

## Tech Stack

- **Framework:** Next.js 15 (App Router, React Strict Mode)
- **Language:** TypeScript (strict mode enabled)
- **Styling:** Tailwind CSS 3 with custom dark theme, PostCSS, Autoprefixer
- **Icons:** lucide-react
- **Charts:** recharts
- **Utilities:** clsx + tailwind-merge (via `cn()` helper in `lib/utils.ts`)
- **Package Manager:** npm

## Project Structure

```
/
├── lib/utils.ts          # Utility functions (cn, status colors, maturity levels, formatNumber)
├── types/index.ts        # All TypeScript type definitions (KPICard, ServiceProduct, etc.)
├── next.config.ts        # Next.js configuration
├── tailwind.config.ts    # Custom dark theme with cyan/purple/green accents
├── tsconfig.json         # TypeScript config with @/* path alias
├── postcss.config.mjs    # PostCSS configuration
├── package.json          # Dependencies and scripts
└── .gitignore            # Standard Next.js ignores
```

## Key Commands

```bash
npm run dev       # Start development server
npm run build     # Production build
npm run start     # Start production server
npm run lint      # Run ESLint (Next.js config)
```

## Path Aliases

- `@/*` maps to the project root (configured in `tsconfig.json`)

## Design System

Custom Tailwind theme with dark palette:
- **Background:** `#08101F` / Surface: `#0C1826`, `#112236`
- **Accent colors:** cyan `#00D4FF`, purple `#7C3AED`, green `#22C55E`, amber `#F59E0B`, red `#EF4444`
- **Text:** primary `#E8F4FD`, secondary `#7E9BB5`, tertiary `#4A6580`
- **Font:** Inter (system-ui fallback)
- **Border radius card:** 12px

## Domain Types (types/index.ts)

- `KPICard` — Dashboard metric cards
- `ServiceProduct` — Service offerings with health, automation %, cost, risk tracking
- `ActivityEvent` — System events (escalation, resolution, automation, breach)
- `RoadmapPhase` — Project phases with milestones and KPI targets
- `KnowledgeItem` — Content types (Templates, Playbooks, Guides, Frameworks)
- `AssessmentSection` / `AssessmentAnswers` — Multi-layer maturity questionnaires
- `MaturityLevel` — 5-tier scale: Foundational → Developing → Established → Advanced → Optimized
- `Status` — healthy | at-risk | critical
- `TierLabel` — Free | Starter | Pro | Enterprise

## Conventions

- Use `cn()` from `lib/utils.ts` for merging Tailwind classes
- Use status helper functions (`getStatusColor`, `getStatusBg`, `getMaturityColor`) for consistent theming
- No testing framework configured yet — add one before writing tests
- No Prettier — rely on ESLint with `eslint-config-next`

---

## Workflow Orchestration

### 1. Plan Mode Default
- Enter plan mode for ANY non-trivial task (3+ steps or architectural decisions)
- If something goes sideways, STOP and re-plan immediately — don't keep pushing
- Use plan mode for verification steps, not just building
- Write detailed specs upfront to reduce ambiguity

### 2. Subagent Strategy
- Use subagents liberally to keep main context window clean
- Offload research, exploration, and parallel analysis to subagents
- For complex problems, throw more compute at it via subagents
- One task per subagent for focused execution

### 3. Self-Improvement Loop
- After ANY correction from the user: update `tasks/lessons.md` with the pattern
- Write rules for yourself that prevent the same mistake
- Ruthlessly iterate on these lessons until mistake rate drops
- Review lessons at session start for relevant project

### 4. Verification Before Done
- Never mark a task complete without proving it works
- Diff behavior between main and your changes when relevant
- Ask yourself: "Would a staff engineer approve this?"
- Run tests, check logs, demonstrate correctness

### 5. Demand Elegance (Balanced)
- For non-trivial changes: pause and ask "is there a more elegant way?"
- If a fix feels hacky: "Knowing everything I know now, implement the elegant solution"
- Skip this for simple, obvious fixes — don't over-engineer
- Challenge your own work before presenting it

### 6. Autonomous Bug Fixing
- When given a bug report: just fix it. Don't ask for hand-holding
- Point at logs, errors, failing tests — then resolve them
- Zero context switching required from the user
- Go fix failing CI tests without being told how
