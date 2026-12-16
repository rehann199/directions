# Technical Case Study: Directions

An arrow-escape puzzle game: tap the arrows in the right order so each one slides off the board without hitting another. It is based on read-only inspection of the project. No source is reproduced; descriptions are deliberately high level.

## 1. Context

Directions is a calm logic puzzle. Each board is filled with arrows, some straight and some bent. An arrow can leave only if nothing blocks its way, so the order of taps is the whole puzzle. It suits short sessions and needs no timer pressure.

## 2. Requirements that shaped the design

| Area | Requirement |
|---|---|
| Fairness | Every level shipped must be solvable |
| Offline | Core play and the daily puzzle work without a network |
| Compatibility | Saved progress survives engine changes |
| Reach | 15 interface languages |


## 3. Architecture

The main parts, from the interface down: Screens; State; Puzzle engine; Services. See [ARCHITECTURE.md](ARCHITECTURE.md) for diagrams.

## 4. Key decisions

### A puzzle engine ported with parity tests

The game rules had been validated in a JavaScript prototype, and a rewrite risked changing which levels were solvable. So the engine was ported to Dart line for line and checked against the original with parity tests. A literal port keeps some shapes a fresh design would not, in exchange for identical behaviour.

### A daily puzzle without a server

Every player should see the same puzzle on the same day, including offline. So the puzzle is generated from the date with a seeded random generator, so nothing has to be downloaded. Changing the generator would change past dates, so it has to be treated as a stable contract.

### Changing movement without breaking saves

A newer snake-like movement model was introduced after players already had saved progress. So the engine carries a version, and layouts built under the first model are preserved for existing saves. Two movement models have to be kept and tested.

## 5. Technology

| Layer | Technology |
|---|---|
| App | Flutter / Dart, `flutter_riverpod`, `go_router` |
| Engine | Pure Dart rules and seeded generator |
| Firebase | Account, cloud data, analytics, crash reporting |
| Monetisation | In-app purchases and ad mediation |
| Platform | `audioplayers`, `flutter_local_notifications` |
