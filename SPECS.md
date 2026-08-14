# AgentHub Admin Panel — Specification

This document defines the AgentHub internal admin panel prototype. It is the contract for the build: every visual and interactive requirement is stated here. Implement against this document, not against assumptions.

---

## 1. Product

**AgentHub** is a SaaS platform where companies rent pre-configured AI agents. An agent is an intelligent assistant that can be equipped with *skills* — capabilities such as browsing the web, reading documents, or managing calendars — and deployed against specific business tasks.

**The user of this panel** is an internal AgentHub operations administrator. They are not a customer. Their job is to monitor platform revenue, manage user accounts, inspect and configure agents, review rental contracts, and triage agent execution errors. They are a power user working on a desktop or tablet, and they use this panel daily.

**This deliverable** is a static, fully designed HTML prototype. It exists so the founding team can review and validate the interface before backend developers implement it. No data is real and nothing persists.

---

## 2. Tech stack and constraints

| Item | Decision |
|---|---|
| Markup | HTML5, semantic tags |
| Styling | Tailwind CSS via CDN **only** |
| Scripting | Vanilla JavaScript only |
| Data | Hardcoded in the markup or in a JS constant |
| Structure | Single `index.html`, or one HTML file per section, linked |

**Hard restrictions:**

- No CSS files. No `<style>` blocks. No `style=""` attributes. Every visual decision is a Tailwind utility class.
- No frameworks (React, Vue, Svelte, Alpine), no jQuery, no build tools, no bundlers, no npm.
- No backend, no API calls, no `fetch`. All data is hardcoded.
- No external icon or font libraries. Icons are inline SVG or Unicode characters.
- Dark mode is implemented with Tailwind's `dark:` variants, driven by the `class` strategy.

**Tailwind dark mode requires configuration.** After the CDN script tag, set:

```html
<script>tailwind.config = { darkMode: 'class' }</script>
```

Dark mode is then toggled by adding or removing the `dark` class on `<html>`.

---

## 3. Design tokens

Use these consistently. Do not introduce additional colors.

| Role | Light | Dark |
|---|---|---|
| Page background | `bg-gray-50` | `dark:bg-gray-950` |
| Surface (cards, panels, rows) | `bg-white` | `dark:bg-gray-900` |
| Border | `border-gray-200` | `dark:border-gray-800` |
| Primary text | `text-gray-900` | `dark:text-gray-100` |
| Secondary text | `text-gray-500` | `dark:text-gray-400` |
| Accent (active nav, primary action) | `bg-blue-600` / `text-blue-700` | `dark:text-blue-400` |

**Status colors**, used for badges throughout:

| Status | Classes |
|---|---|
| Active / resolved / success | `bg-green-100 text-green-800 dark:bg-green-900 dark:text-green-200` |
| Failing / error / critical | `bg-red-100 text-red-800 dark:bg-red-900 dark:text-red-200` |
| Warning | `bg-amber-100 text-amber-800 dark:bg-amber-900 dark:text-amber-200` |
| Inactive / neutral / info | `bg-gray-100 text-gray-700 dark:bg-gray-800 dark:text-gray-300` |

**Spacing:** cards and panels use `p-6`. Table cells use `px-4 py-3`. Vertical rhythm between major blocks is `gap-6`. Section headings are `text-2xl font-semibold mb-6`.

**Corners and elevation:** cards use `rounded-lg` and `shadow-sm`. Modals use `rounded-lg` and `shadow-xl`.

---

## 4. Canonical seed data

**This section is binding.** The same entity must carry the same name, status, and values everywhere it appears. Agent names in Agent Management, Agent Contracts, and Error Log must match this table exactly.

### Agents

| Agent | Owner | Status | Skills |
|---|---|---|---|
| Atlas | Meridian Insurance | active | Web Browsing, Document Reading |
| Ledger | Fernwood Health | failing | Document Reading, Calendar Management |
| Beacon | Ostry Retail | active | Web Browsing, Data Export |
| Quill | Northwind Legal | inactive | Document Reading |

### Skills catalog

| Skill | Description | Agents enabled |
|---|---|---|
| Web Browsing | Lets an agent open and read public web pages during a task. | 2 |
| Document Reading | Lets an agent extract text and structure from uploaded files. | 3 |
| Calendar Management | Lets an agent read availability and schedule events. | 1 |
| Data Export | Lets an agent write task results to CSV or a connected sheet. | 1 |

The "agents enabled" counts are derived from the Agents table above. They must reconcile.

### Users

| Name | Email | Plan | Status |
|---|---|---|---|
| Dana Whitlock | dana.whitlock@meridian.example | Enterprise | active |
| Priya Raman | priya.raman@fernwood.example | Pro | active |
| Marcus Bell | marcus.bell@ostry.example | Pro | suspended |
| Ines Duarte | ines.duarte@northwind.example | Starter | active |
| Tom Okafor | tom.okafor@meridian.example | Enterprise | invited |

### Contracts

| Client | Agent | Contracted skills | Start | End | Total paid |
|---|---|---|---|---|---|
| Meridian Insurance | Atlas | Web Browsing ($4,800), Document Reading ($9,600) | 2026-01-15 | 2026-07-15 | $14,400 |
| Fernwood Health | Ledger | Document Reading ($7,200), Calendar Management ($4,500) | 2026-03-01 | 2026-09-01 | $11,700 |
| Ostry Retail | Beacon | Web Browsing ($4,800), Data Export ($4,800) | 2025-11-01 | 2026-05-01 | $9,600 |
| Northwind Legal | Quill | Document Reading ($6,300) | 2026-02-10 | 2026-08-10 | $6,300 |

Itemized skill prices must sum to the contract total in every row.

### Error log

| Timestamp | Agent | Type | Description |
|---|---|---|---|
| 2026-08-12 14:22 | Ledger | Timeout | Document parse exceeded 30s limit on a 412-page PDF. |
| 2026-08-12 09:47 | Ledger | Auth | Calendar provider refused the refresh token. |
| 2026-08-11 18:03 | Beacon | Rate limit | Export target rejected the write after 1,000 rows. |
| 2026-08-11 11:15 | Atlas | Network | Target page returned 503 three times in a row. |
| 2026-08-10 16:38 | Quill | Validation | Uploaded file was not a supported document type. |
| 2026-08-10 08:05 | Ledger | Timeout | Document parse exceeded 30s limit on a scanned archive. |

Severity mapping for badge color: Timeout → warning · Auth → error · Rate limit → warning · Network → warning · Validation → info.

### Dashboard metrics

| Metric | Value |
|---|---|
| Total revenue (this month) | $42,000 |
| Discount and coupon losses | $3,850 |
| Active agents | 2 |
| Failing agents | 1 |

Revenue equals the sum of the four contract totals. Active and failing counts are derived from the Agents table.

---

## 5. Global layout

The page is a full-viewport-height horizontal split: a fixed-width sidebar on the left and a flexible main column on the right.

The main column is a vertical stack: a top bar, then a scrollable content region.

**Sidebar**

1. A persistent `<nav>` at `w-64`, full viewport height, with a distinct surface and a right border. It does not scroll with content.
2. Contents top to bottom: a product wordmark block, then a vertical list of six navigation links — Dashboard, User Management, Agent Management, Skills, Agent Contracts, Error Log — each a row with an inline SVG icon and a text label.
3. The link matching the current section carries an active state: accent background tint, accent text, and `aria-current="page"`. Inactive links get a hover background change only.

**Top bar**

1. A `<header>` spanning the main column, with a bottom border, laid out as a row: the current section title on the left, the dark mode toggle on the right.
2. The dark mode toggle is an icon button showing a sun in dark mode and a moon in light mode, with an `aria-label` describing the action it performs.

**Content region**

1. A `<main>` with `p-6` (or `p-8`) that scrolls independently of the sidebar.
2. Only one section is visible at a time. Section switching is client-side; the browser does not reload.

**Responsive:** at tablet width the sidebar narrows to an icon-only rail at `w-16` with labels hidden. Tables scroll horizontally inside an `overflow-x-auto` wrapper rather than forcing the page to scroll sideways.

---

## 6. Component inventory

Reusable components shared across sections. Each is defined once and reused; do not hand-roll variants.

| Component | Description |
|---|---|
| **Sidebar** | Persistent nav with six links, icon + label rows, active-state indicator |
| **Metric card** | Surface card containing an icon, a label in secondary text, and a value in `text-3xl font-bold` |
| **Action dropdown** | A `⋮` icon button that toggles an absolutely-positioned menu of 2–3 text options |
| **Modal** | Fixed-position overlay: a semi-transparent backdrop plus a centered surface panel with a title row, a close button, and a body slot |
| **Badge** | Small `rounded-full px-2 py-1 text-xs font-medium` pill, colored by status token |
| **Collapsible skill list** | A chevron toggle plus a hidden region that expands with a height/opacity transition |
| **Dark mode toggle** | Icon button that adds/removes `dark` on `<html>` |
| **Data table** | `<table>` with a header row in secondary text, bordered body rows, and an `overflow-x-auto` wrapper |
| **Section header** | Row containing the section `<h2>` and an optional short description |

---

## 7. Section specifications

### 7.1 Dashboard

1. Four **metric cards** in a responsive grid: `grid-cols-1` on mobile, `grid-cols-2` on tablet, `grid-cols-4` on desktop, with `gap-6`. Each card contains an inline SVG icon, a label, and a hardcoded value from §4.
2. Each card carries a distinct accent color applied to its icon only — revenue green, discount losses amber, active agents blue, failing agents red. The card surface itself stays neutral so the grid reads as one unit.
3. Below the cards, a full-width placeholder region representing the weekly activity chart: a `border-2 border-dashed` container at a fixed `h-64` with a centered secondary-text label reading "Weekly activity chart".
4. Cards use `shadow-sm` and `rounded-lg`, and stack in source order on narrow screens.

### 7.2 User Management

1. A **data table** with five hardcoded rows from §4 and the columns: Name, Email, Plan, Status, and a trailing actions column.
2. The Status column renders a **badge** — active green, suspended amber, invited neutral.
3. Every row's actions cell contains an **action dropdown** with exactly two options: "View detail" and "Delete".
4. "View detail" opens a **modal** titled with the user's name, showing the full record as a definition list: name, email, plan, status, and the account's owning company inferred from the email domain.
5. Table header text is secondary and uppercase-tracked; body rows have a bottom border and a hover background change.

### 7.3 Agent Management

1. A vertical list of four agent entries from §4, each a surface card in a `gap-4` stack. Each shows agent name, owner, a status **badge**, and a chevron control on the right.
2. Status badge colors: active green, failing red, inactive neutral.
3. Each agent's skill list is **collapsed by default**. Clicking the chevron expands a region listing that agent's skills as small neutral badges; clicking again collapses it. The chevron rotates 180° on expand.
4. The expand/collapse animates with a visible transition — `transition-all duration-300` over `max-height` and `opacity`. It must not be an instant show/hide.
5. Every agent has an **action dropdown** with two options: "Configure" and "Delete".
6. "Configure" opens a **modal** titled "Configure {agent name}" containing an editable `<textarea>` pre-filled with that agent's system prompt, at least six rows wide, plus a "Save" button that closes the modal without persisting.

### 7.4 Skills

1. A short in-panel explanation block above the catalog, in a tinted info surface, defining what a skill is in AgentHub: a capability that can be attached to a rented agent to extend what it can do during a task.
2. A responsive grid of four skill cards — `grid-cols-1` mobile, `grid-cols-2` tablet, `grid-cols-3` desktop — each showing the skill name as a heading, its description in secondary text, and an enabled-agents count.
3. The enabled-agents count renders as a neutral **badge** reading "{n} agents enabled", using the counts in §4.
4. Every skill card has an **action dropdown** in its top-right corner with two options: "View detail" and "Delete".
5. "View detail" opens a **modal** showing the skill name, full description, enabled count, and the names of the agents that have it, consistent with §4.

### 7.5 Agent Contracts

1. A **data table** with four rows from §4 and the columns: Client, Agent, Contracted skills, Start date, End date, Total paid, and a trailing actions column.
2. Contracted skills render as a horizontal group of small neutral badges within the cell. Dates render as `YYYY-MM-DD`. Amounts render right-aligned with a currency symbol and thousands separators.
3. Every row has an **action dropdown** with "View detail" and "Delete".
4. "View detail" opens a **modal** showing the full contract breakdown: client, agent, both dates, an itemized list of contracted skills each with its individual price, and a total row that is visually separated and equals the sum of the items.

### 7.6 Error Log

1. A vertical list of six hardcoded entries from §4, newest first, each a surface row showing timestamp, agent name, an error-type **badge**, and a short description.
2. Error types are color-coded by the severity mapping in §4. The badge displays the type name, not the severity word.
3. The timestamp renders in secondary text at a smaller size; the agent name renders in primary text with medium weight.
4. Every entry has an **action dropdown** with two options: "View detail" and "Mark as resolved".
5. "View detail" opens a **modal** showing the full error trace — timestamp, agent, type, description, and a monospace pre-formatted stack trace block of at least four lines on a tinted surface.
6. "Mark as resolved" applies a resolved treatment to the entry in place: reduced opacity and a green "Resolved" badge appended. The entry is not removed.

---

## 8. Global interaction specifications

1. **Section navigation** switches the visible section without a page reload and updates both the active sidebar link and the top bar title.
2. **Action dropdowns** are mutually exclusive: opening one closes any other that is open.
3. **Action dropdowns** close when a click occurs anywhere outside the open menu, via a single delegated `document` click listener rather than a listener per dropdown.
4. **Modals** close by the close button in the title row, and by a click on the backdrop. A click inside the modal panel must **not** close it — stop propagation at the panel.
5. **Modals** also close on the `Escape` key.
6. When a modal is open, the page behind it does not scroll (`overflow-hidden` on `<body>`).
7. **Dark mode** toggles the `dark` class on `<html>` and persists across section navigation for the lifetime of the page. Every surface, border, text, and badge must have a defined dark variant.
8. **Destructive options** ("Delete") are styled in the error color inside the dropdown menu. They close the menu when clicked and take no other action in this prototype.

---

## 9. Acceptance criteria

The prototype is complete when all of the following are true.

**Structure and stack**

1. `SPECS.md` is committed to the repository in a commit that precedes the commit introducing the first HTML file.
2. Tailwind is loaded via CDN. The repository contains no `.css` file, no `<style>` block, and no `style` attribute.
3. No framework, jQuery, build tool, or package manifest is used for the frontend.
4. Semantic tags are used correctly: `<nav>` for the sidebar, `<header>` for the top bar, `<main>` for the content region, `<section>` per panel, `<table>` for tabular data, `<article>` for repeated card entries.

**Navigation**

5. All six sections are reachable from the sidebar, and selecting one shows that section and hides the others without a page reload.
6. The sidebar link for the visible section shows an active state and carries `aria-current="page"`.

**Data consistency**

7. Every agent name appearing in Agent Management, Agent Contracts, and Error Log matches the §4 Agents table exactly.
8. Skill "agents enabled" counts reconcile with the agent–skill assignments in §4.
9. Each contract's itemized skill prices sum to its displayed total.
10. Dashboard active and failing agent counts match the statuses in the §4 Agents table.

**Dropdowns**

11. Every user row, agent entry, skill card, contract row, and error entry has a working `⋮` action dropdown.
12. Opening a dropdown while another is open closes the first.
13. Clicking anywhere outside an open dropdown closes it.

**Modals**

14. "View detail" opens a modal in at least four different sections.
15. Every modal closes via its close button.
16. Every modal closes via a backdrop click.
17. A click inside a modal panel does not close it.
18. The `Escape` key closes an open modal.

**Collapsibles**

19. Agent skill lists are collapsed on first render.
20. Clicking the expand control reveals the skills with a visible transition, and clicking again collapses them.

**Dark mode**

21. The top bar toggle switches the entire panel between light and dark.
22. The selected mode is retained when navigating between sections.
23. No element becomes unreadable in either mode — every text, surface, border, and badge has a defined variant in both.

**Layout**

24. The layout is usable at desktop (1280px) and tablet (768px) widths.
25. Wide tables scroll horizontally within their own container; the page body never scrolls horizontally.

---

## 10. Explicitly out of scope

Not required, not evaluated, and not to be built: form submission, live search, filtering, sorting, pagination, real page navigation between HTML files for section switching, authentication, data persistence, and any API integration.
