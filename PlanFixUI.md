# Plan: design source fix (ship today)

Based on `context.md` (Cursor audit of c-agentify-backend).

## Decisions
- **Keep MUI + the Concierto kit.** No shadcn. The kit is already built, copied, hash-locked and checked; switching is a separate project.
- **Keep stylesheet mode as is** (codegen + blocking gate). It works and has tests. Don't touch it today.
- **Today's goal:** (a) the company default is followed fully and the build cannot finish if it isn't; (b) brownfield with an existing UI keeps the existing UI, including when a file is attached.
- **Root cause being fixed:** the worker gets conflicting instructions (compose the locked kit vs. restate 2 tokens / author your own StatusChip), and design defects are never sent back to the worker to fix.
- **Design is a soft gate, never a build failure.** Only code errors (compile, tests, runtime) fail a build. Design defects get a bounded repair loop: on finish, the defect list goes back to the worker as fix instructions, up to MAX_DESIGN_FIX_ATTEMPTS (2). After that the build finishes anyway, and the remaining design defects are recorded as warnings for the manager's review.

## Flow after the change
1. `resolve_design` picks the source: upload → repo style → Concierto (unchanged order, except rule 3).
2. New UI service + Concierto: kit copied to `src/design/concierto/`, theme seeded (unchanged).
3. Brownfield (origin=extend) + upload: the upload is ignored, the repo's own style is used, and a warning is recorded.
4. All skill/prompt text tells the worker one thing: compose `conciertoThemeOptions` and use the shipped kit components.
5. `check.py` scans all source roots for stray colours.
6. On finish: code errors block as today. If design defects (`design_mismatch` or `stylesheet_mismatch`) exist and attempts < 2, finish is refused once with an actionable fix list (file, line, wrong value, token to use instead), and the attempt counter goes up. Once attempts reach 2, finish is allowed and the defects are stored as warnings in the build report. Design defects never mark the worker blocked and never block Gate 4.

## Tasks

| # | File | Change | Why | Parallel-safe |
|---|---|---|---|---|
| 1 | `app/skills/content/stack.nextjs.md:86-87` | Replace the "#00367E / Poppins" hard rule with the Concierto rule from `stack.react.md:135-137`: compose `conciertoThemeOptions`; use shipped AppShell, PageHeader, StatusChip and state views from `./design/concierto` | The Next worker is told to restate 2 tokens, which drops spacing, radius and component overrides | yes |
| 2 | `app/skills/content/role.ui-design.md:159` (and `stack.nextjs.md:51-52`, `stack.react.md:84-89` if they conflict) | When the design is Concierto, don't tell the worker to author `src/components/StatusChip.tsx` or its own AppBar/Drawer shell. Point at `./design/concierto` | Removes the second conflicting instruction | yes |
| 3 | `app/orchestration/build_agent/defects.py:135-137`, `smoke_gate.py:336-357`, config.py (near :1128) | Bounded design repair loop for BOTH `design_mismatch` and `stylesheet_mismatch`: refuse finish with the defect list as fix instructions while `design_fix_attempts < MAX_DESIGN_FIX_ATTEMPTS` (new config, default 2); after that, allow finish and record the defects as warnings. Smoke must not mark the worker blocked for design defects. Do NOT add design kinds to `PHASE2_GATING_BLOCKER_KINDS`. FIRST find whether a per-worker attempt counter / finish-refusal count already exists and reuse it. Make sure each defect message is actionable (file:line, wrong value, expected token/component) | The worker must get a chance to fix the design, but design alone must never fail a build | yes |
| 4 | `app/design/check.py:111-126, 319-325` | Scan roots `src/`, `app/`, `frontend/`; scan `.css` too; match `rgba(`/`hsla(`/`rgb(`/`hsl(` as well as hex. Exclude theme files, `src/design/**` and the uploaded stylesheet under `src/styles/` | The check missed the older bad output (frontend/, non-hex) | yes |
| 5 | `app/design/resolve.py:388-399` (+ `render.py:114-119`) | If origin=extend and a style file was uploaded: ignore the upload and fall through to `_repo_style` (user_repo). Log a warning and record it wherever build warnings/defects are stored (record only; the user-facing notice is postponed) | Requirement: existing UI wins | no (touches resolve.py; do after 4) |
| 6 | `render.py:75-76, 203-218` | **VERIFY FIRST** that origin=extend always means an existing UI. If yes: extend + no upload + no detected repo style → replace "Build src/theme.ts from these Concierto tokens" with "follow the existing UI's styling and components; do not introduce a new theme or library". Do NOT copy the Concierto kit into an existing UI (Cursor's suggestion 6 contradicts the requirement) | Prevents restyling an existing app with a partial Concierto | no (after 5) |
| 7 | `tests/test_design_*.py` | One test per task: Next skill text contains the kit rule; design defects refuse finish on attempts 1-2 and allow it on attempt 3 with warnings recorded; a code error still blocks; check flags `frontend/` + rgba; extend+upload resolves to user_repo; extend without style gets no Concierto token prompt | Acceptance | with each task |

**First slice:** tasks 1-4. This alone makes the greenfield default followed and enforced. Ship it even if 5-6 slip.

## Risks
- Task 3 changes current behaviour for uploaded stylesheets: today `stylesheet_mismatch` can refuse finish without limit; after this it is capped at 2 attempts. That's intended. A wrong counter could loop forever, so test that the third finish attempt is always allowed.
- Each repair attempt costs one more worker turn (time and tokens). Two attempts is the cap for that reason.
- Task 4 may flag colours in generated stylesheet-mode files: make sure the exclusions cover `src/design/**` and `src/styles/**`.
- Task 6 depends on what origin=extend means. If an extend service can be a repo WITHOUT a UI, then that case must get the full Concierto kit instead (like a new service).

## Verification
1. `python -m pytest tests/test_design_resolve.py tests/test_design_manifest.py tests/test_design_gate.py tests/test_design_enforcement.py tests/test_ui_design_skill.py -q` (all pass)
2. Fresh greenfield build, **Next.js**, no attachment (no Next sample exists yet, and this is where the bad rule lived): imports from `design/concierto`, Poppins loaded via `@fontsource`, check reports 0 stray colours.
3. Fresh greenfield build, React, no attachment: same checks (regression).
4. Greenfield with `atelier-design-language.css`: stylesheet mode still works (regression).
5. Build report shows any remaining design defects as warnings, and the build status is not failed because of them.
6. Screenshots of 2-3 screens from builds 2 and 4 for the manager's visual review.

## Postponed (not today)
- Real parsing of .scss/.sass/.less/token .json (today they go to the LLM translation path, best-effort)
- Detecting unparseable CSS → default + warning
- A user-facing "attachment ignored / invalid" notice (no UI channel exists)
- Gap-fill rule (brand from file, neutrals from Concierto); token mode currently fills gaps with MUI defaults
- Spec `ui_rules` mixing owner colours into the Concierto theme (render.py:67-74)
- shadcn
