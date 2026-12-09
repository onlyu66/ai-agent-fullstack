---
name: extract-component
description: Use when creating a reusable UI component from Figma specs or repo UI tokens, or extracting duplicated UI blocks into shared primitives, composites, or feature-local components.
---

# Skill: Extract or Build Reusable UI Component

Follow all invariants, plugin precedence, and verification rules in `.agents/rules/frontend.md` (Sections 0–6).

## Inputs (from user prompt)
- **Source:** Figma component URL/node ID/spec, repo UI Kit baseline, OR existing file path(s) / duplicated UI block(s) to extract.
- **Target tier:**
  - **Tier 1 (Shared Library):** `src/components/ui/` (pure, RHF-free primitives & specialized inputs such as `PasswordInput`, `NumericInput`, `SearchInput`, `Combobox`), `src/components/form/` (generic `FormField` layout + typed RHF `useController` wrappers like `RHFInputField`, `RHFPasswordField`, `RHFNumberField`), or `src/components/` (cross-feature composite reused in 2+ places).
  - **Tier 2 (Feature-Local):** `src/features/<feature>/components/` or `src/features/<feature>/<sub-screen>/` (lightweight split inside a feature or sub-screen PR).
- **Callers to migrate (optional, refactor mode):** Only explicitly targeted files (NEVER unrequested repo-wide sweeps).
- **Mode:** Follows Section 1 plan vs. execute-directly rules in `.agents/rules/frontend.md`.

## Steps

1. **Inspect Source, Existing Primitives & Repo Conventions**
   - Verify a concrete source exists (Figma URL/node ID, explicit spec, existing files to refactor, OR standard UI primitive derived from existing repo UI Kit tokens). **STOP and ask** only if visual styling is genuinely unspecified with no Figma source, no refactor source, and no repo UI Kit baseline to follow.
   - In *Figma mode*: call `create_session` for the `fileKey` and pass `sessionId` to subsequent file tools; invoke `figma-design-to-code` (and `figma-implement-motion` if animated) BEFORE `get_design_context`, pass `skillNames` on `get_design_context` only, inspect a screenshot, and expand sparse nodes in parallel.
   - Scan `src/components/ui/`, `src/components/form/`, and `src/components/` first to reuse or backward-compatibly extend an existing primitive before creating a new one.
   - Inspect repo conventions: React 19 `ref` prop vs. React 18 `forwardRef` + `displayName`, ref-merging helper, `cva` + `VariantProps`, `data-slot`, `cn()`, Radix `Slot`/`Slottable` (`asChild`), CSS theme tokens (Tailwind v4 `@theme` or v3 config), icon library, and test setup (avoid unnecessary barrel `index.ts` files).
   - In *Refactor mode*, read all target callers in full to preserve layout classes (`w-full`, `min-w-0`, `shrink-0`), RHF (`register`/`Controller`), TanStack Table bindings, `aria-*` wiring, and test selectors.
   - Invoke `modern-web-guidance` FIRST only if building new non-trivial HTML/CSS/DOM patterns outside existing UI Kit wrappers.

2. **Design Public API & Confirm Plan (if required by Section 1 of `.agents/rules/frontend.md`)**
   - Present the concise 4-item plan per Section 6 (reuse/extend vs. new component + target tier, public API/variants/`ref`/`asChild` surface, files to create & callers to migrate, and open ambiguities — do NOT invoke `superpowers:brainstorming` spec docs).
   - **STOP and wait for user approval** before editing or creating files.

3. **Implement Component (Tiered Complexity)**
   - **Tier 2 (`src/features/<feature>/components/` or `<sub-screen>/` — lightweight split):** Keep props simple and domain-clear, follow Section 3 & 5 rules (no `any`, no inline sub-components, semantic HTML/tokens), and avoid unnecessary `cva`/`asChild`/library ceremony unless needed.
   - **Tier 1 (`src/components/ui/`, `src/components/form/`, `src/components/` — full library contract):**
     - **Portability & compatibility:** Strictly zero feature `queries.ts`, `mock.ts`, `schema.ts`, DTOs, `Route` imports, hardcoded feature copy, or baked outer margins/widths (`mt-*`, `col-span-*`, fixed frame widths). Preserve 100% backward compatibility when extending existing primitives.
     - **Composable API & types:** Prefer `cva` variants + composition (`children`, compound sub-components, clean slot props) over boolean flag explosion (`showIcon`, `hasFooter`, `titleClassName`). Extend native props with `Omit<React.ComponentProps<...>, ...>` on conflicts (`size`, `value`, `onChange`, `color`), export prop/variant types alongside the component, preserve TS generics (`DataTable<T>`, `Combobox<T>`), and hoist empty array/object defaults outside the component.
     - **DOM props, events, `ref` & `asChild`:** Destructure custom/`cva` props before spreading `...props` onto the DOM element and merge caller `className` last via `cn(...)`. Compose internal handlers with caller handlers (`props.onClick?.(e)` first, honoring `if (e.defaultPrevented) return` before internal side effects unless non-canceling instrumentation runs alongside). Forward `ref` cleanly (React 19 `ref` prop or React 18 `forwardRef` + `displayName`) and merge internal `useRef`s with the forwarded `ref`. With `asChild`, enforce single-element child or `Slottable` around sibling icons/spinners, and set default `type="button"` ONLY when `!asChild`.
     - **Interactive, RHF (`useController`), Popover/Combobox, File & Numeric controls:**
       - Keep `src/components/ui/*` pure and decoupled from `react-hook-form`; put RHF-bound adapters in `src/components/form/` using `useController({ control, name })` with explicit `Control<TFieldValues>` & `Path<TFieldValues>` generics (prefer explicit `control` over `useFormContext` for strict typing and isolated per-field re-renders), passing `field.value ?? ""` for controlled text inputs and forwarding `field.ref` so `shouldFocus: true` works.
       - Use `useId()` (`id ?? generatedId`) for internal `htmlFor`/`aria-describedby`/SVG IDs. Support controlled props (`value`/`onChange`/`onBlur`/`name`/`disabled`) without stale `useEffect` state mirroring, and forward `id`, `aria-invalid`, and `aria-describedby`.
       - *Popover / Combobox controls:* Attach `field.ref` to the focusable trigger button, avoid firing premature `onBlur` when focus enters the popover search input, and prevent `Enter` in search inputs from submitting an outer `<form>`.
       - *File & Numeric controls:* Reset `input.value = ""` after file selection so re-picking a removed file fires `onChange` and revoke internal `URL.createObjectURL`s; guard `input type="number"` mouse-wheel scroll or parse formatted locale numbers back to raw `number | undefined`.
     - **Visuals:** Follow Section 3 of `.agents/rules/frontend.md` (local Figma assets without altering SVG root dimensions unless path-animated, no hover/active layout jitter, `overflow-clip` around `position: sticky` children, `focus-visible:ring-inset` where clipped, `tabular-nums` on metrics).

4. **Migrate Callers & Add Focused Tests**
   - *Refactor mode:* Replace targeted blocks in approved callers preserving behavior, layout, bindings, and test selectors; remove dead local code within touched files only.
   - *Figma mode:* Do NOT add throwaway playground routes into production `src/routes/`.
   - For Tier 1 primitives when a test runner is configured in Section 0 or `package.json`: add focused unit tests for non-trivial variants, controlled/RHF/Combobox interactions, `asChild`/keyboard behavior, and accessibility attributes (plus existing primitive tests if extended).

5. **Verify & Report**
   - Execute Section 6 **Verification gate** in `.agents/rules/frontend.md` (ensuring repo-wide typecheck passes across consumers if a shared primitive was extended).
   - Report briefly: file path, tier & exported API, reused/extended primitives, migrated callers, and verification results.
