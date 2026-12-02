# ng-runway

Angular 22 admin dashboard boilerplate (workforce management). UI only, mocked API (MSW in the browser, real `HttpClient` calls). Node 22 (`.nvmrc`).

## Run and test

- `npm ci --ignore-scripts`, then `npm start` (dev), `npm run build`.
- `npm test -- --watch=false` (Vitest through the Angular builder), `npm run lint`, `npm run format:check`, `npm run typecheck`.
- `npm run tokens:build` regenerates `tokens/tailwind-theme.css` and `tokens/tokens.ts`; `npm run tokens:check` must pass.
- `npm run e2e` runs Playwright (flows per role plus axe, both themes) against `dist/`, so run `npm run build` first. `npm run verify` runs every gate in CI order.
- `npm run strip` removes the workforce demo and keeps the shell plus one example feature (destructive, use a copy). `npm run gen:feature <name>` scaffolds a feature (model, mock API, service, list/detail/form pages, routes, i18n, tests).
- `npm run docs:components` rebuilds `docs/components.md` from `docs/components/*.md`. `node scripts/screenshots.mjs` refreshes README screenshots (needs a build).
- `npm run hooks:install` sets up Husky (lint-staged, commitlint, header max 100 chars). Conventional commits.

## Structure

- `tokens/`: `tokens.css` and `tokens.json` are the source of truth, never edit values. Other files there are generated.
- `src/app/core/` (app-wide services), `src/app/ui/` (UI library), `src/app/features/` (feature folders). Aliases: `@core/*`, `@ui/*`, `@features/*`, `@tokens`.
- `src/app/core/mock/`: MSW handlers, `MockDb` (localStorage `ng-runway.db`), seed. Generated features register in `core/mock/features.ts`; the generator edits only the `gen:feature` marker comments there, in `app.routes.ts` and in `core/layout/nav-items.ts`. Keep them.
- Features live in `src/app/features/<name>/` with `<name>.routes.ts`. Texts: global `public/i18n/{en,nl}.json`, one scope per feature in `public/i18n/<name>/` (`provideTranslocoScope` on the route). Every new string needs EN and NL.
- `e2e/` (Playwright), `cli/` (zero-dependency `npx` CLI), `scripts/` (tokens, strip, gen-feature, docs), `drills/`, `docs/adapting.md`.
- `docs/adr/`: decisions (MSW mock API, state, no UI kit, token pipeline, install modes).

## Conventions

- Standalone, zoneless, signals, `inject()`, new control flow. Tailwind v4 with semantic tokens only.
- State: signal services by default; NgRx SignalStore only for the schedule (ADR 0002).
- Forms: Signal Forms (`@angular/forms/signals`); one Reactive Forms example in employees. Code-built labels (`transloco.translate`) can show raw keys if read before a scope loads; the schedule route awaits its texts in a resolver.
- No UI kit. Reuse components in `src/app/ui/` and semantic tokens (`--colors-*`); do not invent new ones.

## Forbidden

- Raw hex values or `--palette-*` in components. Gradients, glass or blur cards, emoji icons, lorem text.
- Font files in the repo. Editing `tokens/tokens.css` or `tokens/tokens.json` values.
- `dependencies` entries (everything is a devDependency), `prepare` or `postinstall` scripts.

## Skill routing (angular-engineer plugin)

Vague or large ticket: `angular-refine`. Before merge or on review comments: `angular-review`. New to the repo: `angular-onboard`. Sizing a change or PR: `angular-small-pr`. Building or fixing a feature: `angular-engineer`.

These skills help the session with its own work. They do not replace the roles and the two gates in "Agent roles, ticket work and triage loop": `angular-review` is not the review gate.

## Sources of truth

- Requirements: the GitHub issues of `jortega0033/ng-runway` and the epic that groups them. There is no PRD file. Read the issue before the code.
- Architecture, the traced clock-to-report workflow, the invariants and the roadmap status: [docs/architecture.md](docs/architecture.md). Update it in the same pull request when a change makes a statement there untrue.
- Decisions: [docs/adr](docs/adr). A new runtime, storage or startup mode needs an ADR before code.
- Contract between app and API: `src/app/core/api/models.ts` and `src/app/core/mock/handlers.ts`.

## Boundaries

- `ui/` never imports `features/` (ESLint enforces it). `core/` does not import `features/`, with one designed exception: `core/mock/features.ts`, where the generator registers the mock of a generated feature. Features do not import each other.
- Screens reach data only through `src/app/core/api/*.api.ts` and `API_BASE_URL`. No `fetch`, no direct `localStorage` access for API data.
- Rules about hours, dates, conflicts and balances are pure functions in `src/app/core/domain/`. Call them from components and handlers instead of writing them again. A second implementation, for example in a server process, needs an ADR and tests that hold the two equal.
- The mock demo (MSW, GitHub Pages) must keep working when another mode is added. The repository has no API server and does not use SQLite today; `scripts/serve-dist.mjs` only serves the built files.

## Git workflow

- `v1.0.0` is tagged, so every change goes through a small pull request ([CONTRIBUTING.md](CONTRIBUTING.md)). Do not commit to `main`.
- Work on a branch, in your own worktree when another checkout has local changes. Leave other people's uncommitted files alone.
- Conventional commits, header at most 100 characters. A merge to `main` deploys the demo to GitHub Pages.
- One issue per pull request where possible; name the issue in the description.

## Evidence before calling a ticket done

- The commands you ran and their real results. `npm run verify` runs, in order: `tokens:check`, `cli:test`, `lint`, `format:check`, `typecheck`, `test -- --watch=false`, `build`, `e2e`. Say which steps you skipped and why.
- For each acceptance criterion of the issue: the test, command output or screenshot that shows it. A criterion without evidence is not done.
- For screen changes: both themes, EN and NL, keyboard use, and the axe run in `e2e/a11y.spec.ts`.
- The commit SHA the evidence belongs to.
- CI green on that commit, checked by the driver before the pull request is marked ready, not by Reality Checker (see "Delivery workflow"). Order: local checks, both gates, draft pull request, CI, ready.

## Agent roles, ticket work and triage loop

- **Where the roles live.** Eight project subagents in `.claude/agents/`: pinned copies from Agency Agents with local changes. Each role file starts with an "In this repository" section written for this project (what the role owns here, its commands, its checklist, what to ignore in the generic text, what to hand back). That section and this file override the generic text below it. The list, the pin, the license and the local changes are in [docs/agents-and-loop.md](docs/agents-and-loop.md).
- **Playbook.** When asked to implement, continue or finish a GitHub issue, follow [`.claude/skills/implement-ticket/SKILL.md`](.claude/skills/implement-ticket/SKILL.md). Claude Code loads it on its own for ticket work; `/implement-ticket <issue number>` starts it by hand. Delegate to the roles without waiting to be asked; the "Use proactively" sentence that ends each role `description` is what triggers the delegation.
- **Before coding:** Codebase Onboarding Engineer for an unfamiliar area, and Software Architect when a boundary, data model, storage schema, public API or dependency changes. Both are read-only.
- **While coding:** the implementing role that matches the files: Frontend Developer (browser-side code), Backend Architect (contract, mock API, domain rules, the planned local-mode server), Test Automation Engineer (tests and the Playwright harness).
- **After coding:** Accessibility Auditor when user-facing UI, keyboard handling, focus order or markup changed.
- **Gates on every ticket, whatever its size:** Code Reviewer on the full diff (review gate), then Reality Checker on the acceptance criteria and the recorded local evidence (acceptance gate). Both run after the local checks pass and before the pull request is opened; neither is asked to confirm a CI result. Both are read-only and cannot run commands: give them the diff, the criteria and the recorded command output. The session that wrote a change does not count as its reviewer.
- **Pull request.** List each role that ran, what it was asked and its verdict under "Agent roles run", and any step done without a role.
- **Triage loop.** The issue-triage loop is L1 report-only and started by hand ([LOOP.md](LOOP.md)). Do not add a scheduler, automated fixes or auto-merge.
- **Skills in git.** The four loop skills, `implement-ticket`, `next-ticket`, `ui-ux-pro-max` and `unslop` are tracked (`!` lines in `.gitignore`). Everything else in `.claude/skills/` is ignored; keep other skills local.

## Delivery workflow

How a ticket gets from the queue to a pull request. Each piece is written down once, in the file named here.

- **Start.** The owner starts ticket work with `/next-ticket` ([`.claude/skills/next-ticket/SKILL.md`](.claude/skills/next-ticket/SKILL.md)); there is no scheduler. The driver picks one leaf ticket of epic #8 (never a `tracking` ticket or one with open sub-issues; the last sub-issue's pull request also closes its parent) by the labels `status:ready`, `status:blocked`, `status:in-progress` and `needs-decision`, and runs the [implement-ticket](.claude/skills/implement-ticket/SKILL.md) playbook.
- **Pushing and pull requests.** Push a branch and open a pull request only when the owner asked for it in the current session. A `/next-ticket` run counts as that request, for that one ticket. Agents take a ticket up to a ready pull request and never merge, release or enable auto-merge: only the owner merges and releases ([docs/RELEASING.md](docs/RELEASING.md)).
- **Review gate hook.** `.claude/hooks/role-gate.mjs` blocks `gh pr create` and `gh pr ready` until Code Reviewer and Reality Checker ran after the last code edit. Documentation-only changes pass. Starting Claude Code with `ROLE_GATE=off` switches it off for that session; do that only when the owner says so. Order: local checks pass, both gates run, `gh pr create --draft`, CI runs on the draft, then `gh pr ready` only on green CI. Code Reviewer and Reality Checker have no shell, so the driver writes the diff and check outputs to `.claude/state/review/` first. After pushing the draft it ends its turn with "Draft pull request #N is waiting for CI" and reads `gh pr checks` once when woken; it does not poll. Acceptance steps only a person can do are listed under "Owner checks" in the pull request. A pull request is never opened, as a draft or otherwise, with a gate not run on the current diff. If CI fails, fix, re-run the local checks and both gates, and push.
- **Permissions.** `.claude/settings.json`: documented commands are allowed; force pushes, pushes to `main`, `gh pr merge`, releases and reads of `.env` are denied; edits to `.github/`, the agent configuration under `.claude/` (agents, skills, hooks, `settings.json`, `agency-agents`, also inside ticket worktrees), `CLAUDE.md`, `AGENTS.md` and the Loop files ask first.
- **CI.** [`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs on the draft pull request and must be green on the current commit before it is marked ready. The driver checks that, not Reality Checker. The workflow is changed only through a reviewed pull request.
- **Pull request.** Use [`.github/pull_request_template.md`](.github/pull_request_template.md). Add a line to [CHANGELOG.md](CHANGELOG.md) under Unreleased in every ticket pull request.
- **UI and writing.** [docs/ui-quality.md](docs/ui-quality.md) holds the ten UI rules and how the `ui-ux-pro-max` and `unslop` skills are used.
- **Decisions.** [docs/owner-decisions.md](docs/owner-decisions.md) records the owner's decisions for this repository. An agent that finds one blocking a ticket stops and says so.
- **Reporting a vulnerability:** [SECURITY.md](SECURITY.md).

<!-- sdlc-kit:tools start -->

## Tools: one per job

Each job has one tool. Do not run a second tool for the same job, and do not install other skills or plugins in a ticket. Where a user-level skill and a repository skill do the same job, use the repository one.

| Job                        | Tool                                                                                                                                                                                 | Rule                                                                                                                                                                                                                                                                                                                                                          |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Ticket flow                | `/next-ticket`, `/implement-ticket`, Loop triage                                                                                                                                     | Leads. Other skills help inside a ticket; none of them picks, splits or merges tickets.                                                                                                                                                                                                                                                                       |
| End-to-end technical spec  | `/tech-spec` (owner-started): architecture, infra, backend, data, DevOps, frontend, security, privacy, observability, cost, one specialist per section                               | Before the first ticket and before a change to a boundary, data model, deployment or cost.                                                                                                                                                                                                                                                                    |
| Specs and design documents | Elephant-Goldfish: Spec drafts with fresh-eyes reviewers (`/egm:egm-draft`, `/egm:egm-review`), and the drift report that compares documents with the code (`/egm:egm-drift-report`) | Its reviewers are extra readers, not a gate.                                                                                                                                                                                                                                                                                                                  |
| Test-first work            | `tdd`                                                                                                                                                                                | Use for any ticket that changes behaviour.                                                                                                                                                                                                                                                                                                                    |
| Hard bugs and slow paths   | `diagnosing-bugs`                                                                                                                                                                    | Before guessing at a fix.                                                                                                                                                                                                                                                                                                                                     |
| Module boundaries          | `codebase-design`                                                                                                                                                                    | When a ticket adds or changes an interface or a seam.                                                                                                                                                                                                                                                                                                         |
| Open logic or UI question  | `prototype`                                                                                                                                                                          | Throwaway code on its own branch, never merged.                                                                                                                                                                                                                                                                                                               |
| Milestone retrospective    | `/retro` (owner-started; reads `writing-for-agents`)                                                                                                                                 | After each milestone: propose changes to checks, standards and `CLAUDE.md`; the owner decides.                                                                                                                                                                                                                                                                |
| Code security review       | `/security-audit` (owner-started, Cloudflare): reads the code for exploitable bugs and proposes the smallest fix                                                                     | Before a release and on changes to auth, permissions, data access or parsing, only on this repository's own code. Without an OS sandbox (no network, empty environment) it only reads source; never give it real secrets. Start with the `quick` profile or a budget: one run finds about half of what several find. Its validators need WSL, Linux or macOS. |
| Code quality               | Code Reviewer and Reality Checker                                                                                                                                                    | The gates decide; nothing replaces them.                                                                                                                                                                                                                                                                                                                      |
| UI                         | `ui-ux-pro-max` to start a screen, `docs/ui-quality.md` to check it                                                                                                                  | Binding for every changed screen.                                                                                                                                                                                                                                                                                                                             |
| Copy                       | `unslop`                                                                                                                                                                             | User-facing text, documentation and pull request text.                                                                                                                                                                                                                                                                                                        |

Third-party tools and their licences: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Stop rules

These limits override any "repeat until", "look again", "NEEDS WORK by default" or "only after both gates passed" wording in skills, playbooks and role files.

- One prompt, one ticket. When the ticket is handed off, end the turn. Never start another ticket on your own.
- A finding is material only if it is a bug, a security problem, a failed acceptance criterion or a failing check. Everything else goes into the pull request as a follow-up and does not reopen the work.
- Specialist reviewers (the roles run after coding, before the gates) run once.
- Code Reviewer and Reality Checker run at most two rounds each; round two is the review after the last fix. After round two make no further code edits. If a material finding is still open, hand off anyway as the playbook says (a draft pull request, or a report when no pull request was asked for or GitHub cannot be reached): both gates having run on the current diff is enough. List the finding under "Open findings" and end the turn.
- Reality Checker checks only the ticket's acceptance criteria against the evidence and passes when every criterion has evidence. "NEEDS WORK by default" and "2-3 revision cycles" in its role file do not apply.
- CI: at most one fix push per ticket. It gets one review round of each gate on the new diff; if CI is still red after that, stop and report.
- Stuck: when the same check fails three times in a row, or a fix undoes an earlier fix, stop and report what blocks you.
- Never poll, sleep or watch. To wait for something outside the session, end the turn.

<!-- sdlc-kit:tools end -->
