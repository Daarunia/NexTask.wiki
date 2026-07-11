# Frontend

The renderer is a standard **Vue 3 single-page app** (Composition API, `<script setup>`), living entirely under `src/renderer`. This page covers the app bootstrap, routing, the component tree, the Pinia stores and their caching strategy, theming, and how settings are persisted across the process boundary.

## Bootstrap

`src/renderer/main.ts` wires the app together:

```ts
const app = createApp(App)
app.use(createPinia())          // state management
app.use(logger)                 // vue-logger-plugin, level = VITE_LOG_LEVEL
app.use(router)                 // Vue Router
app.use(PrimeVue, {             // Aura theme, dark mode via `.app-dark`
  theme: { preset: Aura, options: { darkModeSelector: '.app-dark' } },
})
app.mount('#app')
```

## Routing

`src/renderer/router/index.ts` uses **hash history** (`createWebHashHistory`) so routing works when the app is loaded from `file://` in packaged builds.

| Path | Name | Component |
| --- | --- | --- |
| `/` | `Home` | `pages/Home.vue` — the Kanban board |
| `/settings` | `Settings` | `pages/Settings.vue` — placeholder |

## Component tree

```mermaid
flowchart TD
    App["App.vue"] --> Header["Header.vue"]
    App --> RV["router-view"]
    Header --> PCP["PrimaryColorPicker.vue"]
    RV --> Home["pages/Home.vue"]
    RV --> Settings["pages/Settings.vue"]
    Home --> Kanban["Kanban.vue"]
    Kanban --> STL["StageTaskList.vue"]
    Kanban --> TD["TaskDialog.vue"]
```

### `App.vue`
The shell: a flex column with `<Header/>` on top and `<router-view/>` below.

### `Header.vue`
The top bar. Provides:
- **Theme toggle** (sun/moon) — flips the `.app-dark` class on `<html>` and persists via the settings store.
- **Palette button** — opens `PrimaryColorPicker` in a floating panel (closes on outside click).
- **Home / Settings navigation** buttons (hidden on the current route).

On mount it loads persisted settings and applies both the theme and the saved primary color.

### `pages/Home.vue`
Loads the board data on mount: calls `stageStore.loadAllStages()`, then reads `stageStore.getAllStages` and `taskStore.getAllTasks`. Shows a `ProgressSpinner` while loading, then renders `<Kanban :stages :tasks />`.

### `Kanban.vue`
The heart of the UI. Responsibilities:
- Renders draggable **columns** (`vuedraggable`), each with a title, a context menu (⋮), and a `StageTaskList`.
- Maintains a reactive `Map<stageId, Task[]>` (`taskLists`) as the local source of truth after mount.
- **Stage operations:** add, inline rename (double-click the title), delete (context menu), and reorder (drag by the title handle → `onStagesDrop` → `updateStageBatch`).
- **Task operations:** open the create/edit dialog, archive, and reorder/move across columns (`onTasksDrop` → `updateTaskBatch`).
- Horizontal mouse-wheel scrolling of the board.

### `StageTaskList.vue`
Renders one column's task cards with `vuedraggable` (shared `group: "tasks"` so cards can move between columns). Each card shows the title and, on hover, **edit** and **archive** buttons. Emits `tasks-drop`, `edit-task`, `archive-task`, `create-task` up to `Kanban`.

### `TaskDialog.vue`
A PrimeVue `Dialog` for **creating or editing** a task. Fields:
- **Title** (`InputText`)
- **Description** (`Textarea`, auto-resize)
- **Version** (`Select`) — options `1.4.4`, `1.4.5`, `1.5.0` (default `1.5.0`)

On save it calls `taskStore.saveTask` (create) or `taskStore.updateTask` (edit) and emits `task-saved` with the resulting task.

### `PrimaryColorPicker.vue`
An 8-column grid of 17 color swatches (from `constants/palette.constants.ts`). Clicking a swatch calls `applyPrimaryColor`, which sets the CSS variables and persists the choice.

## State management (Pinia)

Stores live in `src/renderer/stores`. **Components never call the API directly** — they go through a store, which performs the HTTP call _and_ keeps a local cache in sync.

### The caching pattern

Both the Task and Stage stores extend a generic cached-entity shape (`types/base-store.types.ts`):

```ts
interface BaseEntityState<T> {
  entities: Record<number, CacheEntry<T>>  // per-id cache
  allEntities: CacheEntry<T[]> | null       // "all items" cache
  ttl: number                               // time-to-live (5 minutes)
  lastFetch: number | null
  baseUrl: string                           // VITE_BASE_URL
}
```

A `CacheEntry<T>` is `{ data, timestamp }`. The helper `isCacheValid(cache, ttl)` (`utils/cache.helper.ts`) returns whether an entry is still fresh:

```ts
Date.now() - cache.timestamp <= ttl
```

The **TTL is 5 minutes** (`5 * MINUTE`). Reads consult the cache first and only hit the API when it's missing or stale; writes update the cache immediately so the UI reflects changes without a re-fetch.

### `useTaskStore` (`stores/Task.ts`)

Extra state: `historizedTasks` (a separate cache for archived tasks).

| Getter | Returns |
| --- | --- |
| `getTaskById(id)` | A cached task, or `null` if missing/expired |
| `getAllTasks` | Cached **active** tasks (`!isHistorized`) |
| `getHistorizedTasks` | Cached **archived** tasks |

| Action | Effect |
| --- | --- |
| `loadAllTasks()` | Fetches `/tasks` if the cache is stale |
| `fetchTask(id)` / `fetchAllTasks()` | Cache-aware reads |
| `saveTask(task)` | `POST /tasks`, then adds to the cache |
| `updateTask(task)` | `PATCH /tasks/:id`, then updates the cache |
| `updateTaskBatch(tasks)` | `PATCH /tasks/batch` (drag-and-drop), then updates the cache |
| `archiveTask(id)` | `PUT /tasks/:id`, moves the task from active → historized cache |
| `deleteTask(id)` | `DELETE /tasks/:id`, removes it from the cache |

### `useStageStore` (`stores/Stage.ts`)

| Getter | Returns |
| --- | --- |
| `getAllStages` | Cached stages (if fresh) |
| `getStageById(id)` | A cached stage, or `null` |

| Action | Effect |
| --- | --- |
| `loadAllStages()` | Fetches `/stages` (with tasks) and **also primes the Task store's cache** from the nested tasks — one request loads the whole board |
| `saveStage(name, position)` | `POST /stages` |
| `updateStage(id, name)` | `PATCH /stages/:id` |
| `updateStageBatch(stages)` | `PATCH /stages/batch` (reordering), then re-sorts the cache |
| `deleteStage(id)` | **Archives all active tasks of the stage first**, then `DELETE /stages/:id` |

> The interplay between the two stores is deliberate: `loadAllStages()` is the single entry point that hydrates both stages and tasks for the board.

### `useSettingsStore` (`stores/Settings.ts`)

Holds `theme` and `primaryColor`. Unlike the other stores, it does **not** use HTTP — it bridges to the main process (see below).

## Settings persistence & IPC

User preferences are stored by **electron-store** in the main process, and reach the renderer through the preload bridge — not over HTTP.

```mermaid
flowchart LR
    S["useSettingsStore<br/>(Pinia)"] --> W["window.settings.get/set"]
    W -- "contextBridge" --> IPC["ipcRenderer.invoke<br/>settings:get / settings:set"]
    IPC --> H["ipcMain.handle<br/>(main.ts)"]
    H --> ES["electron-store<br/>(stores/settings.ts)"]
```

- The **main** schema (`src/main/stores/settings.ts`) defines `theme` (`'light' | 'dark'`, default `dark`) and `primaryColor` (default `violet`), validated by electron-store.
- The **preload** (`src/main/preload/preload.ts`) exposes `window.settings.get(key)` / `window.settings.set(key, value)`.
- The renderer store calls those on `load()`, `setTheme()`, and `setPrimaryColor()`.

## Theming

### Light / dark mode
Toggling the theme flips the `.app-dark` class on `document.documentElement`. PrimeVue's Aura preset is configured with `darkModeSelector: '.app-dark'`, and component styles use `.app-dark` overrides. The choice is persisted through the settings store.

### Primary color
`constants/palette.constants.ts` defines **17 Tailwind palettes** (emerald, green, lime, orange, amber, yellow, teal, cyan, sky, blue, indigo, violet, purple, fuchsia, pink, rose — each with shades `50`–`950`).

`utils/settings.helper.ts → applyPrimaryColor(color)`:
1. Persists the color name via the settings store.
2. Sets CSS custom properties `--p-primary-50` … `--p-primary-950` on `:root`, which PrimeVue and Tailwind pick up live.

## HTTP layer

`utils/api.helper.ts` creates a single Axios instance (base URL = `VITE_BASE_URL`, JSON headers) and exposes typed helpers `api.get/post/put/patch/delete`. Non-2xx responses are rethrown as `Error`s carrying the status, status text and body, so stores can log meaningful failures.

## Related pages

- The endpoints the stores call: [[REST API]]
- The data behind it all: [[Database]]
- How the renderer is built and bundled: [[Build and Packaging]]
