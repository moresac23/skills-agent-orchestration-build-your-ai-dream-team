# Project Pulse Dashboard Implementation Plan

## Summary

Build Mona's Project Pulse as a lightweight, static dashboard that lets contributors scan active projects, owners, status, recent activity, priority or risk, and a short plain-language summary. Keep the implementation dependency-free: semantic HTML, responsive CSS, JSON project data, and a small amount of browser JavaScript to load and render the data.

Repository research found no existing application implementation or frontend framework to extend: `app/` exists but contains no tracked files, and there is no package manifest or app-specific build/test setup. The Project Pulse brief and exercise steps therefore define the implementation contract. In particular, serve the app from `app/` with Python's built-in HTTP server and open `index.html`; loading JSON with `fetch` requires the HTTP preview rather than opening the page directly as a local file.

## Implementation contract

- Keep all app output in `app/index.html`, `app/styles.css`, and `app/project-data.json`; add `.vscode/launch.json` for the preview.
- Use a top-level `projects` array. Every item must provide `name`, `owner`, `status`, `recentActivity`, and `priority`. Also include a concise `summary` to satisfy the brief's contributor-friendly-summary requirement.
- Establish the data shape and CSS hooks before implementation: `.dashboard`, `.project-card`, and clear status/priority hooks; use the same status and priority labels in the data, markup, and visual design.
- Use plain browser APIs and relative asset/data paths; do not introduce a framework, package manager, or external runtime dependency.
- The launch configuration must be named **Run Project Pulse Dashboard**, use `cwd` `${workspaceFolder}/app`, run `python3 -m http.server 5500`, and open `http://localhost:%s/index.html` when the server is ready. Keep `launch.json` strict JSON without comments.

## Ordered implementation steps

### 1. Agree on the shared UI and data contract

- **Owner:** Orchestrator, informed by Planner and Designer.
- **Files:** No implementation files; communicate the contract in this plan and the Designer-to-Coder handoff.
- Confirm required project fields, representative status/priority values, the summary field, component hooks, and responsive/accessibility expectations before parallel implementation begins.
- **Depends on:** None.
- **Deliverable:** A fixed interface that both specialists can implement without editing one another's files.

### 2. Produce project data and dashboard styling in parallel

- **Coder — `app/project-data.json`:** Create valid, readable sample data for several plausible projects. Use the required fields and a short `summary` for each item; keep status and priority values consistent.
- **Designer — `app/styles.css`:** Create the polished visual system and responsive layout, using `.dashboard` and `.project-card` plus agreed status/priority hooks. Prioritize readable spacing, strong contrast, clear badges, focus visibility, and a useful narrow-screen layout.
- **Dependencies:** Both depend only on Step 1's shared contract, so these tasks can run concurrently with non-overlapping file scopes.

### 3. Implement the page and data rendering

- **Coder — `app/index.html`:** Build the semantic dashboard shell, exact page title **Project Pulse**, reference `styles.css`, and load `project-data.json` using a relative URL. Render project cards with all contract fields, including the summary, status, recent activity, and priority. Use agreed CSS hooks and accessible heading/label structure.
- **Dependencies:** The contract is fixed in Step 1. The HTML author can work in parallel with Step 2 if the schema and selector contract is stable; integration must wait for the JSON and CSS files to be available.

### 4. Add the VS Code preview configuration

- **Coder — `.vscode/launch.json`:** Add the named launch configuration with the agreed working directory, command, port, and server-ready URL. Use strict JSON with no comments and ensure the URL targets `index.html`, not the server root.
- **Dependencies:** Configuration values are fixed by the brief and Coder rules, so it can be authored in parallel with Steps 2–3. Final launch validation depends on all app files existing.

### 5. Integrate and validate the dashboard

- **Owners:** Coder validates implementation; Designer advises on visual/accessibility fixes; Orchestrator checks the complete result and reports status.
- **Files:** Review the four implementation files; any fixes stay with their assigned owner and file.
- Check data-to-rendered-card integration, then launch using **Run Project Pulse Dashboard** and verify that the browser displays the dashboard.
- **Dependencies:** Steps 2–4 complete. Resolve integration or validation findings before handoff.

## File ownership and specialist responsibilities

| File | Primary owner | Assignment |
| --- | --- | --- |
| `app/index.html` | Coder | Semantic dashboard structure, exact title, stylesheet/data references, accessible loading/error/empty states, and safe rendering of project values into cards. |
| `app/styles.css` | Designer | Visual direction implemented as CSS: responsive card layout, typography, spacing, status/priority treatment, contrast, focus states, and the required deterministic hooks. The Designer owns this file; Coder does not edit it. |
| `app/project-data.json` | Coder | Valid top-level `projects` array with required fields plus `summary`, realistic sample content, and consistent labels. |
| `.vscode/launch.json` | Coder | Strict JSON launch configuration named **Run Project Pulse Dashboard**, serving from `app/` and opening `index.html`. |
| `docs/project-pulse-plan.md` | Planner | This plan only; it is not an implementation target for the Designer or Coder during the build. |

**Designer responsibilities:** Translate the brief into an accessible information hierarchy and polished visual treatment; define/implement CSS hooks and responsive behavior in `app/styles.css`; give the Coder a concise handoff describing selectors, status/priority treatments, and any markup assumptions; review the integrated page and recommend visual corrections without changing Coder-owned files.

**Coder responsibilities:** Implement the data, semantic page and client-side rendering, and launch configuration in the assigned files; follow the shared schema and CSS contract; handle loading, invalid/unavailable data, empty data, and safe text rendering; validate JSON and launch behavior; report changed files and remaining limitations. Do not edit Designer-owned CSS unless the Orchestrator explicitly reassigns ownership.

## Dependencies and parallel-work decisions

- **Sequential prerequisite:** The Orchestrator must communicate one stable data schema and CSS/markup contract before parallel work, preventing mismatched selectors or field names.
- **Can run concurrently after the contract is agreed:** Designer styling (`app/styles.css`), Coder data (`app/project-data.json`), and Coder launch configuration (`.vscode/launch.json`) have separate scopes and no content dependency on each other.
- **Can also run concurrently after the contract is agreed:** Coder may draft `app/index.html` while Designer and data work proceed, as long as it uses the agreed interface rather than guessing at fields or hooks.
- **Must follow the contract and precede integration:** All four implementation outputs must exist before end-to-end rendering and launch checks can be meaningful.
- **Sequential closeout:** Run integration checks, address findings within the owning file scopes, then have the Orchestrator report the verified result and any limitations.
- Do not have Designer and Coder edit the same file in parallel. If a design change requires markup changes, agree on the change first and sequence edits to preserve clear ownership.

## Edge cases and risks

- **Unavailable or invalid JSON:** Show a clear, accessible error message instead of leaving a blank dashboard; do not imply that missing data means there are no projects.
- **Empty `projects` array:** Render a friendly empty state that distinguishes valid empty data from a load/parse failure.
- **Incomplete or unexpected project fields:** Avoid broken labels or crashes; provide safe fallbacks or skip invalid entries with a clear user-facing message as appropriate.
- **Untrusted text in project values:** Insert values as text rather than interpolating them as raw HTML.
- **Status/priority variation:** Keep supported values and visual classes aligned; unknown values should remain legible and not lose contrast.
- **Long names, activity, or summaries:** Allow wrapping without cards overflowing or controls becoming inaccessible.
- **Small screens and zoom:** Keep content readable without horizontal page scrolling; ensure status and priority are conveyed by text as well as color.
- **Direct file opening:** `fetch` may fail under `file://`; direct learners to the configured HTTP launch instead.
- **Port conflict or launch mismatch:** If port `5500` is occupied or the browser opens a directory listing, confirm the launch `cwd`, readiness pattern, and URL target.
- **No existing app test harness:** Avoid adding a build system for this small static app; combine JSON checks, repository validation, and an actual browser preview.

## Validation expectations

1. Parse both JSON files: `python3 -m json.tool app/project-data.json` and `python3 -m json.tool .vscode/launch.json`.
2. Check that project data has a top-level `projects` array and each entry contains `name`, `owner`, `status`, `recentActivity`, `priority`, and `summary`.
3. Inspect `app/index.html` for the exact **Project Pulse** title, relative references to `styles.css` and `project-data.json`, the required CSS hooks, and visible rendering of every specified project field.
4. Inspect `app/styles.css` for `.dashboard`, `.project-card`, responsive behavior, readable contrast/spacing, and visible status and priority treatments.
5. Run `bash scripts/validate-exercise.sh` to catch repository-level regressions. Its checks primarily cover the exercise scaffold, so passing it does not replace app-specific checks.
6. Start **Run Project Pulse Dashboard** in VS Code. Confirm that it serves from `app/`, opens `index.html` rather than a directory listing, loads the JSON, and displays multiple readable project cards.
7. Exercise the empty-data and failed/malformed-data paths (for example, in a temporary local test state, then restore the agreed sample data) and check that messages remain understandable and accessible.
8. Confirm the layout at a narrow viewport and verify that keyboard focus is visible and meaning is not communicated by color alone.

## Open questions

- No real project inventory was supplied. Use clearly fictional, representative sample projects unless Mona's team provides approved names and activity.
- The brief does not define exact status or priority vocabularies. Choose a small consistent set for sample data and visual mapping; keep labels readable and handle unknown values gracefully.
- No filtering or sorting behavior is requested. Keep the first implementation focused on scanability and do not add controls unless the Orchestrator expands scope.
