# Hackathon Sniper

A personal Claude Code workspace built for shipping fast and structured at blockchain hackathons. Contains two opinionated AI skills that take a product idea from zero to a complete, implementation-ready specification in minutes.

---

## Skills

### `/sdd-generator` — Software Design Document Generator

Produces a lean, hackathon-scoped Software Design Document for any blockchain product. Covers the full technical spec so a small team can start building immediately without debating decisions.

**What it generates:**

- Tech stack decision (with a mandatory recommendation table — Next.js + wagmi + viem + RainbowKit + Foundry by default for EVM web dApps)
- Project folder structure with inline comments and real example filenames
- Smart contract layout using Foundry (monorepo structure, `src/`, `test/`, `script/`)
- Component architecture (two-tier: UI primitives vs. feature components)
- State management choice (Zustand or nothing — never Redux)
- Data fetching conventions (SWR + Next.js API Routes)
- Web3 wallet integration patterns (RainbowKit, wagmi v2, viem)
- Styling conventions (Tailwind only, `cn()` helper, design tokens in config)
- Full `.env.example` table
- Naming conventions and TypeScript standards
- Phased build roadmap calibrated to team size and time window

**Trigger it with:** any request for project structure, stack decision, folder layout, or technical architecture — e.g. *"help me structure a DAO voting dApp, 3 devs, 48h"*

---

### `/design-doc-generator` — Frontend Design Document Generator

Produces a complete, production-ready UI/UX design specification. Every decision is made — hex values, spacing, typography scale, component states — so an engineer can implement without asking follow-up questions.

**What it generates:**

- Creative North Star (aesthetic philosophy, emotional contract, one visual rule)
- Design tokens: full color palette (surface stack + accent/text tables), typography scale (6+ tokens), shape & spacing system
- ASCII wireframes for every major screen (unauthenticated, primary dashboard, loading, empty, error, product-specific)
- Complete component specs: buttons (all variants + all states), cards, form elements, navigation
- Data display conventions (tables, grids, charts, transaction lists)
- Iconography, motion, and overlay/modal system
- 10–15 non-negotiable design rules

**Aesthetic options:** Terminal Brutalism, Clean Protocol, Kinetic Finance, Web3 Native, or describe your own.

**Trigger it with:** any request for a design system, UI spec, color tokens, component spec, or screen layouts — e.g. *"design a DeFi dashboard for tracking wallet performance, dark mode, data-heavy"*

---

## Workflow

1. Describe your hackathon project idea
2. Run `/sdd-generator` to lock in the tech stack, folder structure, and build roadmap
3. Run `/design-doc-generator` to lock in the visual language and component spec
4. Start building — both docs are implementable without follow-up questions

Both skills enforce blockchain (EVM + Foundry) as a baseline. Every output is scoped to 24–72 hour delivery with a small team.
