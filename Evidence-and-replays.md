# Evidence and replays

**Language / Język:** [Polski](https://github.com/Polkiujhy/OPP-cancel-popups/wiki/Dowody-i-replaye) | **English**

A test result belongs to a specific run. Its revision, code hash and dependency
set identify whether we are inspecting the same version.

## What we retain

- The approved contract and scenario expectations.
- Production module sources/hashes, Triggers, UI and data.
- The private map/mod and the actual MPQ loaded by the game.
- Native compilation results and an export of compiled code.
- The main bank, every fragment, a complete event trace and an identity receipt.
- Runtime logs, actual ESC/TAB/click input and images of the relevant scenes.
- A new replay, the game version and identified dependencies.

We verify an MPQ by reading every file back and comparing its bytes.
A receipt connects the map, mod and sources; it does not prove correct behaviour.

## Banks must be complete

We check EventN range/continuity, closed fragments, expected attempt names,
exact tags, owners, types and timing. A matching cancellation total is not enough:
counting one child twice and missing another could produce the same total.

Large matrices are split into complete banks. A missing end cannot be replaced
by manually setting `Done=1`. An interrupted probe remains incomplete.

## Replays and rendered UI

Before Rewind, we freeze original banks and artifacts. Playback may rerun
the script and change output files. We check seeking in both directions,
pause, speeds, perspective changes and the shared notification toggle.

We inspect the name, icon, owner colour, count, position and display duration.
Reading a control cannot replace checking for clipped text or obscured UI.

## Status and history

PASS means the stated scope was satisfied. FAIL preserves an unsuccessful result;
OPEN/UNVERIFIED means required evidence is missing. Manual acceptance is marked
only after it actually happens.

A fix does not turn historical FAIL results into PASS. A new run gets its own
files and revision. Likewise, publication approval does not automatically close
an open multiple-client role test or manual review.
