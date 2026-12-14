# DESIGN.md — AtoZenius Editorial Minimalist Design System

This document defines the visual language, UX principles, responsive rules, and component patterns for **AtoZenius** and any upcoming applications built with the same system.

---

## 1. Core Design Philosophy

1. **Warm–Dark Polarity:** Ground the interface on a warm paper canvas (`#FDFBF7`) contrasted against deep obsidian (`#050505` / `#0A0B0E`) feature cards instead of sterile white or generic grayscales.
2. **Typography as Architecture:** Let scale, weight, and letter-spacing establish hierarchy—not heavy boxes or noisy gradients.
3. **Hairline Structure:** Prefer `1px` translucent borders (`rgba(5, 5, 5, 0.10)`) and generous whitespace over multi-layered drop shadows.
4. **Progressive Disclosure:** Hide secondary/advanced options behind clean drawers, expandable rows, or `+` trays until needed.
5. **Mobile Ergonomics Without Desktop Regression:** Every mobile adaptation (`< 640px` / `< 1024px`) must use responsive prefixes (`sm:`, `md:`, `lg:`) so desktop layouts remain untouched.

---

## 2. Color Tokens

| Token | Value | Usage |
| :--- | :--- | :--- |
| **`brand-cream`** | `#FDFBF7` | Global page background, subtle surface washes |
| **`brand-dark`** | `#050505` | Primary text, primary CTA pills, dark ink |
| **`surface-obsidian`** | `#0A0B0E` | High-contrast dark cards, code blocks, dark forms |
| **`surface-card`** | `#FFFFFF` | Elevated content cards on cream canvas |
| **`surface-tint`** | `#F7F4EE` | Secondary sidebars, action panels inside split cards |
| **`brand-accent`** | `#2563EB` | Active links, primary highlights, focus accents |
| **`accent-soft`** | `#EEF3FF` | Soft pill badges, mentor/system callouts |
| **`accent-dark-ui`** | `#60A5FA` | Accent text/icons inside `#0A0B0E` dark cards |
| **`border-hairline`** | `rgba(5, 5, 5, 0.10)` | Card borders, horizontal dividers |
| **`border-dark-ui`** | `rgba(255, 255, 255, 0.15)` | Borders inside `#0A0B0E` dark cards |
| **Semantic Status** | Emerald (`#059669`), Amber (`#D97706`), Red (`#DC2626`) | Status dots, active/paused pills, destructive actions |

---

## 3. Typography Rules

- **Primary Font:** `Poppins` (weights `300–800`) for display headings and body copy.
- **Metadata Font:** System Monospace (`font-mono`) for IDs, timestamps, batch/version codes, and uppercase section kickers.

| Element | Classes / Specs |
| :--- | :--- |
| **Hero / Page H1** | `text-3xl sm:text-5xl md:text-7xl font-bold tracking-tighter leading-[1.05]` |
| **Section / Card H2** | `text-xl sm:text-2xl font-bold tracking-tight` |
| **Uppercase Kicker / Label** | `text-[10px] sm:text-[11px] font-mono uppercase tracking-wider text-brand-dark/50` |
| **Body Copy** | `text-sm md:text-base leading-relaxed text-brand-dark/70` |

---

## 4. Shape, Spacing & Surface Rules

- **Container Width:** `container mx-auto px-4 sm:px-6 max-w-6xl` (always `16px–24px` side breathing room on mobile).
- **Card Radius:** `rounded-[1.5rem] lg:rounded-[1.75rem]` with `p-5 sm:p-7` padding.
- **Inputs & Selectors:** `rounded-xl` or `rounded-2xl` (`px-4 py-3`).
- **Buttons & Filter Chips:** `rounded-full` (`px-5 py-2.5 text-xs font-bold`).
- **Focus States:** Remove harsh browser outlines (`focus:outline-none`); use `focus:border-brand-accent` or `focus-visible:ring-2 focus-visible:ring-brand-accent/35`.

---

## 5. Mandatory UI Component Patterns

### A. Never Use Native `<select>`
- Replace all native `<select>` elements with `MinimalSelect` (`components/ui/MinimalSelect.tsx`):
  - **Desktop (`>= 640px`):** `createPortal` floating menu anchored to the trigger (`position: fixed`), viewport-clamped, auto-flipping upward near screen bottom, `backdrop-blur-xl`.
  - **Mobile (`< 640px`):** Full-width **Bottom Sheet** with dimmed backdrop (`bg-[#0A0B0E]/40 backdrop-blur-[2px]`), grabber handle, close button, and 2-line touch rows (bold label on top, mono metadata below).
  - **Trigger Label Rule:** Give the primary label priority (`shrink-0 max-w-[68%] truncate`) and let secondary metadata flex-shrink (`flex-1 min-w-0 truncate`) so the main value is never cut off.

### B. Navigation & Mobile Drawer (`components/Navbar.tsx`)
- **Desktop Navbar:** Transparent at top → `bg-brand-cream/85 backdrop-blur-xl border-b border-brand-dark/5` on scroll.
- **Mobile Menu (`md:hidden`):** Full-screen structured drawer with:
  1. Top bar (`Brand.` + circular `X` button)
  2. Identity card (initials avatar + role kicker + name + email)
  3. Left-aligned, numbered (`01`, `02`, …), hairline-divided rows (`divide-y divide-brand-dark/8`) with active dot / `ArrowUpRight`
  4. Anchored bottom CTA (`Sign Out` or primary action)

### C. Responsive Form & Action Rows
- **Inline Input + Button:** `flex flex-col sm:flex-row gap-2` with `w-full sm:flex-1 min-w-0` on `<input>` and `w-full sm:w-auto shrink-0` on `<button>`.
- **Multi-Action Card Footers (3+ buttons):** `grid grid-cols-2 sm:flex sm:flex-wrap gap-2` on mobile so buttons align symmetrically.
- **Filter Chips:** `flex-nowrap overflow-x-auto pb-1 lg:flex-wrap` so mobile filter bars stay on one clean scrollable line.

### D. Messaging / Master–Detail Views (`components/portal/MessagesPage.tsx`)
- **Desktop (`lg:`):** Split-pane (`lg:col-span-4` list + `lg:col-span-8` detail).
- **Mobile (`< lg`):** Push navigation (`mobilePane: 'list' | 'chat'`):
  - List view shows search, single-line filters, and monogram cards.
  - Chat view hides the page header, uses `h-[calc(100dvh-5rem)]`, pins a `Back` (`ArrowLeft`) header + scrollable feed + single-row `+` pill composer.

### E. Code Blocks, Wide Data & Print
- Wrap `<pre>` in `overflow-x-auto` with `whitespace-pre sm:whitespace-pre-wrap` so narrow mobile screens scroll inside the `#0A0B0E` block without expanding the parent card.
- Add `break-all` on email/URL metadata rows inside cards.
- Mark all navigation, sidebars, and interactive controls with `print:hidden` and configure `@media print` A4 rules (`size: A4; margin: 14mm 16mm`) for study guides/reports.

---

## 6. Motion Rules (`Framer Motion`)

- **Easing:** `[0.16, 1, 0.3, 1]` (snappy deceleration, zero bounce).
- **Durations:** Popovers/menus `0.14s`, sheets/drawers `0.18s–0.22s`, page crossfades `0.15s`.
- **Rule:** Motion should clarify spatial origin (menus drop/rise from trigger; sheets slide up `y: 24 → 0`) and never delay rapid clicks.

---

## 7. Pre-Ship QA Checklist

- [ ] Zero native `<select>` elements anywhere in the codebase.
- [ ] All `flex-1` inputs inside flex rows have `min-w-0`.
- [ ] Tested at `320px` / `375px` mobile width: zero horizontal page overflow.
- [ ] Dropdowns inside `overflow-hidden` cards render via `createPortal` (no clipping).
- [ ] Role-based routes use exhaustive `switch` guards and land directly on the user's home desk.
- [ ] Print styles (`print:hidden` on nav/controls) verified on document/notes views.
