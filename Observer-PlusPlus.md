# Observer PlusPlus — a separate fixed dependency

**Language / Język:** [Polski](https://github.com/Polkiujhy/OPP-cancel-popups/wiki/ObsPlusPlus) | **English**

Original Observer PlusPlus is by **nice__username / ESLMaps**.
Our overlay uses its features and GameHeart.

## What needed fixing

BattleReport has two statistics slots: 0 and 1. Unit owners have player IDs
1 and 2. When a warp-in was interrupted, neutral killer 16 entered a branch
that passed an owner ID to a function expecting a slot. For owner 2, this
produced an out-of-range index.

The fix converts the owner using `owner-1`, preserves normal combat credit,
applies a consistent Baneling rule before the counters and rejects invalid slots.
The report and its trigger remain enabled. We do not change owners, death
attribution or the native cancellation event.

## Playable mod

**Observer PlusPlus - Popup Fix 1.0** is published in EU, US and KR,
all Public / Unlocked. Current OPP Cancel Popups already references it.
SC2 downloads it when launching the playable mod.

For your own integration, select Popup Fix instead of the original Obs++.
Do not include both library copies at once. The cancellation overlay alone
does not fix the original dependency.

## What is on GitHub

We publish our patcher, the supported-input manifest and short patch snippets.
The full Obs++, its Galaxy/Triggers, graphics and dependency MPQ are not included
in GitHub or the integration ZIP.

The patcher is for authors working with local components. It requires exact
SHA256 hashes, rejects unknown or already patched versions and creates a new
copy. It transforms both Triggers and Galaxy so an editor save preserves
the fix. Valid XML cannot replace native regeneration and compilation.

We verify the fix through real deaths and exact changes in both statistics
slots. Disabling the callback or merely seeing no error message cannot pass
the test.
