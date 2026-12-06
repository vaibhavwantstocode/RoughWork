Design-system feature: codebase audit (READ-ONLY)

You are auditing this codebase so that a solution can be designed for the "design source" feature of the generated UI service. Do NOT edit, create or delete any code. Only read, search and run read-only commands (grep, ls, cat, git log). Write ONE output file: docs/features/design-system/context.md.

Be fast and factual. Every claim needs a file:line. If you did not open the file, mark the claim UNVERIFIED. If something does not exist, say "NOT FOUND" with what you searched for. Do not propose solutions except in section 9.

Background: what the feature must do (target requirements)
Each build generates ONE shared UI service (React + Next.js) for all agents.
Which design is used:
Brownfield repo that already has a UI → reuse the existing UI's design and components. If the user also attached a design file, ignore it and show the user a notice.
Otherwise, if the user attached a valid design file (.css, .scss, .less, .json are allowed today) → use the attached design.
Otherwise → use the company default design in app/design/ (theme.ts, colors.css, component .tsx files, DESIGN.md).
Invalid or unparseable attachment → fall back to the company default and show the user a warning.
Fully automatic. No user confirmation step.
Gaps in an attached design: brand values (colours, fonts) are derived from the attachment itself, and neutral values (spacing, radius, shadows, status colours) come from the company default. Brand colours or fonts from two sources are never mixed.
We are open to using shadcn/ui as the component base, themed from tokens, with the company default becoming a theme.
"Done" means the manager visually reviews the generated app AND an automated check passes (theme file present and correct, no hardcoded colours/fonts outside the theme).
Known bug to explain

When a user attaches a design file, it is followed (at least partly). When nothing is attached, the company default design is only PARTLY followed and a lot is missing. Find out exactly why.

What to find (write each as a section in context.md)
1. End-to-end pipeline for an attached design file

Trace every step, with file:line for each:

Where the upload is accepted (API route, allowed extensions, validation, size limits)
Where the file is stored, and how it is linked to the transform/build
The parser: files, functions, libraries used (tinycss2 etc.), and how each format (.css, .scss, .less, .json) is handled. Is each format actually implemented and tested, or only accepted?
The manifest it produces: its schema/shape. Paste one real example (max 40 lines).
How the manifest reaches OpenCode: AGENTS.md, a prompt, copied files? Paste the exact template text that injects design info (verbatim, max 40 lines).
At which step of the build the UI service is created, and what prompt OpenCode gets for it. Paste the design-related part verbatim.
2. Company default path (app/design/)
List every file in app/design/, with a one-line purpose for each.
theme.ts and colors.css: list ALL token names and values (a table is fine). Note light/dark support.
Components: list each .tsx component. For each, say whether it READS tokens (theme / CSS variables) or HARDCODES colours, fonts and sizes. Give examples with file:line.
DESIGN.md: summarise its rules in at most 15 bullets.
HOW the company default reaches OpenCode today: is it copied into the UI service workspace, passed through the manifest, referenced by path in a prompt, or not passed at all? Show the exact code path.
3. Why the default is only partly followed (root cause)

Compare path 1 (attached) with path 2 (default) side by side, step by step, and show where they differ. Check at least these hypotheses, and give evidence for or against each:

Default tokens are never converted into the same manifest format as attachments
Only some tokens (e.g. colours) are passed, and fonts/spacing/radius/components are not
Components from app/design/ are not copied into the generated UI, so OpenCode builds its own
The AGENTS.md/prompt text is generic, truncated, or overridden by other instructions
Fonts are not loaded, or the Tailwind/CSS config is not wired to the tokens
A conditional/flag skips the default path State the most likely root cause(s), ranked.
4. Generated UI service (real output)

If any previous build output exists (workspaces, volume-mounted opencode-store, sample outputs, fixtures), inspect one greenfield output and, if available, one brownfield output:

Framework and versions (Next.js, React, Tailwind, shadcn: present or not)
Contents of globals.css / theme files (max 40 lines)
Run, and report the counts: grep -rEn "#[0-9a-fA-F]{3,8}\b|rgba?\(|hsla?\(" <ui-src> --include=*.tsx --include=*.ts --include=*.css | grep -v <theme-file> | wc -l grep -rn "font-family" <ui-src> | grep -v <theme-file> | wc -l
Are the company components present in the output? Is any company token present? If no output exists, say so.
5. UI service scaffold/template

Is there a template or scaffold the UI service starts from? Where, and what does it contain (package.json deps, Tailwind config, layout, globals)? Or is OpenCode generating it from scratch?

6. Brownfield handling
How the platform detects that a connected repo already has a UI service (or whether it does at all)
What happens today to the design when the repo has a UI and the user also attaches a file
Where the warning/notice for an ignored or invalid file would be shown to the user (does any user-facing warning mechanism exist?)
7. Tests

Existing tests for the parser, manifest, AGENTS.md generation and UI build. Give the exact command to run them, and whether they pass (run them if safe and quick).

8. Status inventory
Done and working: with evidence
Half-done / TODO / FIXME: grep for TODO, FIXME, XXX and "not implemented" in the related files
Over-engineered or unused: code paths, options, abstractions or formats that nothing calls, that duplicate other code, or that exceed the requirements above
Missing vs the requirements above: requirement by requirement, say Met / Partly met / Not met, with evidence
9. Smallest-change suggestions (max 10 bullets)

Only here may you suggest changes. Given that the fix must ship TODAY, list the smallest set of changes that would make (a) the company default fully followed and (b) the automated check possible. For each: the file, what to change and why. No refactors.

Output rules
One file: docs/features/design-system/context.md, about 300 lines max.
Pasted snippets: at most 40 lines each, verbatim, with their file:line.
At the end, add an "Open questions" list for anything you could not determine.
Reply in chat with a 10-line summary only.
