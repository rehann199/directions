<div align="center">

<img src="assets/branding/app-icon.png" alt="Directions app icon" width="110" />

# Directions

**An arrow-escape puzzle game: tap the arrows in the right order so each one slides off the board without hitting another.**

**Android**<br/>
Flutter · Dart · Riverpod · Firebase

![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?logo=flutter&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)
![For sale](https://img.shields.io/badge/Product-For%20sale-7C4DFF)

<table>
  <tr>
    <td><img src="assets/screenshots/directions-board.webp" width="250" alt="Level board of arrows on a dark grid with three hearts" /></td>
    <td><img src="assets/screenshots/directions-wrong-move.webp" width="250" alt="A blocked arrow highlighted in red as a wrong move" /></td>
  </tr>
</table>
<sub>Google Play store graphics.</sub>

</div>

---

## Live App

<p>
  <a href="https://play.google.com/store/apps/details?id=com.futurewatch.arrow_escape"><img alt="Get it on Google Play" src="https://img.shields.io/badge/Google%20Play-Get%20the%20app-414141?style=for-the-badge&logo=googleplay&logoColor=white" /></a>
  <a href="https://fw-global-orpin.vercel.app/demos/directions/index.html"><img alt="Try the web demo" src="https://img.shields.io/badge/Web%20demo-Try%20it-111827?style=for-the-badge&logo=googlechrome&logoColor=white" /></a>
</p>

On Google Play as **Directions: Arrow Escape Games**.

<!-- fw-sale:start -->
## Reach & Availability

| | |
|---|---|
| **Product sale** | This is a Future Watch product and it is **available to buy or license** for your own business. [Ask about buying Directions](https://futurewatch.co/contact?type=product&ref=directions) or email [rehan@futurewatch.co](mailto:rehan@futurewatch.co). |
<!-- fw-sale:end -->

## Product at a Glance

|  |  |
|---|---|
| **What it is** | A logic puzzle: clear the board by sending arrows out in a safe order |
| **Platform** | Android (Flutter) |
| **Content** | 1,000 levels, with shaped boards from level 101, plus an endless mode and a daily puzzle |
| **Rules** | Three hearts per level; tapping a blocked arrow costs one |
| **Progress** | Leaderboard and achievements |
| **Languages** | 15 interface languages |
| **Code size** | About 39k lines of Dart, with 74 test files |


## Live Product Showcase

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/directions-board.webp" width="220" alt="Level board of arrows on a dark grid with three hearts"/><br/><sub><b>Puzzle board</b><br/>Three hearts per level</sub></td>
    <td align="center"><img src="assets/screenshots/directions-wrong-move.webp" width="220" alt="A blocked arrow highlighted in red as a wrong move"/><br/><sub><b>Wrong move</b><br/>A blocked arrow costs a heart</sub></td>
    <td align="center"><img src="assets/screenshots/directions-endless.webp" width="220" alt="Endless mode with streak counters and difficulty choices"/><br/><sub><b>Endless</b><br/>Difficulty choices and streaks</sub></td>
    <td align="center"><img src="assets/screenshots/directions-levels.webp" width="220" alt="Level select grouped by difficulty"/><br/><sub><b>Levels</b><br/>Grouped by difficulty</sub></td>
  </tr>
</table>

## Key Features

- **Levels.** A long campaign that moves from small grids to shaped boards.
- **Endless.** Fresh puzzles at a chosen difficulty, with current and best streaks.
- **Daily puzzle.** One puzzle per calendar date, the same for every player.
- **Path-following movement.** Arrows move along their own path, so bent shapes escape the way they look.
- **Leaderboard and achievements.** Progress that persists across sessions.
- **Reminders and settings.** Local notifications, sound and language options.

## Engineering Highlights

### A puzzle engine ported with parity tests
- **Problem:** the game rules had been validated in a JavaScript prototype, and a rewrite risked changing which levels were solvable.
- **Approach:** the engine was ported to Dart line for line and checked against the original with parity tests.
- **Outcome:** levels behave the same in the app as in the validated prototype.

### A daily puzzle without a server
- **Problem:** every player should see the same puzzle on the same day, including offline.
- **Approach:** the puzzle is generated from the date with a seeded random generator, so nothing has to be downloaded.
- **Outcome:** the daily mode works offline and is reproducible.

### Changing movement without breaking saves
- **Problem:** a newer snake-like movement model was introduced after players already had saved progress.
- **Approach:** the engine carries a version, and layouts built under the first model are preserved for existing saves.
- **Outcome:** the game could improve without resetting anyone.

More: [docs/ENGINEERING_CHALLENGES.md](docs/ENGINEERING_CHALLENGES.md).

## Architecture

<p align="center">
  <img src="assets/diagrams/system-overview.svg" alt="Directions system overview diagram" width="900" />
</p>

```mermaid
flowchart LR
    TAP[Tap arrow] --> E{Path clear?}
    E -->|yes| OUT[Arrow leaves the board]
    E -->|no| H[Lose a heart]
    OUT --> C{Board empty?}
    C -->|yes| WIN[Level complete]
```

Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Technology Stack

| Layer | Technology |
|---|---|
| App | Flutter / Dart, `flutter_riverpod`, `go_router` |
| Engine | Pure Dart rules and seeded generator |
| Firebase | Account, cloud data, analytics, crash reporting |
| Monetisation | In-app purchases and ad mediation |
| Platform | `audioplayers`, `flutter_local_notifications` |


## Documentation

| Read | For |
|---|---|
| [Technical case study](docs/TECHNICAL_CASE_STUDY.md) | End-to-end write-up |
| [Architecture](docs/ARCHITECTURE.md) | Layers, flows and diagrams |
| [Engineering challenges](docs/ENGINEERING_CHALLENGES.md) | Problem, approach, trade-offs, outcome |
| [Product overview](docs/PRODUCT_OVERVIEW.md) | Features and flows |
| [Privacy and source](docs/PRIVACY_AND_SOURCE.md) | What is and is not published |


## Source Code

This repository is a portfolio showcase for a production application. Production source code is maintained privately. See [RIGHTS.md](RIGHTS.md) for usage terms.
