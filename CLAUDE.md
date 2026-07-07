# CLAUDE.md

Guidance for AI assistants working in this repository.

## What this is

**Laser Calc** is a single-file, client-side web app that estimates the cost of
laser-cutting metal parts on a **Bodor A3-00-GB 3000W** machine. The user
describes a job (material, thickness, cut length, number of piercings) in
natural language — or attaches a DXF / image — and the app asks Claude to
produce a structured price breakdown for both the shop owner and the client.

The entire application is **one file: `index.html`** (HTML + CSS + vanilla JS,
no build step, no dependencies, no framework). The UI is in **Russian**.

## Architecture

```
Browser (index.html)
  ├─ UI: chat interface, file attach/drag-drop, result cards
  ├─ parseDXF(): client-side DXF geometry parser → cut length + piercings
  ├─ SYSTEM prompt: pricing rules, speeds, material prices, output format
  └─ fetch() ─POST─▶ Cloudflare Worker proxy ─▶ Anthropic Messages API
                    (laser-proxy.89020000808r.workers.dev)
```

- **No backend in this repo.** The Cloudflare Worker at `PROXY`
  (`index.html:123`) is a separate deployment that forwards requests to the
  Anthropic API (it exists to work around browser CORS and to relay the
  `x-api-key` header). Its source is **not** in this repository.
- The user pastes their **Anthropic API key** into the top bar; it lives only
  in the browser tab (never persisted) and is sent per-request as `x-api-key`.
- Conversation state is the in-memory `history` array (`index.html:168`); a page
  reload clears everything.

## Key components in `index.html`

| Area | Location | Purpose |
| --- | --- | --- |
| `PROXY` | `~line 123` | Cloudflare Worker endpoint the app POSTs to |
| `SYSTEM` | `~line 125` | The full calculator prompt: tariffs, cutting speeds, metal price list, sheet sizes, time/cost formulas, and the **strict output format** |
| `parseDXF()` | `~line 209` | Parses `LINE`/`ARC`/`CIRCLE`/`(LW)POLYLINE` entities to compute total cut length (mm→m) and piercing count |
| `buildContent()` | `~line 266` | Assembles the Anthropic message `content` blocks (text + base64 images + DXF summary) |
| `buildResultCard()` | `~line 299` | Parses the model's `[ДЛЯ МЕНЯ]` / `[ДЛЯ КЛИЕНТА]` sections into styled result cards |
| `send()` | `~line 354` | Main request flow: validate key → append to `history` → call proxy → render reply |

## Business logic lives in the prompt

The pricing math is **not** in JavaScript — it is defined in the `SYSTEM`
prompt and executed by Claude. When changing pricing behavior, edit the
`SYSTEM` string, not the JS. Values currently encoded there:

- **Tariffs:** cutting 45 ₽/m, piercing 3 ₽/pc, machine time 14000 ₽/h
- **Cutting speeds** per thickness (3–12 mm) for Ст3 / black steel
- **Metal price list** ₽/m² per thickness (2–20 mm)
- **Sheet sizes:** 2 mm → 1250×2500, 3–12 mm → 1500×3000
- **Time formula:** `((length_m/speed) + (piercings×time_s/60))/60 × 2.7`
- **Client pricing multipliers:** cash ×1.0, no-VAT ×1.1111, with-VAT ×1.4333
- **Output format** is strict — the two bracketed section headers and the exact
  Russian line labels are what `buildResultCard()` depends on. Changing labels
  in the prompt without updating the parser will break the result cards.

## The Claude model

The request uses `model:'claude-sonnet-4-6'` (`index.html:385`). If asked to
change models, update only this literal. Note this is the model the *app*
calls at runtime — it is unrelated to whatever model is assisting with edits.

## Development workflow

- **Run it:** open `index.html` directly in a browser, or serve the folder
  (e.g. `python3 -m http.server`) and visit it. No install, no build.
- **Test a calculation:** you need a valid Anthropic API key and the proxy to
  be reachable. Without them, the UI loads but `send()` returns a connection
  error.
- **Test DXF parsing offline:** `parseDXF()` is pure and needs no network —
  attach a `.dxf` file and check the length/piercing count shown in the
  attachment tag.
- There are **no tests, linters, or CI** configured in this repo.

## Conventions

- Keep everything in the single `index.html` file — do not introduce a build
  system, framework, or external dependencies unless explicitly asked.
- Match the existing terse, compact code style (short names, minimal
  whitespace) and CSS-variable theme (see `:root` at `index.html:9`).
- Preserve the Russian-language UI strings and the prompt's exact output
  format contract with `buildResultCard()`.
- Never hardcode or commit API keys — they are user-supplied at runtime.

## Git

- Active development branch: `claude/claude-md-docs-ra822y`.
- Default branch: `main`. History is a series of "Add files via upload"
  commits (files were uploaded through the GitHub UI).
</content>
</invoke>
