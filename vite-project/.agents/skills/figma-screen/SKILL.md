---
name: figma-screen
description: Use when implementing a new UI-only frontend screen or feature from Figma designs, screenshots, or UI layout specs before API integration.
---

# Skill: Build UI Screen from Figma (Mock Only)

Follow all invariants, plugin precedence, and verification rules in `.agents/rules/frontend.md` (Sections 0–6).

## Inputs (from user prompt)
- **Figma source:** Figma URL / node ID (for Figma MCP), screenshots, or explicit UI layout spec.
- **Target feature/route:** Feature or sub-screen folder (`src/features/<feature>/` or `src/features/<feature>/<sub-screen>/`) and route path (`src/routes/...`).
- **Scope & interactions:** Interactive flows (table, filters, form, modal/drawer, tabs) and responsive targets.
- **Mode:** Follows Section 1 plan vs. execute-directly rules in `.agents/rules/frontend.md`.

## Steps

1. **Inspect Figma Source & Repo Design System**
   - Verify a concrete Figma source (URL/node ID, screenshot, or UI spec) AND a Vite/React codebase exist; if Figma source is missing, MCP extraction fails, or the workspace has no project scaffold yet, **STOP and ask** before coding (NEVER invent an unprovided layout).
   - For Figma MCP nodes: call `create_session` for the `fileKey` and pass `sessionId` to subsequent file tools; invoke `figma-design-to-code` (and `figma-implement-motion` if animated) BEFORE `get_design_context`, pass `skillNames` on `get_design_context` only, inspect a screenshot, and expand sparse child nodes in parallel.
   - Inspect parent layout routes (`_app` / `_authenticated`), CSS theme tokens (Tailwind v4 `@theme` or v3 config), `cn()`, i18n/formatters, `src/components/ui/` & `src/components/form/`, icon library, toast utility, installed motion library (if any), and neighboring features.
   - Invoke `modern-web-guidance` FIRST only if authoring new non-trivial HTML/CSS/DOM patterns outside existing UI Kit wrappers.

2. **Plan & Confirm (if required by Section 1 of `.agents/rules/frontend.md`)**
   - Present the concise 4-item plan per Section 6 (reused vs. new primitives/mock files, file scope, parent layout placement, UI states & open Figma questions — do NOT invoke `superpowers:brainstorming` spec docs).
   - **STOP and wait for user approval** before editing or creating files.

3. **Create Isolated Mock Data, Types & Form Schemas**
   - Keep domain/UI types in `types.ts` (or `schema.ts`) using raw, API-aligned value shapes (numeric amounts, ISO date strings, typed unions — format at render time via `Intl`/repo helpers). NEVER declare shared types inside `mock.ts` so `/connect-api` can delete `mock.ts` cleanly.
   - Isolate temporary fixtures and placeholder handlers (`onRetry`, mock submit) in `mock.ts` inside the target feature/sub-screen folder (`src/features/<feature>/mock.ts` or `src/features/<feature>/<sub-screen>/mock.ts`): use static, deterministic fixtures with stable unique IDs (no `Math.random()`/`new Date()` during render), realistic edge cases (long Vietnamese copy, large numbers, missing optional fields), and zero fake `/images/...` paths, `window.alert`, or `console.log`.
   - Separate presentational view components (accepting `data: T | undefined`, `isLoading`, optional `isFetching`, `isError`, `onRetry`, and filter/pagination state/callbacks as typed props) from the thin mock container so Storybook/tests can exercise states cleanly without dev-only state-switcher toolbars. Keep `data` undefinable until passing `data ?? EMPTY_ROWS` into `DataTable` so `isLoading && !data` and `isError && !data` work accurately later.
   - Define form Zod schemas in `schema.ts` free of input/output-diverging `.transform()`/`.default()` so `zodResolver` and `z.infer` match, with complete `defaultValues`.

4. **Implement UI, Assets & `/connect-api`-Ready Structure**
   - **Fidelity, tokens & assets:** Render only screen content inside parent layout routes (per Section 3 of `.agents/rules/frontend.md`). Save static Figma assets locally by file type under `src/assets/images/` (`.webp`/raster, using domain prefixes like `auth-avatar-1.webp` or shared names like `logo.webp` rather than per-screen folders) and `src/assets/svg/` (SVG art/icons) per `get_design_context` (or `figma-implement-motion` for path-level `<motion.path>`/`stroke-dasharray` inline SVGs) without keeping expiring Figma MCP URLs or overriding SVG root dimensions: skip/prune any underlying stacked Figma images 100% occluded by opaque foreground layers inside clipped frames, convert visible raster PNGs to crisp `.webp` via available local tools (`convert`/`cwebp`: lossless WebP for logos/UI art, high-quality WebP `<= 2x` render dimensions for photos/decorative blurs without pixelation), set intrinsic `width`/`height` + `decoding="async"`, put `fetchPriority="high"` on 1–2 LCP images (never with `loading="lazy"`), and use Avatar/initials fallbacks for dynamic user imagery.
   - **UI states & motion:** Distinguish truly empty states (primary create CTA) from empty filter/search results (clear-filters CTA); render full-panel skeleton only when `isLoading && !data` (use `isFetching` for non-layout-shifting transition feedback) and full-panel `ErrorState` only when `isError && !data`. Use `motion/react` (or an already-installed motion library) only if installed, else CSS `@keyframes` with `motion-reduce:`.
   - **Handoff-ready wiring (aligned with `/connect-api`):**
     - Keep `src/routes/` thin (never import `Route` back into `src/features/`).
     - *Tables:* Use/create the repo's generic `DataTable` wrapper (hoisted `EMPTY_ROWS`, stable `columns`, `getRowId` on IDs); lift filter/search/pagination controls to the container boundary.
     - *Forms & Dialogs:* Use/create the repo's generic `FormField` wrapper with RHF + `zodResolver`, keep field validation inline per field (and use the repo toast library for auth/server errors so inline alert banners do not clutter card layouts, rendering `formState.errors.root?.message` inline only as a non-toast fallback or explicit form-wide `422` summary), disable submit while loading, and keep modal forms cleanly controlled (`open`/`onOpenChange`, keyed by ID / unmounted on close).
     - Do NOT make real API calls, modify `QueryClient`/router setup, or invent backend endpoints.

5. **Verify & Report**
   - Execute Section 6 **Verification gate** in `.agents/rules/frontend.md` (including browser runtime smoke check if dev server is running).
   - Report briefly: routes/components built, reused vs. created primitives, `mock.ts` boundary ready for `/connect-api`, Figma gaps, and verification results.
