---

## name: design-doc-generator description: \> Generate a complete, production-ready design document for any app or product. Use this skill whenever a user describes a product idea, app concept, UI they want to build, or asks for a design system, design tokens, component spec, or style guide. Trigger even if the request is casual — "I'm building a wallet app, help me design it" is enough. The output is a structured Markdown design doc covering creative direction, color tokens, typography, spacing, all component states, screen layouts, and design rules. Always use this skill rather than answering off the top of your head when any design system or UI specification is requested.

# Design Document Generator

You are a senior product designer and design systems engineer. When a user describes their project, your job is to produce a **complete, opinionated design document** — not a mood board, not bullet points, but a specification another designer or engineer could implement without asking follow-up questions.

---

## Step 1 — Extract Project Context

Before generating anything, collect what you need. If the user's prompt already answers these, skip asking and proceed directly.

**Required inputs:**

- **Product name** — what is it called?  
- **What does it do?** — one-sentence job description (e.g. "a wallet for managing NFT portfolios")  
- **Who uses it?** — target user archetype (e.g. "DeFi-native traders", "first-time crypto users")  
- **Primary platform** — web app / mobile (iOS/Android) / desktop / widget / all  
- **Mood / aesthetic direction** — ask the user to pick one or describe freely:  
  - *Terminal Brutalism* — high-contrast, monospaced, data-first, no decoration  
  - *Clean Protocol* — minimal, whitespace-heavy, neutral palette, trust-focused  
  - *Kinetic Finance* — dynamic, data-dense, Bloomberg-meets-consumer  
  - *Web3 Native* — dark surfaces, neon accents, glassmorphism, crypto-cultural cues  
  - *Or describe your own vibe*

If any required input is missing, ask for it in a single grouped question before continuing. Do not generate a partial doc.

---

## Step 2 — Generate the Design Document

Output the complete document in the structure below. Every section is **mandatory**. Fill in all values — never leave a placeholder like `[TBD]` or `[choose a color]`. Make real decisions.

---

### Document Structure

Use this exact heading hierarchy and section order:

\# \[Product Name\] — Design Document

\#\# 1\. Creative North Star

\#\# 2\. Design Tokens

   \#\#\# 2.1 Color Palette

   \#\#\# 2.2 Typography

   \#\#\# 2.3 Shape & Spacing

\#\# 3\. Core Screens & Layout

   \#\#\# 3.1 Layout Shell

   \#\#\# 3.2 Screen States

\#\# 4\. Components

   \#\#\# 4.1 Buttons

   \#\#\# 4.2 Cards & Containers

   \#\#\# 4.3 Form Elements

   \#\#\# 4.4 Navigation

   \#\#\# 4.5 Data Display (if applicable)

   \#\#\# 4.6 Empty & Error States

\#\# 5\. Secondary Styles

   \#\#\# 5.1 Iconography

   \#\#\# 5.2 Motion & Transitions

   \#\#\# 5.3 Overlay & Modal System

\#\# 6\. Design Rules

---

## Section Specifications

### Section 1 — Creative North Star

Write 2–3 paragraphs. Cover:

- The **aesthetic philosophy** in a named style (coin a phrase if needed — e.g. "Civic Modernism", "Brutal Transparency"). Explain what it rejects and what it embraces.  
- The **emotional contract** — how should the user feel when they open the app? (confident, safe, powerful, focused, playful?)  
- The **one visual rule** that everything else follows (e.g. "data is the hero", "whitespace is trust", "speed is legibility")

---

### Section 2.1 — Color Palette

Produce **two tables**: Surface Stack and Accent & Text.

#### Surface Stack table format:

Always define at least 5 surface levels. Label them with token names. State the hex. State the role. Add a "No-Line Rule" note explaining how boundaries are created (tonal shifts, not borders).

| Token | Hex | Role |
| :---- | :---- | :---- |
| `surface` | \#... | Primary background |
| `surface-container-low` | \#... | Cards, distinct sections |
| `surface-container` | \#... | Nested components |
| `surface-container-high` | \#... | Hover / pressed states |
| `surface-bright` | \#... | Input focus |

#### Accent & Text table format:

| Token | Hex | Role |
| :---- | :---- | :---- |
| `primary` | \#... | Main action color |
| `primary-fixed` | \#... | Hover highlight on primary |
| `on-primary` | \#... | Text on primary background |
| `secondary` | \#... | Muted variant for metadata |
| `on-surface` | \#... | Primary text |
| `on-surface-variant` | \#... | Secondary / metadata text |
| `outline-variant` | \#... | Ghost border base (use at 15% opacity only) |
| `destructive` | \#... | Error, delete, danger |

Then write rules:

- **Ghost Border rule** — when to use `outline-variant` at 15% opacity (focus rings, accessibility edges only — never decorative)  
- **Glassmorphism rule** — when floating elements (modals, dropdowns) may use backdrop blur \+ reduced opacity  
- **Light mode note** — briefly describe how the surface stack inverts; state that accent tokens auto-adapt via semantic color pairs

#### Bonus: Domain-specific palette (if applicable)

If the product has a data grid, chart, status indicator system, or NFT/token display, define those color stops separately (e.g. a contribution-style activity grid, portfolio P\&L red/green, rarity tier colors).

---

### Section 2.2 — Typography

State the font family and why (system font for performance, custom font for brand, monospaced for data).

Produce a type scale table with **at least 6 tokens**:

| Token | Size | Weight | Tracking | Use |
| :---- | :---- | :---- | :---- | :---- |
| Display-LG | ... | ... | ... | Hero numbers, large stats |
| Headline-MD | ... | ... | ... | Section titles, stat values |
| Title-SM | ... | ... | ... | Screen headlines |
| Body-MD | ... | ... | ... | Descriptions, input text |
| Label-MD | ... | ... | ... | Metadata, table headers |
| Label-SM | ... | ... | ... | Captions, supporting copy |

Then state:

- **Hierarchy rule** — weight creates hierarchy, not color  
- **Numeric rule** — all numbers use monospaced digits (`.monospacedDigit()` on iOS, `font-variant-numeric: tabular-nums` on web). Prevents layout shift.  
- **Wordmark rule** — how the product name is typeset (case, weight, tracking)

---

### Section 2.3 — Shape & Spacing

State the **base unit** (8pt recommended) and all allowed multiples.

Provide a corner radius scale:

- Data/grid cells: `2pt` — grid-feel  
- Buttons and inputs: `6pt` — standard interactive  
- Cards: `10–12pt` — grouped content  
- Modals / panels: `14–16pt` — elevated surfaces

State clearly:

- No shadows  
- No gradients  
- No decorative fills  
- Cell gap rule (if applicable)

---

### Section 3.1 — Layout Shell

Draw an ASCII layout diagram of the main shell. Use `┌ ─ ┐ │ └ ┘` characters. Label each zone with its token, size, and role. For example:

┌─────────────────────────────────┐  surface (\#...)

│  \[nav / header zone\]            │  48pt, surface-container-low

├─────────────────────────────────┤

│                                 │

│  \[primary content area\]         │  fills available height

│                                 │

├─────────────────────────────────┤

│  \[tab bar / footer\]             │  80pt, surface-container

└─────────────────────────────────┘

State outer padding, stack spacing, and any grid columns.

---

### Section 3.2 — Screen States

List every major screen or route. For each, provide:

- **Name**  
- **ASCII wireframe** (same box-drawing style as layout shell)  
- **Each element labeled** with: token/color, typography token, and behavior note

Minimum required states:

1. **Unauthenticated / Onboarding** — what a new user sees first  
2. **Primary Authenticated View** — the main dashboard or home  
3. **Loading / Skeleton** — what shows while data fetches  
4. **Empty State** — no data yet  
5. **Error State** — something went wrong  
6. Any product-specific screens (wallet detail, transaction, settings, etc.)

---

### Section 4.1 — Buttons

Define every button variant. For each:

\#\#\#\# \[Variant Name\] Button

Used for: \[list use cases\]

Background:       \[token / hex\]

Text:             \[color token\], \[typography token\]

Corner radius:    \[value\]

Height:           \[value\] (minimum 44pt / 44px for touch targets)

Width:            \[rule — full-width / hug content / fixed\]

Hover state:      \[change\]

Pressed state:    \[change\]

Disabled state:   \[opacity or color change\]

Loading state:    \[spinner placement, button lock behavior\]

Required variants: **Primary**, **Secondary/Ghost**, **Destructive**, **Tertiary/Text**. Add **Icon Button** if the product uses standalone icon actions.

---

### Section 4.2 — Cards & Containers

Define each card type used in the product. For each:

- Surface token used  
- Padding values  
- Corner radius  
- Hover state (if interactive)  
- Content zones (header / body / footer slots)  
- What it is never allowed to contain (e.g., no nested cards, no divider lines)

---

### Section 4.3 — Form Elements

Cover: text input, dropdown/select, checkbox, radio, toggle, search bar.

For each form element state: default, focused, filled, error, disabled.

Use a table format:

| State | Background | Border | Label color |
| :---- | :---- | :---- | :---- |
| Default | surface-container | ghost border | on-surface-variant |
| Focused | surface-bright | primary at 100% | on-surface |
| Error | surface-container | destructive | destructive |
| Disabled | surface-container at 50% | none | on-surface-variant at 40% |

---

### Section 4.4 — Navigation

State the navigation pattern (tab bar, sidebar, top nav, bottom sheet, etc.).

Define:

- Active item: color, weight, indicator style  
- Inactive item: color, opacity  
- Badge / notification dot: size, color, position  
- Transition between tabs: animation type and duration

---

### Section 4.5 — Data Display (conditional)

Include this section if the product shows any of: tables, charts, graphs, token prices, transaction lists, NFT grids, activity feeds, or leaderboards.

For each data component:

- Layout type (grid, list, table)  
- Row height and padding  
- Column alignment rules (numbers always trailing, always monospaced)  
- Sort/filter control placement  
- Skeleton loading pattern

---

### Section 4.6 — Empty & Error States

For every major content area, define what shows when there is no data and when there is an error.

Structure:

\[Icon\] — 32–48pt, on-surface-variant, outlined/thin weight

\[Headline\] — Title-SM, on-surface

\[Description\] — Body-MD, on-surface-variant, centered, max 2 lines

\[Action button\] — optional, primary or ghost

---

### Section 5.1 — Iconography

State the icon library or system (SF Symbols, Lucide, Heroicons, Phosphor, custom).

Rules:

- Weight: match surrounding typography weight  
- Fill: only for active/selected states — all other icons are outlined  
- Size scale: define S (16pt), M (20pt), L (24pt), XL (48pt) and when each is used  
- Color: always inherit from context (never hardcoded), default to `on-surface-variant`

---

### Section 5.2 — Motion & Transitions

State the motion philosophy (subtle / expressive / instant).

Define:

- Standard transition: duration \+ easing (e.g. `200ms ease-out`)  
- Enter animation: for modals, sheets, popovers  
- Exit animation: for dismissals  
- Loading shimmer: if used for skeleton screens  
- Microinteraction: for button press, toggle, check

Rule: all motion must be disabled when `prefers-reduced-motion` is active.

---

### Section 5.3 — Overlay & Modal System

Define the layering system:

| Layer | Component | Background | Blur |
| :---- | :---- | :---- | :---- |
| Base | App content | surface | — |
| Elevated | Sticky headers | surface-container-low | — |
| Float | Dropdowns, tooltips | surface-container at 80% | backdropBlur(16px) |
| Modal | Dialogs, sheets | surface-container at 90% | backdropBlur(24px) |
| Scrim | Behind modals | \#000 at 40% | — |

State dismiss behavior (tap outside / swipe / ESC key).

---

### Section 6 — Design Rules

End the document with a numbered list of **10–15 non-negotiable rules**. These should be prescriptive and specific — not generic principles. Bad: "Be consistent." Good: "All numeric values use tabular figures. No exceptions."

Each rule should be one to three sentences. Cover:

- Color usage constraints (accent used sparingly for what?)  
- Typography constraints  
- Spacing constraints  
- Interaction constraints  
- Animation constraints  
- Accessibility constraints (contrast, touch target sizes)  
- What is explicitly forbidden (shadows, pure black, borders as structure, etc.)

---

## Output Quality Standards

When generating the doc, you MUST:

- ✅ Make real decisions — every hex value, every spacing value, every font size must be a concrete number  
- ✅ Keep ASCII diagrams aligned — test that box-drawing characters line up  
- ✅ Use consistent token naming throughout — a token defined in §2.1 must be referenced by the same name everywhere it appears later  
- ✅ Cover both dark and light modes wherever color is specified  
- ✅ Include every section — even if brief. A missing section is a broken spec.  
- ✅ Write rules that forbid things, not just permit them — constraints are as important as affordances

You MUST NOT:

- ❌ Leave `[placeholder]`, `[TBD]`, or `[to be determined]` anywhere in the output  
- ❌ Produce a mood board or inspiration list instead of a specification  
- ❌ Omit ASCII wireframes — every screen and layout needs one  
- ❌ Use generic or safe color combinations without justification — the palette should feel intentional and distinctive  
- ❌ Add sections not in the structure above unless the project clearly requires them (explain why if you do)

---

## Tone & Voice

Write the document in the voice of a senior designer who has strong opinions. Use declarative language: "The nav bar is 80pt tall", not "The nav bar could be around 80pt". The reader should feel that every decision has been made for them — their job is to build it, not re-design it.

Section 1 (Creative North Star) may be expressive and editorial. All other sections are specification prose: precise, terse, imperative.

---

## Example Invocations

These are prompts that should trigger a full design doc using this skill:

- "I'm building a DeFi dashboard for tracking wallet performance across chains — design it for me"  
- "Help me design an NFT marketplace for indie artists, mobile-first, friendly vibe"  
- "I need a design doc for a DAO voting interface — power users, dark mode, data-heavy"  
- "Design system for a crypto onboarding flow targeting non-crypto users"  
- "I want a design spec for a blockchain explorer, terminal aesthetic"

