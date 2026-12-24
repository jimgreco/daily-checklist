---
name: verify
description: How to check a change to Ritual Cue end to end. Use after any code change and before reporting work as done.
---

# Verify Ritual Cue

A native iPhone app with a widget (`Daily/`, `DailyShared/`, `DailyWidget/`), a mobile web app and a Node server (`server/`). Web, native and widget state must stay consistent.

## 1. Fast checks

```bash
npm --prefix server ci
npm --prefix server test
```
For browser changes:
```bash
cd server && npx playwright install chromium && npm run test:e2e
```


## 2. Run it

```bash
cd server && npm start       # http://127.0.0.1:8787  (site at /, web app at /app)
```
Without Postgres the server uses `server/data/database.json`. On localhost use **Local dev sign in**.

Native: `xcodegen generate`, then run the `Daily` scheme of `Daily.xcodeproj` in the iOS simulator. The debug build talks to `http://127.0.0.1:8787`.


## 3. Exercise the change

- Add a repeating task, check it off, and confirm it returns on its next occurrence.
- Jump to another date and use return-to-today.
- Snooze a task with a preset; confirm quiet hours hold back a follow-up.
- Check a task off on the web and see it checked on the iPhone after sync, and the reverse.
- Go offline on the iPhone, check something off, come back online: the change merges once.
- The widget shows the same state as the app.


## 4. Before you report done

- Server tests pass; `test:e2e` passes for web changes; native changes were run in the simulator.
- Startup still only checks the schema contract. If you needed a schema change, you wrote a migration and updated the contract, and you did not make the server create or repair tables.
- A Release run includes both server deployment and iOS upload. Report each result separately.

If the session has no Xcode or simulator (a Linux cloud session), run every check above that does not need one and say plainly in your report that the native check was not run.
