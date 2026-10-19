# Architecture and sources

**Language / Język:** [Polski](https://github.com/Polkiujhy/OPP-cancel-popups/wiki/Architektura) | **English**

In the public repository, edit `source/*.galaxy`. The order of the seven modules
is defined by `tools/galaxy_sources.json`.

| Module | Responsibility |
| --- | --- |
| opp_popup_ui | Three rows, shared queue, grouping, name/icon and timers. |
| opp_events | Cancelled construction, including add-on child/parent correlation. |
| opp_prism | Specific warp-ins, their generations and power sources. |
| opp_units | Active and waiting units/research in production queues. |
| opp_research | Integration with existing GameHeart notifications. |
| opp_morphs | Morph/MorphPlacement attempts and their outcomes. |
| opp_bootstrap | One-time module initialization. |

## Detection and presentation

An adapter determines whether a specific attempt was actually cancelled.
Only then does it send the owner, category, type, name and icon to the UI.
The shared queue groups entries by owner, category and catalog ID.
A new event in an active group refreshes its timer; a pending group keeps
its original queue position. Expiry ends the current count.

Destroying a production building does not mean its entire queue was cancelled.
Warp-in is a special case: losing a power source may trigger a real Construct
Cancel for a specific child. The death of a Prism/Pylon alone is insufficient.
A retained second power field produces zero cancellations.

## Triggers and Galaxy

```bash
python3 tools/generate_mod.py
python3 tools/generate_mod.py --check
```

The generator creates `files/Triggers` and two `LibC0DEC0DE*.galaxy` files.
Triggers contains the complete CustomScript from which the editor can regenerate
Galaxy. We do not manually maintain two different versions of the same library.
The `CGame/TriggerLibs Id="C0DEC0DE"` registration must match the library ID.

Saving in the editor may change formatting. We compare the recovered code and
actual compilation result instead of judging correctness from XML alone.
An XML-indentation test protects against the editor removing leading code characters.

## UI and dependencies

The overlay uses GameHeart but has its own `OPPCancelStack` container and queue.
Its fixed anchors do not depend on the number of worker-loss notifications.
The research adapter preserves ongoing research and GH Denied while avoiding
duplicate cancellation alerts. Recipients remain observers/referees.

Bridges, synthetic row filling and data overrides are for private tests only.
They are not part of the production source set.
