# Taskly · Kanban board

Organize tasks by status, filter by priority and review the board statistics. A guided tour introduces the controls.

## Try the board

Create two tasks with different priorities. Move one to another column, filter by priority, then clear the filter. Both tasks should still be present, with the new status preserved after a reload.

The [Zustand store](./src/store.js) persists tasks and preferences in browser local storage under `taskly-v1`. The [board filters](./src/components/BoardFilters.jsx) and [statistics](./src/components/BoardStats.jsx) are separate components.

[Project website](https://kanban-board-rose-ten.vercel.app)

## Run locally

```sh
npm ci
npm run dev
```

Run `npm run lint` and `npm run build` before publishing. Use `npm run preview` to inspect the production build locally.
