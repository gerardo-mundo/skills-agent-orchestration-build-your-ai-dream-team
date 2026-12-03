# Project Pulse implementation plan

## Summary

Build a small, dependency-free Project Pulse dashboard for contributors. The
first view must make active projects, owners, status, recent activity, and
priority/risk scannable through polished project cards. The implementation is
limited to the three files named by the brief plus the VS Code launch
configuration; do not add a framework, package manager, backend, or extra
application JavaScript file.

## Assignments and file ownership

### Designer

- **Owns:** `app/styles.css`.
- Establishes the visual system for a dashboard rather than a bare document:
  page background, readable typography, spacing scale, card layout, rounded
  corners, shadows, status badges, and clear priority treatment.
- Defines deterministic hooks including `.dashboard` and `.project-card`, plus
  accessible focus, hover, and reduced-motion behavior where applicable.
- Makes the grid responsive for narrow mobile widths, intermediate tablet
  widths, and desktop screens without relying on fixed card widths that cause
  horizontal scrolling.
- Maintains sufficient color contrast and ensures status and priority are not
  communicated by color alone (the text labels remain visible).
- Reports the intended class names and any markup assumptions to the Coder
  before integration.

### Coder

- **Owns:** `app/index.html`, `app/project-data.json`, and
  `.vscode/launch.json`.
- Creates semantic HTML with a clear page title, dashboard heading/intro, a
  project region, and one visible `.project-card` per project. Each card
  visibly presents the project name, owner, status, recent activity, priority,
  and a short contributor-friendly summary.
- Uses the Designer's agreed class hooks and keeps the markup keyboard- and
  screen-reader-friendly with headings, labels, and meaningful order.
- Creates valid JSON with a top-level `projects` array. Every item has
  `name`, `owner`, `status`, `recentActivity`, and `priority`; values are
  realistic, concise, and consistent with the cards shown in the HTML.
- Creates `.vscode/launch.json` as strict JSON with no comments. The
  **Run Project Pulse Dashboard** configuration must serve from
  `${workspaceFolder}/app`, open `index.html` (not a directory listing), and
  use a deterministic local port/URL. Prefer the repository's available
  built-in Python HTTP server so the app has no package installation
  dependency; document or configure the browser launch/server handoff
  explicitly if the chosen VS Code launch type requires it.
- Verifies that all assigned files work together and does not edit the
  Designer-owned stylesheet.

### Orchestrator

- Owns coordination only: passes the Designer's class/markup contract to the
  Coder, prevents overlapping edits, and performs the final integration
  review. No agent stages, commits, or pushes changes.

## Dependencies and ordering

1. **Baseline review (sequential first):** Planner/Orchestrator confirms the
   brief and existing repository conventions. There are currently no app
   files to preserve and no runtime dependency manifest.
2. **Design contract (sequential):** Designer specifies the information
   hierarchy, responsive layout, class hooks, and visual states before the
   Coder finalizes markup. The Designer may work on `app/styles.css` in
   parallel with data planning, but the Coder must receive the contract before
   completing `index.html`.
3. **Independent data preparation (parallel):** Coder can draft and validate
   `app/project-data.json` while Designer works on `app/styles.css`; these
   files do not overlap. The data shape is fixed by the brief and must not be
   changed to accommodate styling.
4. **Markup and runtime configuration (sequential after the contract):** Coder
   creates `app/index.html` using the agreed hooks and creates
   `.vscode/launch.json`. Launch configuration depends on the final app
   location and must be checked against the exact `app/` working directory
   and `index.html` target.
5. **Integration and validation (sequential):** Orchestrator checks that
   content, class names, data fields, stylesheet selectors, and launch
   settings agree. Fixes are returned to the file owner rather than having
   both agents edit the same file.

Parallel work is appropriate only for Designer styling and Coder data
preparation. HTML, styling integration, launch configuration, and runtime
verification are sequential because they depend on shared names, layout
assumptions, or the final file paths.

## Content and behavior requirements

- Use a top-level `projects` array in `app/project-data.json`; do not nest it
  under metadata.
- Include multiple representative projects so the card layout can be judged,
  with varied statuses and priorities/risk levels.
- Keep all required values non-empty and human-readable. If the implementation
  duplicates JSON content in static HTML, treat the JSON as the source of
  truth during review and ensure the visible cards remain synchronized.
- Provide a useful empty/error fallback strategy in the plan's markup review:
  if a future data-loading approach is introduced, malformed JSON, an empty
  array, and a failed fetch must produce an understandable message rather than
  a blank dashboard. No runtime data loader should be added outside the
  assigned file scope.
- Ensure long names, owner names, activity text, and priority labels wrap
  without breaking the card grid.

## Edge cases and risks

- **Static data versus rendering:** The brief does not assign a JavaScript
  file. Keep the deliverable static and visible on first load; do not assume a
  bundler or client-side fetch pipeline.
- **Local file restrictions:** Opening HTML with `file://` can make future
  JSON loading fail. Runtime validation must use the configured HTTP server.
- **Directory listing risk:** A launch command pointed at the repository root
  or a URL without `/index.html` can show a listing. Confirm both `cwd` and
  target URL explicitly.
- **Launch portability:** Browser/debugger availability varies by Codespace.
  Keep the server command dependency-free and make the port deterministic;
  report any required VS Code extension rather than silently relying on it.
- **Accessibility:** Do not rely on badge color alone, omit heading structure,
  or use low-contrast muted text. Preserve visible focus indicators.
- **Responsive overflow:** Test long content and narrow viewports; avoid
  fixed minimum widths and ensure cards collapse to one column when needed.
- **JSON/HTML drift:** Compare every visible card's required fields with the
  JSON records during integration. Validate JSON syntax before attempting to
  launch.

## Validation expectations

### Static validation

- Confirm only the assigned deliverables were created or changed.
- Run `python3 -m json.tool app/project-data.json` and
  `python3 -m json.tool .vscode/launch.json`.
- Inspect the JSON structure to confirm `projects` is an array and every
  record contains `name`, `owner`, `status`, `recentActivity`, and `priority`.
- Check `app/index.html` for a meaningful title, semantic headings,
  `.dashboard`, `.project-card`, all required visible project fields, and a
  short summary per card.
- Check `app/styles.css` for `.dashboard`, `.project-card`,
  `border-radius`, and `box-shadow`, plus responsive rules and visible focus
  treatment.
- Check launch settings for the exact name **Run Project Pulse Dashboard**,
  strict JSON, `${workspaceFolder}/app` as `cwd`, and an `index.html` target.

### Runtime and visual validation

- Start the configured launch entry and verify that the browser opens
  `http://localhost:<configured-port>/index.html`, with the Project Pulse UI
  visible rather than a directory listing.
- Confirm cards, status badges, priority treatment, owner, recent activity,
  and summaries render without console or server errors.
- Resize through mobile, tablet, and desktop widths; verify no horizontal
  scrolling, clipped text, or overlapping cards.
- Navigate with the keyboard and inspect focus visibility; spot-check
  contrast and heading order.
- Stop the local server after validation and report any environment-specific
  browser/extension limitation to the Orchestrator.

## Open question

The brief requires a launch configuration but does not mandate a particular
VS Code debugger type or port. The Coder should choose the simplest
dependency-free configuration supported by the Codespace, record that choice
in the handoff, and keep the required launch name, `app/` working directory,
and `index.html` target unchanged.
