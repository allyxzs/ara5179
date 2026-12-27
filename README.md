# Pixel Art in Games Curator · ARA 5179

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5179/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5179/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Pixel Art in Games Curator logo">

**pixel art in games curator with annotated selection, criteria, personal rankings and local recommendations.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

pixel art in games curator with annotated selection, criteria, personal rankings and local recommendations. The demo is offline and deterministic: same input, same output, every time.

- Rank by the library you actually have: games you own, minutes and notes on this device beat any global top-ten list, and references stay brief.
- Pixel art is discipline at 16 by 16: limited palette, readable silhouette, and every pixel placed like it pays rent.
- Progress is information, not pressure: a slower play week is data for the plan, and rest for hands, eyes and back comes before speed to the deadline.
- Everything stays on this device: export a local JSON backup you control; nothing about your saves, notes, references or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:51790> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Entries to rank (pixel art sprites)** = `40.0`
- **Already ranked** = `10.0`
- **Ranked per week** = `2.0`
- **Weeks of curation** = `6.0`

Outputs:

- **Still to rank**: `30.0`
- **Needed per week**: `5.0`
- **Projected ranked**: `22.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara5179 demo
Pixel Art in Games Curator
{"agent": "ara5179", "name": "Pixel Art in Games Curator", "inputs": [40.0, 10.0, 2.0, 6.0], "result": [30.0, 5.0, 22.0, 25.0]}
$ ./bin/ara5179 calculate 40.0 10.0 2.0 6.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara5179","port":51790}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your pages, scenes and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device. No betting and no real money: records, rankings and personal bests are play notes only. Protected game content only as brief reference; play and share only what you own or are licensed for. Pixel art is discipline at 16 by 16: limited palette, readable silhouette, and every pixel placed like it pays rent.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (51xx · Video Games, Digital Worlds & Play).
