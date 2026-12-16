# Engineering Challenges

Outcomes describe intended behaviour of the design; no metrics are claimed.

---

## 1. A puzzle engine ported with parity tests

**Problem**
The game rules had been validated in a JavaScript prototype, and a rewrite risked changing which levels were solvable.

**Engineering approach**
The engine was ported to Dart line for line and checked against the original with parity tests.

**Trade-offs**
A literal port keeps some shapes a fresh design would not, in exchange for identical behaviour.

**Outcome**
Levels behave the same in the app as in the validated prototype.

---

## 2. A daily puzzle without a server

**Problem**
Every player should see the same puzzle on the same day, including offline.

**Engineering approach**
The puzzle is generated from the date with a seeded random generator, so nothing has to be downloaded.

**Trade-offs**
Changing the generator would change past dates, so it has to be treated as a stable contract.

**Outcome**
The daily mode works offline and is reproducible.

---

## 3. Changing movement without breaking saves

**Problem**
A newer snake-like movement model was introduced after players already had saved progress.

**Engineering approach**
The engine carries a version, and layouts built under the first model are preserved for existing saves.

**Trade-offs**
Two movement models have to be kept and tested.

**Outcome**
The game could improve without resetting anyone.
