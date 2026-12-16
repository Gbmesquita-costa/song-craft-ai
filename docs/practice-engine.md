# ScoreTime: deterministic score timing engine (planned)

> **Status: planned, not implemented.** Nothing in this document exists in the
> code yet. The app around it (auth, Postgres, the dashboard prototypes and the
> YIN tuner) is described in the [README](../README.md).

ScoreTime is a standalone, pure TypeScript library with its own notation, compiler
and CLI. SongCraft is only its first consumer and test bed.

## The hard problem

Turn a written score into **one exact playback timeline**, and drive practice
from it deterministically. Concretely, the engine must get these right:

1. **Repeats and jumps flattened into a single timeline.** Repeat barlines,
   first/second endings (voltas), D.C. and D.S. al Fine / al Coda, To Coda and
   Fine have to unfold into the exact sequence of bars a player performs. The
   same written bar can occur several times in that sequence, so every
   timeline position is addressed as *(bar, beat, pass)*, not just *(bar, beat)*.
2. **Exact musical time.** Meter changes, tuplets (including nested ones), ties
   and dotted values are computed with rational arithmetic (whole-note
   fractions over `bigint`), never floats, so a bar always sums exactly to its
   time signature and nothing drifts over long pieces.
3. **A tempo map with two-way conversion.** Step tempo changes and linear
   accelerando/ritardando ramps map score position to seconds and back. Step
   segments stay exact (rational). A ramp's time is a closed-form log integral
   (not rational), so it is evaluated in floating point with a stated error
   bound, and the inverse (seconds -> position) must be monotonic and round-trip
   within that bound.
4. **Sample-accurate scheduling without drift.** Event times become sample
   frames at a given rate (e.g. 48 kHz) by rounding the *cumulative exact time*
   once, never by summing rounded durations, so 10,000 loop repetitions
   land on the same frame as computing the end time directly.
5. **Deterministic, replayable practice sessions.** A session is an
   append-only event log (loop set, tempo changed, repetition completed,
   paused...) folded by a pure reducer using a logical clock, so a session
   interrupted at any point (crash, closed tab) is restored exactly by replay.

## Components

| Component | Input -> output |
| --- | --- |
| **Notation format + parser** | A small text format of my own (`.scn`) -> score AST, with line/column errors for malformed input (unclosed repeat, To Coda without a Coda, bar overfilled or underfilled, bad tuplet). Includes a printer so `parse(print(ast)) == ast`. |
| **Score model + validation** | AST -> validated score: bars, meters, voices, notes/rests, ties, tuplets, navigation marks. |
| **Timeline compiler** | Score -> flattened timeline of bar occurrences `(bar, pass)` with exact start/end in whole notes, following documented repeat/jump conventions (e.g. repeats are skipped after a D.S. unless marked otherwise). |
| **Tempo map** | Tempo marks -> position <-> seconds <-> sample frames. |
| **Practice scheduler** | Loop a bar range (resolved to specific passes), count-in, tempo ladder (start at a percentage, step up after N clean repetitions, cap at 100%). Tempo or loop changes take effect at the next bar boundary, deterministically. |
| **Session event log** | Versioned events persisted append-only in Postgres with `(sessionId, seq)` uniqueness; state = `fold(reducer, events)`; snapshot + tail replay. |
| **Demo (thin)** | The existing practice screen shows the compiled timeline with a visual cursor driven by a fake clock. It is a demo, not the goal. |

Example of the planned notation (syntax will be specified as part of the work):

```text
title: Estudo em Lá menor
meter 4/4
tempo q=80
segno
|: A4 q C5 q E5 q A5 q | 3:2{ G5 e F5 e E5 e } D5 q~ D5 h |
[1. C5 w :| [2. B4 h E4 h tocoda |
tempo q=80 -> q=100 over 4 bars
| A4 w | G4 w | F4 w | E4 w |
ds al coda
coda | A4 w ||
```

## How it is checked

All engine checks run with `yarn test` (Vitest) without a database, browser or
audio device. The tests of the Postgres event store run under a separate
script (`yarn test:db`) against the local database, so `yarn test` stays
database-free.

- **Reference outputs (golden files).** `fixtures/*.scn` scores, each with a
  hand-written expected timeline (`*.timeline.json`: bar occurrences, passes,
  start times as fractions, seconds and frames). They cover every repeat/jump
  form, voltas, nested tuplets, meter changes and tempo ramps.
- **Property tests (fast-check).**
  - parse/print round trip;
  - every bar's contents sum exactly to its meter;
  - the timeline is gap-free and strictly increasing, and its total length
    equals the sum of the bar occurrences;
  - `secondsToPosition(positionToSeconds(p)) == p` (exact for steps, within the
    stated bound for ramps), and both are monotonic;
  - frame of the cumulative time never drifts, however many loop repetitions;
  - for any event sequence and any crash point, replaying the persisted prefix
    gives exactly the state that was live at that point, and snapshot + tail
    replay equals full replay.
- **Differential testing.** A deliberately naive reference interpreter (a
  playhead that follows repeat and jump marks bar by bar) must produce the same
  timeline as the compiler for thousands of randomly generated valid scores.
- **A command-line check.** `scoretime compile song.scn` prints the compiled
  timeline, so any reference output can be reproduced and compared by hand.

Success bar: every golden fixture matches exactly; zero property or
differential failures over 10,000 generated cases per property; zero frame
drift; replay equals the live state at every crash point.

## Out of scope

Audio transcription, ML models, audio recording or playback quality, and any
external service. The engine is pure TypeScript and runs offline.
