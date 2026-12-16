# Architecture

All diagrams are original and conceptual. They describe responsibilities, not production class or file names.

## 1. Layers

```mermaid
flowchart TD
    L0[Screens]
    L1[State]
    L2[Puzzle engine]
    L3[Services]
    L0 --> L1 --> L2 --> L3
    L3 --> X0[Firebase]
    L3 --> X1[Store And Ads]
    L3 --> X2[On Device]
```

## 2. Main flow

```mermaid
flowchart LR
    TAP[Tap arrow] --> E{Path clear?}
    E -->|yes| OUT[Arrow leaves the board]
    E -->|no| H[Lose a heart]
    OUT --> C{Board empty?}
    C -->|yes| WIN[Level complete]
```

## 3. Responsibilities

| Layer | Responsibility |
|---|---|
| Screens | Levels, endless, daily, leaderboard, achievements |
| State | Riverpod providers and go_router navigation |
| Puzzle engine | Arrow rules, shaped levels, seeded generator |
| Services | Audio, notifications, purchases, ads |


## 4. Connected systems

| System | Used for |
|---|---|
| Firebase | Account and cloud progress, Leaderboard, Analytics and crash reports |
| Store And Ads | Play Billing purchases, Ad mediation |
| On Device | Saved progress and settings, Local reminders |
