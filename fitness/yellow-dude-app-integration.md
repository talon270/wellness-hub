# Integrating the Yellow Dude catalog into Wellness

Prepared 6 October 2026 against the working files in /home/talon/soomaries/helth. GitNexus tools and an index were unavailable; the findings below come from direct source reads and evaluation of the existing data modules. This is an integration proposal for the exercises the user selects.

The [expanded catalog](yellow-dude-exercise-requirements.md) now contains 218 complete exercise cards. The app currently exposes 86 EXERCISE_DB records. Of the 218 research entries, **75 have an existing or related mapping to 64 distinct app IDs**. Those include apparatus and assistance variants that need review; 143 have no such EXERCISE_DB mapping in this analysis. Some of those 143 already appear as text in Mobility or Running, so that number is not a count of entirely new app features.

The useful change is a searchable exercise library connected to the existing workout choices. A user can inspect requirements, choose an appropriate variation, confirm the equipment/setup, and log it with enough detail for the app to compare like sessions.

## What already exists

| Need | Existing implementation | Integration point |
| --- | --- | --- |
| Exercise names, gear, cues and mistakes | EXERCISE_DB in [basalt.js](basalt.js#L1476), including later variation definitions | Reuse canonical IDs and enrich the guide content. |
| Exercise guide | openGuideModal in [basalt.js](basalt.js#L4207) | Add prerequisites, setup, source, easier option and review status alongside existing cues. The guide already derives progression text from training rules. |
| Goal-based ranges, hold ranges and skill attempts | [training.data.js](training.data.js#L45), rangeFor | Maintain one prescription source. Review draft catalog doses before translating them into these rules. |
| Equipment checks | Training.owns in [training.js](training.js#L175), gearMissing in [basalt.js](basalt.js#L3127) | Expand equipment capabilities and apply the same resolver to guides, swaps and session building. |
| Step-up/repeat/reduce decisions | recommend in [training.js](training.js#L282) | Add prerequisite/review checks while retaining the user's choice to accept a suggestion. |
| Before-session movement choice | openPreviewSwap in [basalt.js](basalt.js#L3867) | Filter selected exercises by pattern, gear, readiness and availability. |
| Planche, front lever, handstand and L-sit tracks | SKILL_TRACKS / renderSkills in [basalt.js](basalt.js#L7946) | Enrich existing tracks; introduce selected back-lever or muscle-up tracks as optional skills. |
| Mobility routines | ROUTINES and the step player in [js/views/mobility.js](../js/views/mobility.js), plus fitness MOBILITY text | Reference common movement content from both surfaces while using the existing routine player and completion bookkeeping. |
| Running and timed intervals | Running module / planSprint in [basalt.js](basalt.js#L8435) | Route sprint work through the running timer/log. Design a separate interval adapter for rope/burpee conditioning. |
| Muscle and motion illustrations | [muscles.data.js](muscles.data.js), [phases.data.js](phases.data.js) | Add supported muscle tags for new movements. Show no phase animation until a suitable illustration exists; keep estimates labeled. |
| Saved prescriptions and synchronization | schema v4 in [basalt.js](basalt.js#L48), mergeTraining in [syncmerge.js](../js/syncmerge.js#L328) | Preserve existing IDs and historical prescriptions; migrate newly introduced state explicitly. |
| Offline delivery | Script order in [index.html](../index.html#L502), precache in [service-worker.js](../service-worker.js) | Cache new local data modules and bump the cache version when implementation ships. External YouTube clips remain online resources. |

## User experience

1. **Choose exercises.** Browse the catalog by movement, purpose, difficulty and available equipment. Save the user's selected IDs. Allow a selected advanced exercise to remain a future goal while its easier steps are practised.
2. **See why an exercise is available.** Show short labels such as “gear available,” “needs a band,” “check starting ability,” or “source variant needs review.” The present swap screen's “ready” badge means gear ownership only; improve that wording when adding physical prerequisites.
3. **Open an exercise card.** Put the start check, setup, two key cues and practice range first. Keep common errors, source video and deeper notes available on expansion. The source/evidence labels are useful to editors; normal users need a short plain-language status.
4. **Choose a manageable variation.** Show an easier option and optional next step. Let users see missing equipment before choosing. When only a different movement is available, label it as an alternative with a different training effect.
5. **Train and log the actual setup.** Record support height, assistance, grip, load and other difficulty-changing details. Reuse rep, hold and rest controls where their units fit.
6. **Offer progress from relevant evidence.** Combine comparable session logs with the starting checks and symptom flags. Present a next-step choice rather than advancing from a fixed repetition count alone.
7. **Connect recovery and mobility.** Link relevant wrist, shoulder or hip routine steps from an exercise card. Use the existing Mobility completion log so finishing the same routine through Fitness does not count twice. Show recent recovery context without claiming to diagnose readiness from sleep or soreness.

## Data and identity

Use a static, versioned content module for the reviewed exercise details, for example fitness/exercise.details.data.js. Keep its pure content available to both the Hub's Mobility view and the Fitness guides. Load it before its first consumer; if Mobility uses it at module initialization, that means before js/views/mobility.js, not merely before basalt.js.

Give each research item a stable source ID such as YD-P02. Link that item to a canonical exercise and, where needed, a setup variant. Store names, prerequisites, equipment capabilities, setup checks, purpose, cues, mistakes, alternatives, source links, review status and review date in the shared content. Keep actual prescription rules in TRAINING_DATA so two displayed rep ranges cannot drift.

| Research entry | Proposed relationship | History implication |
| --- | --- | --- |
| P01 wall push-up | Reuse push_1 | Enrich its card without renaming logged sessions. |
| P02/P03 incline push-ups | Reuse push_incline with a reviewed support-height setup | High and low supports remain distinct for comparisons. Current surface choices include counter/table/chair/step; match observed height rather than assuming the labels are exact. |
| R24/R26 door-frame/table rows | Related to pull_alt_tabledoor; distinguish apparatus | The existing combined name alone cannot identify which support was used. |
| R27/R28 table rows | Reuse row bodyAngle setup where appropriate | Bent-knee and straight-body logs already need separate setup evidence. |
| R29 weighted table row | Related row family with new loading behavior | Introduce explicit load and apparatus fields before counting it as comparable weighted work. |
| C09/C10/C11 L-sits | Related to core_3/core_4 with apparatus variants | Floor, bench and parallette clearance must remain distinguishable. |
| C27 dragon flag | Reuse core_6 after demonstration review | Keep its recorded range and prescription intact. |
| M01/M02/M03/M10 | Related existing Mobility routine steps | Add shared content references instead of duplicating routine completion events. |
| CO04 sprint | Reuse the Running concept and interval log | Keep running distance, duration and effort out of strength repetition totals. |

An example conceptual record, before selecting and reviewing this entry:

```json
{
  "sourceId": "YD-P02",
  "canonicalExerciseId": "push_incline",
  "variant": { "support": "high", "heightCm": null },
  "reviewStatus": "editorial-draft",
  "sourceEvidence": "C",
  "difficulty": "beginner",
  "selection": "unselected",
  "prerequisiteChecks": [
    "Comfortable wall push-up",
    "Controlled straight-body support at the chosen height"
  ],
  "setupChecks": ["Support is fixed and suitable for bodyweight loading"]
}
```

This illustrates the mapping, not a runtime schema already implemented. Persist selection and the user's actual setup separately from the shared editorial record. Unknown measurements stay unknown.

## Equipment and readiness

The current settings expose a pull-up bar, dumbbells, bench, kettlebells and rings. Selected catalog items may additionally require resistance bands, dip bars, parallettes, sliders, an ab wheel, a weight vest/belt, jump rope, a Nordic ankle anchor, a barbell/rack or particular environmental supports. Add only capabilities used by the selected items, with clear labels and unconfirmed defaults.

Resolve these known mismatches before activating affected exercises:

| Current behavior | Required correction |
| --- | --- |
| pull_alt_bandassist checks only pullupBar | Require suitable assistance equipment as well as a usable bar. |
| Nordic records have empty gear arrays | Require a suitable ankle restraint and knee support; band-assisted versions also require a band and its anchor. |
| dip_3 uses pullupBar as its equipment token | Distinguish parallel dip bars from an overhead pull-up bar. |
| push_e2_weighted requires dumbbells | Represent the actual load method, such as a vest or secured load, and keep its load convention consistent. |
| core_3/core_4 require bench | Model the floor/parallette/chair setups explicitly when those variants are selected. |
| Some furniture exercises have empty gear arrays | Represent the required support/environment; empty must not imply any room can support the movement. |
| Skill cards show raw EXERCISE_DB equipment | Use the same required/optional/alternative gear wording as swaps and workout building. |

TRAINING_DATA already expresses required items with AND and nested alternatives with OR. Preserve that capability; add setup/installation checks as separate facts rather than making a boolean equipment toggle certify a fixture. A setup check records the user's assessment, not a structural safety guarantee.

Physical readiness needs a separate result from gear ownership: known eligible, needs easier version, needs user assessment, or insufficient source detail. Plain-text prerequisite descriptions first support a guided checklist; do not automatically infer them from rep totals. If formal prerequisite IDs are added later, validate the graph and keep optional alternatives distinct from mandatory gates.

The catalog's editorial suggestions become candidates for review. The five unresolved variants (P24, R10, C16, C23, L13), the eight context-only mentions and expert skills require further definition before generated programming. Skill milestones are not compulsory steps in a general strength program.

## Progression, logs and persistence

Training.comparable already compares exercise ID, full setup identity, units, set count and recorded load; it excludes flagged, skipped and recovery sessions. Build on that behavior. New apparatus, assistance or range details should not silently make old sessions look equivalent.

There is an implementation constraint: current SETUPS gives an exercise one key with ordered values, and startOf only copies that key plus load. Multiple independent details such as support height, hand grip and band strength require a richer setup schema and changes to startOf, stepUp, stepDown, guide rendering and setup input handling. Do not add fields only to the UI and assume they survive a saved prescription.

Keep non-comparable aliases distinct until their equivalence is reviewed. Existing session snapshots remain the facts that were recorded; missing old apparatus or assistance values are unknown. New readiness assessments are self-reported with a timestamp and version of the check. Passing one assessment does not override a current pain flag.

Shared content can ship without a user-data migration. New persisted selections, assessments or structured setups need an explicit migration/version decision and sync merge behavior. mergeTraining currently handles slots, decisions and assessment specially; new maps need their own conflict semantics. Export/import and an older app encountering a newer save must retain the existing protection against rewriting unreadable data.

Use the Running log for running prescriptions, the Mobility player for mobility routines, and strength/skill prescriptions for their matching units. Rope intervals or timed flutter kicks may need explicit timed-work support: the present rangeFor primarily supports repetitions, holds and skills, so simply assigning a seconds label to a rep exercise is insufficient.

## Suggested implementation order

1. **Resolve selection and catalog mappings.** Record the user's chosen IDs; confirm ambiguous demos and apparatus variants. Convert reviewed content to the shared module and validate source references.
2. **Enrich existing guides and browsing.** Add search/filters and the detailed card fields for the selected items. Reuse existing canonical IDs. This is the first reviewable product result.
3. **Improve gear and starting checks.** Extend settings and the common availability resolver; update the preview swap, skill view and session builder together.
4. **Add selected new strength and skill records.** Register each canonical ID in EXERCISE_DB and TRAINING_DATA, link appropriate optional tracks, and add muscle/phase metadata where supported.
5. **Extend setup logging and prescriptions.** Introduce the required state changes and migrations; reconcile the catalog's proposed practice doses with goal-based app rules.
6. **Connect Mobility and conditioning.** Share exercise references with the routine player, retain one completion owner, and use appropriate interval units and logs.
7. **Ship offline and verify compatibility.** Update script loading and the service-worker precache/cache version. Review the completed UI and migration behavior before release.

For implementation, use the existing checks in tools/check-training-data.js, tools/check-training.js, tools/check-muscle-map.js, tools/check-syncmerge.js and the relevant cases in tools/check-workout.py. Extend them for concrete new behavior: bar without band, wrong bar type for dips, missing Nordic anchor, support/assistance changes, ambiguous exercise exclusion, round-trip setup persistence, older-session preservation and a routine completed through two views. A text-content-only stage needs content validation, not the full workout test suite.

This proposal follows the current working tree, which already contains unrelated training changes. It will need reconciliation against those changes when implementation begins.
