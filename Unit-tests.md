# Unit tests — no external dependencies

**Language / Język:** [Polski](https://github.com/Polkiujhy/OPP-cancel-popups/wiki/Testy-jednostkowe) | **English**

In the public repository:

```bash
python3 -m unittest discover -s tests/unit -v
```

Python 3.12+ and a repository checkout suffice. The game, Obs++/GameHeart
dependencies, mpqcli and login are not required. This suite is intended for CI.

## What we check

The 159-test suite covers the generator, library registration, preserving code
when XML indentation is removed, packaging and leaving existing outputs intact.
Other tests cover evidence protocols: bank reads, complete traces, attempt
identity, timers, fragment order and source/artifact hashes.

We also test scenario-preparation tools and the ESC/TAB protocol.
UI operations are mocked in unit tests; no real keystrokes are sent.

## Why we use damaged evidence

A valid protocol example should pass. A test then removes a real field or changes
a tag, owner, icon, event count or time. The validator must reject that evidence.
This protects against falsely passing a functional test based only on `Done=1`
or matching counters.

A synthetic bank is a format example, not a game recording. Even 159/159 passing
tests cannot prove that the native SC2 callback occurs on cancellation.
That needs a separate functional trial.

## Public and local scope

The local implementation package also covered the launcher, editor sessions
and environment settings. The public suite focuses on mod sources and tools
that can run after an ordinary repository clone. The two suites do not need
to have identical test counts.
