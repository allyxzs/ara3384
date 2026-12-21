# Puzzles & Logic Study Coach · ARA 3384

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Plans a friendly study routine for logic puzzles: sessions, exercises, review and streak goal.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Plans a friendly study routine for logic puzzles: sessions, exercises, review and streak goal. The demo is offline and deterministic: same input, same output, every time.

- Short sessions you repeat beat heroic sessions you skip.
- Review is where memory actually gets built.
- Count exercises done, not hours guessed.
- End each session writing tomorrow's first exercise.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:33840> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Sessions per week** = `4.0`
- **Minutes per session** = `30.0`
- **Exercises per session** = `8.0`
- **Review share (%)** = `25.0`

Outputs:

- **Hours per week**: `2.0`
- **Exercises per week**: `32.0`
- **Review minutes/week**: `30.0`
- **4-week streak goal (sessions)**: `16.0`

```console
$ ./bin/ara3384 demo
Puzzles & Logic Study Coach
{"agent": "ara3384", "name": "Puzzles & Logic Study Coach", "inputs": [4.0, 30.0, 8.0, 25.0], "result": [2.0, 32.0, 30.0, 16.0]}
$ ./bin/ara3384 calculate 4.0 30.0 8.0 25.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3384","port":33840}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

This is a playful learning aid: formulas are exact for the model shown (arithmetic steps, quadratic pattern fit, square/circle geometry), but real-world patterns can break the model. Probability here is for dice, coins and classroom play — never betting advice. Check surprising results by hand; that is where the learning is.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (33xx · Living Math & Patterns).
