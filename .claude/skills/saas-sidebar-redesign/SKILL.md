---
name: saas-sidebar-redesign
description: Redesigns the inventory app's UI into a modern SaaS look with a vertical sidebar nav and shared CSS design tokens, replacing the current top nav bar and hardcoded colors/spacing. Use when asked to redesign/modernize the app's UI, add a sidebar navigation, or introduce a design-token/theme system to client/src.
---

# SaaS Sidebar Redesign

Converts the top horizontal nav bar in `client/src/App.vue` into a persistent left sidebar, and introduces a shared `:root` CSS design-token system to replace hardcoded hex/px values scattered across `App.vue` and the view files.

## When to use this

Invoke this skill when asked to redesign or modernize the app's UI, add a sidebar nav, or introduce a design-token/theme system.

**This skill edits `.vue` files.** Per the repo's root `CLAUDE.md`: "ANY time you need to create or significantly modify a .vue file, you MUST delegate to vue-expert." This skill's own orchestrating Claude must NOT edit `.vue` files directly — only read files for verification, delegate actual edits to the `vue-expert` subagent via the Agent/Task tool, and run Playwright checks. Plain `.js` files (e.g. locale files) are not covered by that rule and may be edited directly.

## Design tokens to introduce

Insert this `:root` block at the top of `App.vue`'s `<style>` block. Values are taken from the colors/spacing already in use in this codebase — do not invent a new palette.

```css
:root {
  --color-bg: #f8fafc;
  --color-surface: #ffffff;
  --color-border: #e2e8f0;
  --color-border-subtle: #f1f5f9;
  --color-border-hover: #cbd5e1;

  --color-text-heading: #0f172a;
  --color-text-body: #1e293b;
  --color-text-secondary: #334155;
  --color-text-tertiary: #475569;
  --color-text-muted: #64748b;

  --color-brand: #2563eb;
  --color-brand-dark: #1e40af;
  --color-brand-bg: #eff6ff;

  --color-success: #059669;
  --color-success-bg: #d1fae5;
  --color-success-text: #065f46;
  --color-warning: #ea580c;
  --color-warning-bg: #fed7aa;
  --color-warning-text: #92400e;
  --color-danger: #dc2626;
  --color-danger-bg: #fecaca;
  --color-danger-text: #991b1b;
  --color-danger-soft-bg: #fef2f2;
  --color-info-bg: #dbeafe;
  --color-info-text: #1e40af;

  --radius-sm: 6px;
  --radius-md: 8px;
  --radius-lg: 10px;

  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-3: 0.75rem;
  --space-4: 1rem;
  --space-5: 1.25rem;
  --space-6: 1.5rem;
  --space-8: 2rem;

  --sidebar-width: 240px;
  --sidebar-width-collapsed: 72px;
  --content-max-width: 1600px;

  --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;

  --shadow-sm: 0 1px 3px 0 rgba(0, 0, 0, 0.05);
  --shadow-md: 0 4px 12px rgba(0, 0, 0, 0.06);
  --shadow-lg: 0 10px 25px rgba(0, 0, 0, 0.1);
}
```

### Old value → token lookup table

Every hardcoded value touched during the redesign must be replaced by its token, not just new markup:

| Old value | Token |
|---|---|
| `#f8fafc` | `var(--color-bg)` |
| `#ffffff` / `white` | `var(--color-surface)` |
| `#e2e8f0` | `var(--color-border)` |
| `#f1f5f9` | `var(--color-border-subtle)` |
| `#cbd5e1` | `var(--color-border-hover)` |
| `#0f172a` | `var(--color-text-heading)` |
| `#1e293b` | `var(--color-text-body)` |
| `#334155` | `var(--color-text-secondary)` |
| `#475569` | `var(--color-text-tertiary)` |
| `#64748b` | `var(--color-text-muted)` |
| `#2563eb` | `var(--color-brand)` |
| `#1e40af` (as brand) | `var(--color-brand-dark)` |
| `#eff6ff` | `var(--color-brand-bg)` |
| `#059669` | `var(--color-success)` |
| `#d1fae5` | `var(--color-success-bg)` |
| `#065f46` | `var(--color-success-text)` |
| `#ea580c` | `var(--color-warning)` |
| `#fed7aa` | `var(--color-warning-bg)` |
| `#92400e` | `var(--color-warning-text)` |
| `#dc2626` | `var(--color-danger)` |
| `#fecaca` | `var(--color-danger-bg)` |
| `#991b1b` | `var(--color-danger-text)` |
| `#fef2f2` | `var(--color-danger-soft-bg)` |
| `#dbeafe` | `var(--color-info-bg)` |
| `#1e40af` (as info text) | `var(--color-info-text)` |
| `6px` radius | `var(--radius-sm)` |
| `8px` radius | `var(--radius-md)` |
| `10px` radius | `var(--radius-lg)` |
| `'Inter', -apple-system, ...` | `var(--font-sans)` |
| `0 1px 3px 0 rgba(0,0,0,0.05)` | `var(--shadow-sm)` |
| `0 4px 12px rgba(0,0,0,0.06)` | `var(--shadow-md)` |
| `0 10px 25px rgba(0,0,0,0.1)` | `var(--shadow-lg)` |
| `1600px` max-width | `var(--content-max-width)` |

If the current codebase has drifted from this table (different hex values found during step 1 of the execution procedure below), extend the token list to match reality rather than forcing values that no longer exist.

## Sidebar nav specification

Give this spec verbatim to `vue-expert` when delegating the `App.vue` redesign:

- `.app` changes from `flex-direction: column` to `flex-direction: row`.
- Replace `<header class="top-nav">...</header>` with `<aside class="sidebar">`:
  - Width `var(--sidebar-width)` (240px) expanded, `var(--sidebar-width-collapsed)` (72px) collapsed — see "Collapsible sidebar + icon set" below for the toggle and responsive behavior.
  - `background: var(--color-surface)`, `border-right: 1px solid var(--color-border)`, `position: sticky; top: 0; height: 100vh; overflow-y: auto`.
  - Internal layout: `display: flex; flex-direction: column`.
- Sidebar contents, top to bottom:
  1. `.sidebar-logo` — company name + subtitle, stacked vertically (the current version has them inline on one baseline; stack them since the sidebar is narrow), plus the collapse toggle button. Padding `var(--space-6) var(--space-5)`, bottom border `var(--color-border-subtle)`.
  2. `.sidebar-nav` — vertical `<nav>` of full-width `router-link` rows (not pills): `display:flex; align-items:center; gap: var(--space-3); padding: var(--space-3) var(--space-5); border-radius: var(--radius-sm); margin: 0 var(--space-2)`. Each row is an icon (see icon set below) plus a text label span. Inactive text `var(--color-text-muted)`; hover `background: var(--color-border-subtle); color: var(--color-text-heading)`; active `background: var(--color-brand-bg); color: var(--color-brand)` plus `border-left: 3px solid var(--color-brand)` (replacing the current bottom `::after` accent bar — a vertical nav reads active state with a left edge, not a bottom one).
  3. `.sidebar-footer` — pinned to the bottom via `margin-top: auto`. Contains `<LanguageSwitcher/>` then `<ProfileMenu/>`, stacked vertically, each full width, separated by `border-top: 1px solid var(--color-border-subtle)`, padding `var(--space-4) var(--space-5)`. Both components accept a `collapsed` boolean prop so their text labels hide and their icon/avatar centers when the sidebar is collapsed.
- Nav item order unchanged: Overview (`/`), Inventory (`/inventory`), Orders (`/orders`), Finance (`/spending`), Demand Forecast (`/demand`), Reports (`/reports`).
- Wrap `<FilterBar/>` and `<main>` together in a new `<div class="content-area">` (`flex: 1; display: flex; flex-direction: column; min-width: 0`), which becomes the sidebar's sibling inside `.app`.
- `.main-content` becomes: `flex: 1; max-width: var(--content-max-width); width: 100%; margin: 0 auto; padding: var(--space-6) var(--space-8);` — same visual padding as before, just no longer centered against the full viewport width since the sidebar now takes 240px on the left.

## Collapsible sidebar + icon set

The sidebar supports a manual collapse toggle (240px ↔ 72px icon-only) and auto-collapses below a viewport breakpoint.

### State management

In `App.vue`'s `setup()`, add:
```js
const isCollapsed = ref(false)
const isSmallScreen = ref(window.innerWidth <= 1024)
const updateScreenSize = () => { isSmallScreen.value = window.innerWidth <= 1024 }
onMounted(() => window.addEventListener('resize', updateScreenSize))
onUnmounted(() => window.removeEventListener('resize', updateScreenSize))
const effectiveCollapsed = computed(() => isCollapsed.value || isSmallScreen.value)
```
Bind `:class="{ collapsed: effectiveCollapsed }"` on `<aside class="sidebar">`. The 1024px breakpoint is a plain JS/CSS number (not a token — CSS custom properties can't be read inside `@media` conditions), chosen because it's below the smallest desktop viewport where the current 1600px `--content-max-width` layout still looks intentional.

### Toggle button

Place a small icon button in `.sidebar-logo` (top-right corner), always visible regardless of screen size:
```html
<button class="sidebar-toggle" @click="isCollapsed = !isCollapsed" :aria-label="isCollapsed ? 'Expand sidebar' : 'Collapse sidebar'">
  <svg width="16" height="16" viewBox="0 0 16 16" fill="none" :style="{ transform: isCollapsed ? 'rotate(180deg)' : 'none' }">
    <path d="M10 3L5 8L10 13" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
  </svg>
</button>
```
On small screens (`isSmallScreen`), the manual toggle still renders but has no effect while the screen stays small — `effectiveCollapsed` is already forced `true` by the OR; clicking it only matters once the viewport widens back past the breakpoint.

### Collapsed-state CSS

When `.sidebar.collapsed`: `width: var(--sidebar-width-collapsed)`; hide every text label (`.sidebar-logo h1`, `.subtitle`, `.nav-label`, `.language-label`, `.profile-name`) via `display: none`; center icons (`justify-content: center` on nav rows and footer buttons); keep icons at a fixed 20px/24px so the collapsed rail doesn't jitter in width as labels disappear.

### Nav icon set

Add one inline SVG icon per nav item, inserted before each label span, matching the existing hand-drawn stroke style already used in `ProfileMenu.vue`/`LanguageSwitcher.vue` (`stroke="currentColor"`, `stroke-width="1.5"`, `stroke-linecap="round"`, `viewBox="0 0 20 20"`, no icon library dependency):

- **Overview**: `<path d="M3 8.5L10 3L17 8.5V16C17 16.5523 16.5523 17 16 17H12V12H8V17H4C3.44772 17 3 16.5523 3 16V8.5Z" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"/>`
- **Inventory**: `<path d="M3 6L10 2.5L17 6M3 6L10 9.5M3 6V14L10 17.5M17 6L10 9.5M17 6V14L10 17.5M10 9.5V17.5" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"/>`
- **Orders**: `<path d="M3 3H4.5L6.5 13H15.5L17 6H5.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="7.5" cy="16.5" r="1.25" stroke="currentColor" stroke-width="1.5"/><circle cx="14.5" cy="16.5" r="1.25" stroke="currentColor" stroke-width="1.5"/>`
- **Finance**: `<circle cx="10" cy="10" r="7.5" stroke="currentColor" stroke-width="1.5"/><path d="M10 5.5V14.5M12.5 7.5C12.5 6.4 11.4 5.5 10 5.5C8.6 5.5 7.5 6.4 7.5 7.5C7.5 8.6 8.6 9.3 10 9.5C11.4 9.7 12.5 10.4 12.5 11.5C12.5 12.6 11.4 13.5 10 13.5C8.6 13.5 7.5 12.6 7.5 11.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>`
- **Demand Forecast**: `<path d="M3 14L8 9L11.5 12.5L17 6" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M12.5 6H17V10.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>`
- **Reports**: `<path d="M6 2.5H12L16 6.5V16C16 16.5523 15.5523 17 15 17H6C5.44772 17 5 16.5523 5 16V3.5C5 2.94772 5.44772 2.5 6 2.5Z" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"/><path d="M8 10H13M8 13H13" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>`

### Dropdown direction fix (flagged risk)

`ProfileMenu.vue` and `LanguageSwitcher.vue` currently position their dropdowns with `top: calc(100% + 0.5rem); right: 0`, which assumes a top bar with room below. Moved into a bottom-pinned sidebar footer, a downward-opening dropdown would render (partially or fully) below the viewport. Both components must change their `.dropdown-menu` positioning to:

```css
.dropdown-menu {
  bottom: calc(100% + 0.5rem);
  left: 0;
  /* remove top/right */
}
```

`left: 0` (not `right: 0`) because the dropdown min-widths (280px for ProfileMenu, 160px for LanguageSwitcher) exceed the 240px sidebar width — anchoring left lets them overflow rightward over the content area instead of clipping against the sidebar's left edge.

### Missing i18n key

The current template hardcodes the string `Reports` instead of using `t('nav.reports')` like every other nav label. Add `reports: 'Reports'` to the `nav` block in `client/src/locales/en.js`, and the Japanese equivalent to `client/src/locales/ja.js`, then update the template to use `t('nav.reports')`. These are plain `.js` data files — edit them directly, no delegation needed.

## Global styles migration list

In `App.vue`'s global `<style>`, convert these selectors from hardcoded values to tokens (1:1 per the lookup table above): `body` (background/color/font-family), `.stat-card` and its `.warning`/`.success`/`.danger`/`.info` variants, `.card`/`.card-header`, `table`/`thead`/`th`/`td`, `.badge.*` variants, `.loading`/`.error`.

## Execution procedure

1. Read `client/src/App.vue`, `client/src/main.js`, and the `<style>` blocks of the 6 routed views to confirm the hardcoded values still match the lookup table above. If the palette has drifted, extend the token list rather than forcing stale values.
2. Confirm `client/package.json` has no icon library dependency.
3. Delegate one `vue-expert` task covering `client/src/App.vue`, `client/src/components/FilterBar.vue`, `client/src/components/ProfileMenu.vue`, and `client/src/components/LanguageSwitcher.vue` together (they're interdependent — the sidebar restructure, the collapse/icon behavior, and the dropdown-direction fix must land in the same change): add the `:root` tokens, replace the top nav with the sidebar per the spec above, wire up the collapse toggle + icon set + responsive breakpoint per "Collapsible sidebar + icon set", add the `collapsed` prop to `ProfileMenu`/`LanguageSwitcher`, migrate all global styles to tokens, and fix the two dropdown components' positioning.
4. Delegate a second, separate `vue-expert` task for a token-substitution-only pass over `client/src/views/Dashboard.vue`, `Inventory.vue`, `Orders.vue`, `Spending.vue`, `Demand.vue`, and `Reports.vue`: replace hardcoded colors/spacing/radius in each file's `<style scoped>` with the matching token. No markup, structural, or component changes in this pass.
5. Edit `client/src/locales/en.js` and `client/src/locales/ja.js` directly to add the `nav.reports` key, and update the `Reports` nav-link template text to `t('nav.reports')` (part of step 3's App.vue delegation, or done directly here since these two files are plain JS).
6. Do not touch `client/src/views/Backlog.vue` (orphaned — no route or nav entry) or `client/src/main.js` (no router changes needed; the sidebar is pure `App.vue` markup).
7. Verify with Playwright: confirm dev servers are running on `localhost:3000`/`localhost:8001` (start them if not). Navigate to `http://localhost:3000/`, snapshot, confirm the sidebar renders with all 6 links (icon + label) and "Overview" highlighted active. Navigate to `http://localhost:3000/inventory`, snapshot again, confirm the active state moved and the layout didn't break. Click the profile menu and language switcher to confirm their dropdowns open upward without clipping. Click the collapse toggle and confirm the sidebar shrinks to icon-only and labels hide. Resize the viewport below 1024px and confirm the sidebar auto-collapses to icon-only even without clicking the toggle. Take screenshots of both routes and of the collapsed state.
8. Report a short summary of files changed and the verification result.

## Verification checklist

- Sidebar renders on all 6 routes; no leftover `.top-nav`/`.nav-tabs` markup or CSS remains.
- Active route is highlighted in the sidebar (left accent bar + background + text color) and matches the current route.
- `FilterBar` still renders and filtering still works (spot-check one filter change).
- `ProfileMenu` and `LanguageSwitcher` dropdowns open and close correctly from their new sidebar-footer position, without clipping off-screen.
- Collapse toggle shrinks the sidebar to icon-only (72px) and expands it back; all 6 nav icons remain visible and clickable when collapsed.
- Below the 1024px breakpoint, the sidebar auto-collapses to icon-only regardless of the manual toggle state.
- No visual regression in tables, badges, or cards on at least two views — colors should look the same, just token-sourced now.
- No hardcoded hex colors remain in `App.vue`'s global `<style>` outside the `:root` block.
- Every `.vue` file change was made by the `vue-expert` subagent, never by this skill's own orchestrating Claude directly.
