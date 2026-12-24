# Design principles: Ritual Cue

Draft from `server/web/styles.css`. Correct anything that is wrong.

## Visual system

- Light and warm. `--bg #f5f3ef`, `--bg-deep #ece9e3`, `--card #ffffff` (with a glass variant `--card-glass`), text `--ink #1a1c25`, `--muted #686b74`.
- Accent is violet: `--accent #6252dc`, `--accent-strong #5144c8`, `--accent-soft #efedff`.
- States have their own colors: danger `--danger #ad393f`, delayed `--delayed #92570d` on `--delayed-soft #fff2d9`.
- Soft, deep shadows (`--shadow-md`, `--shadow-accent`) and hairlines (`--line`, `--line-strong`).
- The web app respects `--safe-top` and `--safe-bottom`; it is used like a phone app.

## Patterns

- One list, large check targets, one tap to complete.
- A delayed or snoozed task looks different from an overdue one.
- Sign-in buttons share one width (`--auth-button-width`).
- The marketing site (`landing.css`) and the app (`styles.css`) are styled separately; keep them apart.

## Rules

- The iPhone app is the reference; the web app follows it.
- Use tokens, not raw colors.
- The admin page never displays configuration values or token material, only states.
