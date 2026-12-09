---
name: figma-polish
description: Use when refining layout, spacing, semantic tokens, interactive states, accessibility, or responsive details on an existing screen against Figma, screenshots, or QA feedback.
---

# Skill: Polish UI Against Figma & UX Standards

Follow all invariants, plugin precedence, and verification rules in `.agents/rules/frontend.md` (Sections 0–6).

## Inputs (from user prompt)
- **Target screen/files:** Feature folder (`src/features/<feature>/`), specific components, or route path to refine.
- **Comparison source / QA feedback:** Figma URL / node ID, Figma screenshots, rendered screenshots (or running local URL), and/or explicit visual/UX QA punchlist.
- **Scope constraints (optional):** Target breakpoints, light/dark theme checks, and whether shared `src/components/ui/*` or global tokens may change (default: **NO**).
- **Mode:** Follows Section 1 plan vs. execute-directly rules in `.agents/rules/frontend.md` (except **STOP and ask** if shared `ui/*` or global tokens must change without prior approval).

## Steps

1. **Inspect Reference, Current Code & Design System**
   - Verify a concrete comparison source or QA punchlist exists; if missing or Figma MCP extraction fails, **STOP and ask** before editing (even when executing directly — NEVER invent arbitrary tweaks).
   - If comparing against a Figma URL/node ID via Figma MCP: call `create_session` for the `fileKey` and pass `sessionId` to subsequent file tools; invoke `figma-design-to-code` (and `figma-implement-motion` if animated) BEFORE `get_design_context`, pass `skillNames` on `get_design_context` only, inspect a screenshot, and expand sparse child nodes in parallel.
   - Read target feature components, styles, parent layout/route files, theme tokens (Tailwind v4 `@theme` or v3 config), `cn()`, z-index conventions, icon library, and `src/components/ui/`.
   - If the app is already running and browser inspection tools are available, run a strictly read-only check across `Target Viewports` (from Section 0 or desktop/tablet/mobile defaults) without triggering write/delete mutations.
   - Map wiring to preserve untouched: `mock.ts` or `queries.ts`, URL `searchParams`, stable Table refs (`EMPTY_ROWS`, `columns`, `getRowId`), RHF/Zod (`errors.root`, validation), i18n/formatters, `isLoading && !data` / `isError && !data` guards, and existing test selectors/accessible names.
   - Invoke `modern-web-guidance` FIRST only if authoring new non-trivial HTML/CSS/DOM polish patterns outside existing UI Kit wrappers.

2. **Audit Deltas & Confirm Plan (if required by Section 1 — or if shared `ui/*` / global tokens need changes)**
   - Output a concise punchlist aligned with Section 6 of `.agents/rules/frontend.md` (covering **File Scope**, **Assumptions / Open Questions**, and verified deltas grouped by Layout & Hierarchy, Spacing/Typography/Tokens, Interactive/Edge States, and Responsive/Overflow/A11y — do NOT invoke `superpowers:brainstorming` spec docs).
   - Separate any discrepancy originating in `src/components/ui/*` or global tokens — propose a safe feature-level `cn()` override vs. explicit approval for a shared change (NEVER silently mutate shared UI primitives).
   - **STOP and wait for user approval** before editing files (when confirmation is required above).

3. **Apply Surgical UI/UX Polish (Zero Logic Regression)**
   - **Preserve logic & dynamic content:** Do NOT alter API contracts, `queries.ts`, `schema.ts`, `mock.ts` boundaries, loaders/search validation, RHF submission/error logic, test selectors, dynamic bindings, i18n keys, or `Intl` formatters (never replace dynamic copy with Figma placeholder text).
   - **Shared primitive & Tailwind safety:** Apply feature-level adjustments via variant props and `cn()`. NEVER build dynamic Tailwind classes via string interpolation (`` `gap-${n}` ``), break `asChild` forwarding on Dialog/Sheet/Popover/DropdownMenu/Tooltip triggers, or add `px` arbitrary values where semantic scale works (snap 1–2px Figma rounding artifacts).
   - **Sticky, overflow & z-index integrity:** NEVER add `overflow-hidden` to ancestors of `position: sticky` (use `overflow-clip`), ensure `focus-visible` rings stay unclipped (`focus-visible:ring-inset`), and respect z-index layering so sticky bars never overlap portaled overlays.
   - **Zero CLS & responsive single DOM:** Whenever polish changes heights, padding, table density, or grid columns, update Skeletons, Empty, and Error states to match. Reflow responsive layouts on a single DOM tree (NEVER duplicate stateful filters, RHF inputs, or `id`-linked controls with `hidden md:block`/`md:hidden`). Keep hover/active border widths and font weights constant (no layout jitter) and add no focus-breaking `key` props to inputs.
   - **Assets & stability:** Follow Sections 3–4 of `.agents/rules/frontend.md` for local Figma assets (prune 100%-occluded stacked Figma image layers, convert multi-MB/raster PNGs to crisp lossless/high-quality `.webp` `<= 2x` render size, set intrinsic `width`/`height` + `decoding="async"`, keep SVG root dimensions untouched unless path-animated, put `fetchPriority="high"` on 1–2 LCP candidates without `loading="lazy"`), icon hit targets, below-fold `loading="lazy"`, and stable Table (`EMPTY_ROWS`, `columns`, `getRowId`) / component references.

4. **Verify & Report**
   - Execute Section 6 **Verification gate** in `.agents/rules/frontend.md`, plus a non-destructive browser re-check across target breakpoints if the dev server is running (confirm zero overflow/clipping and stop once verified deltas are resolved).
   - Report briefly: polished deltas by category, modified files, any deferred shared-primitive/token items, and verification results.
