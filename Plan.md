# Plan: design source for the UI service (revised)
 
Replaces `design_source_parity` and the earlier plan.md. Ship the core branch today.
 
## Decisions (locked)
| Topic | Decision |
|---|---|
| Brownfield, module already has a UI | Keep the existing UI. Copy nothing. Ignore any attachment and record a warning |
| "Has a UI" detection | By framework, not by kit: react / next / vue / @angular/core / svelte in the module's `package.json`, OR any `.tsx/.jsx/.vue/.svelte` file under the module (excluding `node_modules`). Kit detection only describes the UI; it no longer decides whether one exists |
| Brownfield, no UI | Same as greenfield (attachment, else Concierto) |
| Readable attachment | It IS the design. Shipped unchanged, read in full by planner and worker. Never translated into an MUI theme, never mixed with Concierto |
| Readable but won't compile/parse | Ship it raw on the same read-the-file path. No Concierto |
| Unreadable attachment (storage error, oversize) | Concierto + warning. Never silent |
| No attachment | Concierto kit, read in full by the worker |
| Design defects | Soft gate: 2 repair rounds with a fix list, then finish with warnings. Design never fails a build and never blocks Gate 4. Applies to both `design_mismatch` and `stylesheet_mismatch` |
| Warnings | Build report (manager sees them). No product UI notice yet |
| Parser vs no parser | One core branch, plus a `DESIGN_CODEGEN` flag (default on = current parser/codegen). Compare both on the same build, then decide |
| Components | MUI + Concierto kit. No shadcn |
| Sass/Less | Compiled to CSS in the control plane (`sass` and `less` added to the image). The compiled CSS then takes exactly the `.css` path. If compiling fails, the original is shipped raw (see "Readable but won't compile") |
 
## Resolution flow
```
UI service
├─ module has UI code? ── yes → user_repo: keep existing UI, copy nothing,
│                                ignore attachment (+warning)
└─ no
   ├─ attachment requested?
   │   ├─ readable    → .scss/.sass/.less: compile to CSS first,
   │   │                 then ship to src/styles/, read-the-file rule
   │   │                 (flag on + CSS: also manifest/codegen as today)
   │   │                 compile fails → ship original raw (+warning)
   │   └─ unreadable  → Concierto kit + warning
   └─ none → Concierto kit, read-the-file rule for the kit
```
 
## Tasks
 
**T0. Verify the feedback flow (read-only Cursor check, ~15 min).** Do design-change feedback runs use the same worker and AGENTS.md? Is `src/theme.ts` hash-locked or only seeded? What happens today when a run edits a locked file? Is there an existing build-report / warnings structure, and an existing per-worker finish-refusal counter? The answers decide T7, T9 and T10.
 
**T1. "Has a UI" by framework.** `app/design/resolve.py` (`_repo_style` and the extend branch, ~:388-412, :499-512) and `ui_kit.py`. Add `module_has_ui(module_path)`. If true, return `user_repo` BEFORE the upload branch: the attachment is ignored, nothing is copied, and the warning `attachment_ignored_existing_ui` is recorded. Keep `kit_for_module` only to describe the kit in the prompt.
 
**T2. Existing-UI prompt.** `render.py` (:75-76, :203-218). For `user_repo`, the worker gets: "follow the existing UI's components and styling; add no new theme, kit or UI library". Remove the Concierto token list and "build src/theme.ts" text from this path.
 
**T3. Brownfield without UI = greenfield.** `resolve.py:146-147`. When extend and `module_has_ui` is false, drop `tokens_only`, so `clone_payload` ships the attachment or the Concierto kit exactly like a new service.
 
**T4a. Compilers in the control-plane image.** In the Dockerfile, next to the existing `node` binary, install pinned `sass` (dart-sass, pure JS) and `less`. Add `app/design/compile.py` with `compile_style(path) -> (css, error)`:
- `.scss` via `sass --no-source-map`, `.sass` via `sass --indented --no-source-map`, `.less` via `lessc --no-js` (inline JavaScript off).
- Run in a temp directory containing only the uploaded file, as a subprocess with a 15 s timeout. Capture stderr as the error.
- Imports: the upload is a single file, so `@use`/`@import` of missing partials fails, and that takes the raw path. Plain CSS `@import url(...)` (e.g. Google Fonts) passes through unchanged. Block Less remote imports: if `lessc` would fetch an `http(s)` import, reject it as a compile failure.
- The output is UTF-8 CSS. Cap it at the same 512 KB limit as uploads.
 
**T4. Read-the-file path for every readable attachment.** `resolve.py:392-403, 440-446`, `render.py:111-139`, `worktree.py:424-494`.
- Copy the original file to `src/styles/` unchanged (hash-locked).
- Planner: inline the file up to 120,000 characters (as today for .css).
- Worker AGENTS.md design section (all formats, at the top):
  1. Read `src/styles/<file>` in full before writing UI.
  2. Import it once globally (`app/layout.tsx` or `src/main.tsx`).
  3. Use its component classes where they exist.
  4. Everything else uses its CSS variables. No raw colours, fonts or sizes.
  5. Build missing components from those variables only.
  6. Add no other UI library or theme on top.
  7. Design changes go in the override file (see T9).
- `.scss`/`.sass`/`.less`: run T4a first. On success, ship the compiled `src/styles/<name>.css` (the file the service imports and the worker reads) plus the original next to it for reference. The compiled CSS then follows the `.css` rules exactly, so with the flag on it can get the manifest/codegen. The service needs no `sass`/`less` package.
- Compile failure: ship the original raw and record the warning `design_compile_failed` with the compiler error. For `.scss`/`.sass` the worker adds the `sass` package and imports the file directly. For `.less` the worker converts it to `src/styles/<name>.css`, keeping all variables. No Concierto.
- Token `.json`: copy it. Keep `src/theme.tokens.ts` generation only when the JSON maps to tokens; otherwise use the read-the-file rule.
- A `.css` that misses the role vocabulary takes this path, NOT the MUI-translation prompt. Delete the "translate this file into src/theme.ts" prompt for attachments.
- With `DESIGN_CODEGEN` on and `.css` in stylesheet mode: also generate `src/design/` components as today.
 
**T5. Unreadable attachment → Concierto + warning.** `load.py:40-64`. Distinguish "no style documents" from "style documents requested but unreadable/oversize". The second case uses Concierto and records the warning `attachment_unreadable` (file name + reason). Never call `resolve_design` with a silently emptied list.
 
**T6. Concierto: read the kit, one consistent message.**
- `render.py:16-35, 66-78`: replace the short token list with a "read these files first" block: `src/design/concierto/theme.ts`, each shipped component, `.design/concierto/DESIGN.md`. Compose `conciertoThemeOptions` in `src/theme.ts`. Use AppShell and PageHeader always; use StatusChip, LoadingState, EmptyState and ErrorState whenever the UI shows a status or one of those states.
- Skills: `stack.nextjs.md:86-87` (hard rule 5), `stack.nextjs.md:51-52`, `stack.react.md:84-89`, `role.ui-design.md:159` all point to the kit. No "author your own StatusChip", no "build a theme from 2 tokens".
- `REQUIRED_COMPONENTS` stays AppShell + PageHeader. Add a duplicate check instead: flag locally authored StatusChip, LoadingState, EmptyState, ErrorState, AppShell or PageHeader equivalents (by file/export name under `src/components/`).
- `check.py`: accept the `../src/design/concierto` import form from `app/layout.tsx` for Next.
 
**T7. Soft design gate.** `defects.py:28-30, 135-137`, `smoke_gate.py:336-357`, config near `config.py:1128`.
- Both `design_mismatch` and `stylesheet_mismatch`: refuse finish while `design_fix_attempts < MAX_DESIGN_FIX_ATTEMPTS` (default 2), with an actionable list (file:line, wrong value, token/component to use).
- After that, allow finish and record `design_defects_remaining` warnings.
- Smoke does not mark the worker blocked for design kinds. Do NOT add them to `PHASE2_GATING_BLOCKER_KINDS`.
- Reuse an existing refusal counter if T0 finds one.
 
**T8. Wider colour check.** `check.py:31, 111-126, 319-325`. Roots: `src/`, `app/`, `frontend/`. Files: `.ts`, `.tsx`, `.css`, `.scss`. Patterns: hex, `rgb(`, `rgba(`, `hsl(`, `hsla(`. Excluded: theme files, `src/design/**`, `src/styles/**` (the shipped design), the override files.
 
**T9. Override "change door" (only if T0 shows feedback goes through the locks).** Add an unlocked `src/styles/overrides.css`, imported after the design file. Make sure the second argument of `src/theme.ts` is editable (if `theme.ts` is hash-locked, unlock it; lock only kit files and the shipped design file). AGENTS.md line: "Design change requests go in overrides.css or the theme.ts override object; never edit locked design files. An explicit user request beats DESIGN.md rules." Exclude the override files from T8.
 
**T10. Design warnings in the build report.** One helper, `record_design_warning(process_id, code, message)`, using the existing report/defect store if T0 finds one. Codes: `attachment_ignored_existing_ui`, `attachment_unreadable`, `design_compile_failed`, `design_defects_remaining`.
 
**T11. `DESIGN_CODEGEN` flag.** Default on (current behaviour). When off: skip `build_manifest`/codegen and the token modes. Every attachment takes the T4 path, and a lightweight check runs instead of `expect.json`:
- the design file is imported
- no raw colours (T8)
- at least some of the file's own class names (extracted with a regex) are used in the source
 
**T12. Tests.**
- Replace "extend never ships the stylesheet" and "extend Concierto copies nothing" with:
  - existing UI (incl. a Mantine `package.json` fixture) copies nothing and ignores the upload with a warning
  - extend without UI ships the attachment or the kit
  - unreadable → Concierto + warning
  - unparseable `.css`/`.scss` → shipped raw, no Concierto, no MUI-translate prompt
- Gate: attempts 1-2 refuse, attempt 3 finishes with warnings; a code error still blocks.
- Check: catches `frontend/` and rgba; ignores the override files.
- Flag off: no `src/design/` generated, lightweight check runs.
- Compile: an Atelier-equivalent `.scss` (variables + nesting) gives the same manifest as the `.css`; a `.less` fixture compiles; broken Sass → raw + `design_compile_failed`; Less with inline JavaScript or a remote import → compile failure; a hanging compile is stopped by the timeout.
 
## Order
1. T0 (decides T7/T9/T10 details)
2. Core, today: T1, T2, T3, T5, T6, T7, T8, T10 + their tests
3. T4a (image + compile.py), then T4 (read-the-file for all formats) + tests. Rebuild and redeploy the control-plane image
4. T9 if T0 says so
5. T11 flag, then the comparison build
 
## Verification (real builds; screenshots for the manager)
1. Greenfield Next.js, no attachment: Concierto kit imported, Poppins loaded via @fontsource, 0 stray colours, no duplicate kit components.
2. Greenfield React, no attachment: same (regression).
3. Greenfield + `atelier-design-language.css`, flag on AND flag off: compare screenshots. This is the parser-vs-no-parser decision.
4. Greenfield + a `.scss` file and + a `.less` file: compiled CSS shipped in `src/styles/`, no sass/less package in the service, design followed. Plus one broken `.scss`: raw file shipped, `design_compile_failed` in the report.
5. Brownfield helpdesk-ui (Mantine) + attachment: existing UI kept, nothing copied, `attachment_ignored_existing_ui` in the report.
6. Brownfield repo without a UI: behaves like 1 or 3.
7. Unreadable attachment (simulate a store error): Concierto + `attachment_unreadable` warning.
8. Force a design defect: two repair rounds, then the build finishes with warnings and is not failed.
9. pytest: `tests/test_design_*.py tests/test_ui_design_skill.py` all pass.
 
## Postponed
- A product UI notice for warnings
- Gap-fill rule (brand from file, neutrals from Concierto)
- Spec `ui_rules` mixing owner colours into the Concierto theme (render.py:67-74)
- Deleting the parser/codegen code (decide after verification build 3)
