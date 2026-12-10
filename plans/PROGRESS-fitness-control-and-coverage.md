# Fitness control and coverage — progress log

The hand-off between chat windows for `PLAN-fitness-control-and-coverage.md`. One entry per window, newest last.

Each entry covers:
- the date, window and step;
- the files changed, with their backups;
- the harness lines before → after;
- any deviation from the plan, and why;
- anything left for the next window.

Re-read the log before appending. Never edit another window's entry.

## 2026-10-03 · W1 · step 1.1 harness and v4 fixture

**Where.** `~/helth`, branch `fitness-plan` at `c7015a2`. Part H's setup was already done on this machine except the browser: `python3 -m playwright install chromium` ran in this window (Chrome Headless Shell 153.0.8010.12, `~/.cache/ms-playwright`) and `check-workout.py` launches. No app file was edited, so `git diff -- fitness js index.html service-worker.js` is empty. Nothing committed.

**Files.**
- `tools/check-training.js` (+68 / −3): cases H1a, H2a, H2b, H2c, H5, H9, and a `kg` option on `sess()`. Backup: `tools/check-training.backup-20261003-054201.js`.
- `tools/check-workout.py` (+67): cases H1b and H6, and the header lines that list them. Backup: `tools/check-workout.backup-20261003-054201.py`.
- `tools/fixtures/v4-midworkout.json` (new, 19.5 KB): see below.
- `plans/PROGRESS-fitness-control-and-coverage.md` (this file, new). `plans/PLAN-fitness-control-and-coverage.md` was already in place from Part H's setup, untracked, and I didn't touch it.

**The "before" record: every new case FAILs with Part F's numbers, 0 errors.**

| Case | Where | Measured on this tree | Part F's "Before" |
|---|---|---|---|
| H1a | Node | `ready/ready`, load step to **12.5 kg**, 2 comparable of 2 logged at 5 kg against a 10 kg rx | `ready`, step to 12.5 kg ✓ |
| H1b | Playwright | logged 5 kg on every set by clicks; saved rx load **10 kg** (prescribed 10) | saved `rx` load 10 ✓ |
| H2a | Node | `reduce/declining` → Incline Push-up (step), totals 45 → 42 → 39 | `reduce` → Incline ✓ |
| H2b | Node | `reduce/declining` → Incline Push-up (step), totals 36 → 35 → 34 | `reduce` ✓ |
| H2c | Node | `reduce/declining` → Incline Push-up, totals 36 → 29 → 22 | `reduce` ✓ — **the control: PASSes before and after, on purpose** |
| H9 | Node | `ready/ready`, `double` undefined, lands Incline Push-up at **counter** | one step (counter) ✓ |
| H5 | Node | `owns({dumbbells}, "dip_6")` → **true** (dumbbells + bar → true) | true ✓ |
| H6 | Playwright | Goblet Squat's badge reads **"NEEDS KETTLEBELLS"** (dumbbells owned, no kettlebells) | "needs kettlebells" ✓ |

**Old cases still pass.**

| Check | Result |
|---|---|
| `check-workout.py`, before any edit | 44 pass, 0 fail, 0 error |
| `check-workout.py`, after (final run, exit 1) | 44 pass, **2 fail (H1b, H6)**, 0 error |
| `check-training.js` | 28 old cases PASS, plus H2c PASS; H1a, H2a, H2b, H5, H9 FAIL (exit 1) |
| `check-training-data.js` | OK |
| `check-muscle-map.js` | OK |
| `check-syncmerge.js` | 6 pass |

**Each new case can pass.** A case that can't pass is also a harness defect, so I built a scratch copy of the tree (in the session scratchpad, not in the repo) with a crude version of each fix, and ran the new cases against it:
- Node (`check-training.js` run from the scratch tree): H1a, H2a, H2b, H2c, H5 and H9 all PASS, and every old case still passes.
- Playwright (`--only H1b,H6` from the scratch tree): H1b PASS (saved load 5 kg) and H6 PASS (badge reads "READY").

The scratch fixes were throwaway and **are not W2's answer**. What they did, so W2 can see the shape the cases accept:
- `exposures` gained `weights`, and `comparable` rejected a loaded exposure whose working sets weren't all at its `rx` load.
- The step-back rule needed totals falling twice, the latest not at the top on every set, and either a total ≥ 10% below the best of the three or a set below the range's bottom.
- `recommend` set `double: true` and `steps: [first, second]` when both sessions were ≥ 1.5× the top, leaving `step` as the first.
- `dip_6`'s equipment became `["pullupBar", ["dumbbells", "kettlebells"]]`.
- `rxAsLogged` saved a uniform logged weight even when the load was known.
- The preview swap's `missingFor` used `Training.owns`.

**The v4 fixture.** `tools/fixtures/v4-midworkout.json` has the same two keys as the v3 one (`ironframe.state.v1`, `ironframe.ui`) plus a `_note`. It was written by this build (no fix applied), by real clicks with the clock set to Asia/Kolkata dates; `evaluate` was used only to read `localStorage`.
- Onboarded 27 Sep on the rotation, with a pull-up bar, dumbbells, bench and kettlebells.
- Assessment answers: Push-up, Dead Hang, Pause Squat, Hip Thrust, Hollow Body Hold, Pike Push-up, **Parallel Bar Dip**. The row isn't answered, so it starts at its first movement.
- A finished push workout on 27 Sep and a finished pull workout on 29 Sep, every set rated Just right, so both carry an `rx`.
- The next workout (Legs: Pause Squat, Hip Thrust, Hollow Body Hold) begun 07:30 IST on 1 Oct with 7 / 8 / 9 logged on its first movement, not finished.

I chose the Parallel Bar Dip answer so that K9's "`dipBars` inferred from a logged Parallel Bar Dip" can be tested from the fixture alone. Checked: seeded into the app it boots at version 4, resumes the draft (7, 8, 9), leaves all eight slots unchanged and logs 0 page errors. That was a one-off check, not a harness case: K9 belongs to Stage 2.

**Deviations from the plan.**
1. **`sess()` in `check-training.js` now logs the prescribed load by default** (`weight: o.kg ?? o.loadKg ?? 0`). It used to log weight 0 for every set. That changes nothing today, but F1's fix makes `comparable` read the weights, and the scratch run showed `C2-load` then failing because its fixtures "lifted" 0 kg against a 10 kg rx, which the app can't produce (it pre-fills the weight). Without this edit W2 would have had to touch a case that isn't theirs.
2. **H9 reads the landing from `r.steps` when it exists, else `r.step`.** Part B says `recommend` returns `double: true` and two steps without naming the field, so the case accepts either and says which it found.
3. **H1a and the Playwright H1b check the saved/offered numbers only.** The card text "logged at 5 kg, not 10 kg" and the *Set slot to 5 kg* choice are screen copy W2 writes; I didn't pin their wording.
4. **The old Node suite is 28 cases, not 29.** R3's entry says 29; counting `PASS` lines in the backup copy gives 28. Nothing was removed.

**Left for W2 and R1.**
- **H2c is a control**: it passes today and must still pass after F2's fix. Don't read it as a harness defect.
- **The cases pin behaviour, not field names**, apart from the `double` flag Part B names. If W2 shapes the two steps differently from `steps` / `step`, adjust H9's one-line reader in the same diff and say so here.
- **Not run:** the Android and desktop shells, and themes by eye (no UI changed).
- **Before committing for the handoff:** `tools/__pycache__/` and the two `*.backup-20261003-054201.*` files are untracked. Part H's `git add -A -- . ':!*.backup-*' ':!*__pycache__*'` leaves them out. The plan file in `plans/` is also still untracked and will be included.

## 2026-10-03 · W2 · step 1.2 rule and data fixes

**Where.** `~/helth`, branch `fitness-plan`, on W1's uncommitted tree. Nothing committed.

**Files.** Backups are `*.backup-20261003-055617.*` beside each file.
- `fitness/training.js`:
  - **F1:** `exposures` carries `weights`. `comparable` rejects a loaded exposure unless every performed set (value > 0) was at its `rx` load. A new `why: "off-load"` (with `loggedKg`) reports that the latest session was lifted at one weight that isn't the `rx` load.
  - **F2:** the new step-back rule.
  - **F9:** `double` / `steps`.
- `fitness/training.data.js`: `REDUCE_MIN_DROP = 0.10` and `DOUBLE_STEP_AT = 1.5`. `dip_6` now needs `["pullupBar", ["dumbbells", "kettlebells"]]`.
- `fitness/basalt.js`:
  - `EXERCISE_DB` `dip_6` now matches the catalogue.
  - `rxAsLogged` saves a uniform logged weight even when the load is known, and mixed weights as `null`.
  - `decide` gains `"load"` and `"step2"`.
  - The card has the off-load line with *Set slot to X kg* / *Keep Y kg*, and the double-step line with *Step up two* / *One step* / *Repeat*.
  - The Program status lines; the report counts a double step as 2.
  - F6: a new `gearMissing` (`Training.owns`, then `missingGear`) is used by all three badges.
  - F10: the comment is corrected. The state-shape comment documents the new decision fields.
- `service-worker.js`: `CACHE_VERSION` v50 → v51.
- `tools/check-workout.py`: T23 only (see deviation 1).

**Harness lines, before → after.**

| Check | Before (W1's record) | After |
|---|---|---|
| `check-training.js` | 29 PASS, 5 FAIL (H1a, H2a, H2b, H5, H9) | **all passed**, 34 PASS |
| H1a | `ready/ready`, load to 12.5 kg | `repeat/off-load`, no step, 0 comparable |
| H2a | `reduce` → Incline | `repeat/effort` |
| H2b | `reduce` → Incline | `repeat/below-top` |
| H2c (control) | `reduce` → Incline | `reduce` → Incline |
| H9 | one step, counter | `ready`, `double true`, lands Incline at **table** |
| H5 | dumbbells only → true | dumbbells only → **false**; + bar → true |
| `check-workout.py` | 44 pass, 2 fail (H1b, H6), 0 error | **46 pass, 0 fail, 0 error** (exit 0) |
| H1b | saved rx load 10 | saved rx load **5** |
| H6 | "NEEDS KETTLEBELLS" | "READY" |
| `check-training-data.js` / `check-muscle-map.js` | OK / OK | OK / OK |
| `check-syncmerge.js` | 6 pass | 6 pass |

**The new screens, driven by clicks** (scratch `w2_screens.py`, not a harness case; 0 page errors in both runs):
- **Off-load:** a 10 kg Dumbbell Overhead Press slot logged at 5 kg.
  - The card reads "Logged at 5 kg, not 10 kg, on 1 Oct — set this slot to 5 kg?" with *Set slot to 5 kg* and *Keep 10 kg*.
  - Program reads "logged at 5 kg, not 10 kg — see Workout".
  - The click sets the slot to 5 kg (`why: "set to the weight you logged"`) and stores `{ choice: "load", kg: 5, at }`.
- **Double:** Wall Push-up logged at 18 / 18 / 18 twice.
  - The card reads "…far past the top both times — step up two, to Incline Push-up, table height (~75 cm)?" with three buttons.
  - *Step up two* lands Incline at table height and stores `{ choice: "step", steps: 2, at }`.

**Deviations, and choices the plan left open.**
1. **T23 (an old case) now gives its user a pull-up bar.** It did Weighted Dip from the v3 fixture, which has dumbbells and no bar: exactly the F5 bug. After the fix the dip slot falls back to an owned unloaded dip, so there's no weight box, and the case ERRORed. Its own checks are unchanged and pass.
2. **Off-load is a new reason, `"off-load"`.** It comes right after `no-load` and before everything else, so the card asks about the load instead of showing ready or step-back evidence from older sessions at the slot's load. Its `key` and `evidence` are the off-load session, so *Keep 10 kg* is a normal `repeat` decision and the next session asks again. Mixed weights aren't off-load: that session simply isn't evidence.
3. **Sessions saved before this build with an off-load weight stay non-comparable, even after *Set slot to 5 kg*.** Their saved rx says 10 kg. Only sessions from this build on (which save 5 kg) count. Today no slot can hold a loaded exercise (F3), so no real history is affected.
4. **Shape of the double step:** `step` stays the first step, `steps` is `[first, second]` and `double: true`. Otherwise `double: false`, `steps: null`. H9's reader is untouched.
5. **Step-back with no top** (a skill without a standard): only the 10% fall decides, because there's no top to be at and no bottom.
6. ***Set slot to X kg* is allowed during a recovery block.** It records what you lifted; it isn't a step the app offers.
7. **The swap badges' wording** now comes from `missingGear` ("needs dumbbells or kettlebells", "needs a pull-up bar and …") instead of a comma list of every token. The preview's "needs gear" badge is unchanged.

**Left for R1.**
- **Not run:** the Android and desktop shells. The two new button rows weren't checked by eye in both themes or at 390 px. They reuse the existing `btn--sm` row with `flex-wrap`.
- **Noticed, not touched:** two guide lines (`basalt.js` "Equipment:" in the exercise modal, and the skills list's `equip`) print raw tokens joined by commas. Weighted Dip now shows "pullupBar, dumbbells, kettlebells" there, as Goblet Squat already did. That's display only; Stage 4's directory replaces it.
- **Before committing for the handoff:** the five new `*.backup-20261003-055617.*` files (three in `fitness/`, `service-worker.backup-…js`, and `tools/check-workout.backup-…py`; plus W1's two) are untracked, and Part H's `git add` excludes them.
