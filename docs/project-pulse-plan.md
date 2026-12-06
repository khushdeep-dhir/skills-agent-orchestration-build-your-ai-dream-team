# Project Pulse implementation plan

## Summary

Build a small, static Project Pulse dashboard for contributors. The first view
must immediately show a polished dashboard (rather than a server directory
listing) with project cards that make active work, ownership, status, recent
activity, priority/risk, and a short contributor-friendly summary easy to scan.
The source of truth for the cards is a top-level `projects` array in JSON.

The implementation is deliberately split between the Designer and Coder so
that the learner can practice orchestration, explicit file ownership, and
dependency-aware parallel work.

## File ownership and assignments

| Requested path | Canonical path | Owner | Assignment |
| --- | --- | --- | --- |
| `app/index.html` | `app/index.html` | Coder, with Designer review | Create semantic dashboard structure: page heading, summary/header region, project list/grid, and project-card markup. Load the stylesheet and data-driven UI code without requiring a build step. Include accessible labels, meaningful heading order, keyboard-friendly controls if any are added, and a visible loading/error state. |
| `app/style.css` | `app/styles.css` | Designer | **Typo mapping:** the requested `app/style.css` is not the canonical brief path. Create and modify `app/styles.css` only. Define the polished visual system and responsive layout, including deterministic `.dashboard` and `.project-card` hooks, status badges, priority/risk treatment, readable spacing, contrast, rounded cards, shadows, typography, and small-screen behavior. |
| `app/project-data.json` | `app/project-data.json` | Coder | Create deterministic fixture data with a top-level `projects` array. Every project object must include `name`, `owner`, `status`, `recentActivity`, and `priority`; include enough varied active/status/priority examples to exercise the visual states and keep summaries contributor-friendly. |
| `.vscode/laun.json` | `.vscode/launch.json` | Coder | **Typo mapping:** the requested `.vscode/laun.json` is misspelled. Create and modify the canonical `.vscode/launch.json` only. Use strict JSON, provide the `Run Project Pulse Dashboard` configuration, serve from `app/`, set `cwd` to `${workspaceFolder}/app`, and open `index.html` rather than a directory listing. |

No file should be created at either typo path. The canonical paths above are
the only implementation targets. No framework, package manager, backend, or
build step is required.

## Agent responsibilities

### Designer

- Own `app/styles.css`; do not edit the Coder-owned data or launch files.
- Define the information hierarchy for a quick contributor scan: dashboard
  title/context first, then project name and owner, status, priority/risk,
  recent activity, and summary.
- Implement a polished responsive visual treatment for the dashboard and
  project cards.
- Ensure status and priority are not conveyed by color alone: retain readable
  text labels, adequate contrast, visible focus states, and sensible reduced
  motion behavior.
- Review the HTML structure after the Coder phase for visual hooks,
  accessibility, and responsive compatibility, reporting recommendations
  rather than taking ownership of unrelated files.

### Coder

- Own `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`.
- Build the static page and its deterministic data-loading/rendering behavior.
- Fetch `project-data.json`, validate that the response contains the expected
  `projects` array and required fields, and render clear loading and explicit
  error states.
- Escape or safely insert data so fixture values cannot become unintended HTML.
- Preserve useful behavior when there are zero projects, an unknown status or
  priority, a missing optional summary, or a failed data request.
- Wire the page to the canonical `app/styles.css` path and verify that the
  launch configuration opens `index.html` from the `app/` working directory.
- Run the validation checks and report any browser/server limitations.

## Data and variable expectations

`app/project-data.json` must have this shape:

```json
{
  "projects": [
    {
      "name": "Example project",
      "owner": "Contributor name",
      "status": "In progress",
      "recentActivity": "A short, human-readable activity update.",
      "priority": "High",
      "summary": "A short contributor-friendly project summary."
    }
  ]
}
```

The five required fields are `name`, `owner`, `status`, `recentActivity`, and
`priority`. `summary` is expected for the requested contributor-friendly
experience and should be rendered when present; the renderer must still handle
its absence gracefully. Keep values as strings, use consistent status and
priority labels, and include varied fixture values such as active work,
completed or blocked work, and multiple priority levels. Do not rely on array
position, hard-coded project names, or a fixed number of cards.

Use descriptive, stable DOM/CSS variables and hooks. At minimum, the page
should expose `.dashboard` and `.project-card`; additional hooks should be
semantic and predictable (for example, project list, status badge, priority
label, owner, activity, and summary). Keep JavaScript state local and
deterministic; avoid timestamps, random IDs, external APIs, or runtime
dependencies that make screenshots and validation nondeterministic.

## Dependencies and execution order

1. **Planning and contract (sequential first):** agree on the canonical paths,
   JSON schema, required fields, CSS hooks, and launch behavior. This plan is
   that contract.
2. **Parallel foundation work:** the Designer may implement
   `app/styles.css` while the Coder creates `app/project-data.json`. These
   files have no write overlap and can proceed in parallel once the shared
   hooks and field names are agreed.
3. **Coder page and launch work:** the Coder creates `app/index.html` and
   `.vscode/launch.json`. HTML can start from the agreed CSS hooks and JSON
   schema, but final integration depends on the stylesheet/data decisions from
   the parallel foundation work.
4. **Sequential integration:** connect the HTML to `app/styles.css` and
   `app/project-data.json`, confirm rendering states, and resolve any mismatch
   between markup hooks and CSS selectors.
5. **Sequential validation:** launch the app through the named VS Code
   configuration, verify `index.html` opens, inspect the dashboard at desktop
   and narrow widths, and run static checks. Fixes are made by the owner of the
   affected file, followed by another integration check.

The Designer and Coder must not edit the same file concurrently. The HTML
cannot be considered complete until its data field names and CSS hooks match
the agreed contracts, so final visual and runtime verification is sequential.

## Validation expectations

- Confirm only canonical files exist: `app/index.html`,
  `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json`; do not
  create `app/style.css` or `.vscode/laun.json`.
- Parse the JSON and verify a top-level `projects` array and all five required
  fields on each fixture.
- Check that `index.html` references `styles.css`, loads the data, has semantic
  headings, and contains the `.dashboard`/`.project-card` hooks or renders
  them deterministically.
- Serve `app/` with a simple local static server and verify the page opens at
  `index.html`, cards render from JSON, and loading/error/empty states are
  understandable.
- Verify the launch configuration is strict JSON, named exactly `Run Project
  Pulse Dashboard`, uses `${workspaceFolder}/app` as `cwd`, and opens
  `index.html`.
- Check keyboard focus visibility, color contrast, readable spacing, responsive
  card layout, and status/priority text at desktop and mobile widths.
- Confirm there are no external runtime dependencies, console errors, broken
  asset paths, or directory-listing-first behavior.

## Risks and edge cases

- A browser may block `fetch()` when `index.html` is opened directly from
  `file://`; use the configured local server for runtime validation and keep
  the error state explicit.
- Missing, malformed, or empty JSON must produce a useful message rather than
  an empty-looking dashboard or uncaught exception.
- Unknown status/priority values should remain readable with a neutral
  fallback style.
- Long names, owner names, activity text, and summaries must wrap without
  overflowing cards.
- The dashboard must remain understandable without color perception, on
  keyboard-only navigation, and on narrow screens.

## Open decisions

- The brief does not prescribe a specific local server command or browser
  debugger type. Select the simplest deterministic VS Code-compatible
  configuration available in the repository, while preserving the required
  name, `cwd`, and `index.html` entry point.
- No filtering, sorting, editing, persistence, or live API integration is
  required for the first implementation; avoid adding these features unless
  they are needed to demonstrate the requested dashboard behavior.
