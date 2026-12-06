# StageFlow

A lightweight project planner using PRINCE2-style ideas. It runs entirely in the
browser: plain HTML, CSS and JavaScript modules, no build step, no dependencies,
no server. Your data is stored in the browser's `localStorage`.

> PRINCE2® is a registered trademark of AXELOS Limited, used under permission of
> AXELOS Limited. StageFlow is an independent tool and isn't affiliated with or
> endorsed by AXELOS or PeopleCert.

## What it does

Two kinds of project:

- **PRINCE2-style**: stages, a guided Project Brief and PID builder, products with
  quality criteria, a task board, risk / issue & change / lessons registers, a daily
  log, and generated reports.
- **Simple backlog**: just the work board (or a list grouped by category). It's how
  the tool roadmap is tracked.

| Area | Notes |
| --- | --- |
| Overview | Time, cost, scope, risk and issues each get a red / amber / green status, calculated from the project's own data and its tolerances. |
| Brief & PID | 17 guided sections plus the management team and Project Board decisions. Counts how complete it is. |
| Stages | Stage plans with budget and actuals, a timeline, and a stage-boundary checklist. |
| Products | Product descriptions with purpose, quality criteria, method and reviewer. |
| Work | Drag-and-drop board (Backlog, Up next, In progress, Done) or a checklist list by category. Each task can carry a checklist. |
| Registers | Risks (5×5 score and heat map), issues & changes, lessons, daily log. |
| Reports | Highlight Report and End Stage Report. Copy as text or print / save as PDF. The PID prints too. |
| Data | Export and import everything (or a single project) as JSON. |

## Structure

```
index.html              Entry page
css/style.css           All styling; colour tokens at the top (light and dark)
js/app.js               Shell and hash router
js/store.js             State, localStorage, import / export
js/data.js              Example projects (relative dates, all made up)
js/metrics.js           Progress and RAG calculations
js/constants.js         Option lists
js/pid-template.js      The Brief / PID section prompts
js/ui.js                Icons, form dialog, confirm, print, document builder
js/utils.js             Dates, money, escaping
js/views/               One module per screen / tab
serve.ps1               Tiny local web server (Windows) for previewing
```

## Run locally

```powershell
powershell -ExecutionPolicy Bypass -File serve.ps1
```

Then open http://localhost:8953. (ES modules need a web server; opening
`index.html` directly from disk won't work.)

## Notes for changing it

- All user text goes through `esc()` before it is put into HTML. Keep doing that.
- State changes go through `update()` in `js/store.js`, which saves and redraws. Pass
  `{ render: false }` for text boxes so typing isn't interrupted.
- Change the PID prompts in `js/pid-template.js`; change the example projects in
  `js/data.js` (the "Tool roadmap" example doubles as the author's own tool backlog).
- Stored data is versioned by key (`stageflow.state.v1`). If the shape of the data
  changes, add a step to `migrate()` in `js/store.js` rather than discarding saves.

## Limits

Data lives in one browser on one device. There's no sync between devices; use
Export / Import to move or back up your projects. Browsers can clear site data, so
export now and then.
