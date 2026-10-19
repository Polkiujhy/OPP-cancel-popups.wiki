# Functional tests — with dependencies

**Language / Język:** [Polski](https://github.com/Polkiujhy/OPP-cancel-popups/wiki/Testy-funkcjonalne) | **English**

Functional tests check real integration components. We distinguish patching
third-party components from running Galaxy inside the SC2 engine.

## Patcher and MPQ

Three tests in `tests/functional` require compatible unpatched Obs++ components
and local mpqcli. `OPP_OBSERVER_SOURCE` and `OPP_MPQCLI` specify their paths.
A missing dependency is a preparation error, not a skipped passing test.

Tests check transformation of real Triggers and Galaxy, preservation of other
elements, every MPQ file, refusal to patch again and changed hashes.
They use temporary outputs and do not overwrite the installed mod.
This is not a match or UI test.

## SC2 trials

These require the game, editor, compatible dependencies and a separate private
document. Galaxy scenarios and their bridges are in `tests/functional/scenarios`.
`prepare_functional_source.py` assembles the chosen scenario, prepares expectations
and gives banks a unique revision. A private document still needs to be built,
compiled and run in the editor.

| Area | Example gate |
| --- | --- |
| Queue | A/B/A, waiting over 10 s, full rows, wrap-around and overflow. |
| Add-ons | All six types, parent/child cancellation, real ESC/TAB and labels. |
| Morphs | Process matrix, positive/negative controls, repeats and attempt retention. |
| Warp-in | Closing/destroying sources, alternative power, mixed source loss and child deduplication. |
| BattleReport | Both owners, normal combat, neutral killer, Baneling and Remove. |
| Mixed regression | Multiple adapters and owners, exact counts, timers and GH Denied. |

## Conditions that are easy to confuse

`UnitIssueOrder=true` means the command was accepted. It does not prove
cancellation. We require an actual engine event and matching object/attempt
identity. Ability Complete does not replace Construct Cancel.

Stock Warpable has `Cancelable=0`. A private positive control uses an explicit
`Cancelable=1` override; a separate stock trial checks ESC without that change.
We do not ship the override or present it as a normal manual warp-in cancellation
feature.

Banks and control reads help assess UI state, but we inspect appearance in
a replay. A shared match with multiple clients is required to verify roles.
A synthetic fixture preview does not prove the role of a real observer.
