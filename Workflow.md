# Workflow

**Language / Język:** [Polski](https://github.com/Polkiujhy/OPP-cancel-popups/wiki/Tryb-pracy) | **English**

We work on concrete behaviour observed in the game. The user defines the expected
result and important product decisions; the agent reproduces the issue, studies
the code, implements a change and collects evidence. We agree on an acceptance
schedule for each task. For the complete-cancellation package, we chose autonomous
work followed by one user review of the whole package.

## 1. Record the report in the repository

We retain the original bug list, scene description and replay with game time.
We separate observations from assumptions: “no alert” is an observation;
“it fails with one Tech Lab” may be a hypothesis. We ask about the cancellation
method, occupied notification rows and other conditions when these affect diagnosis.

A replay retains the historical mod setup. It verifies old behaviour;
we do not replace its cache to make it look like a test of the new fix.

## 2. Reproduce the entire reported scope first

We check separate event paths: ESC, the button, add-on parent/child, active/waiting
queues, repeated processes and different owners. Extending morph coverage required
an inventory of processes before production code changed.

For example, the Tech Lab issue came from cancellation through the parent building,
not the number of add-ons. Attributing the cause to a count without checking events
would have led to fixing the wrong mechanism.

## 3. Agree on a contract and plan

Product decisions are recorded before implementation. This package specified
A/B/A → A×2, B, no age limit for pending groups, add-on labels, morph scope
and counting warp-ins after their power source dies.

We used research → plan → implementation. The 10x tools helped maintain the plan,
criteria and progress; their names alone do not prove execution. Each phase has
an explicit outcome and verification method. Automated criteria are separated
from manual acceptance.

## 4. Implement in small phases

Our Galaxy modules are the source of truth. The generator keeps Triggers and
the library script consistent. New event detection feeds the shared queue;
it does not change the economy, balance or victory rules along the way.

During autonomous work, the agent implements the approved scope and resolves
routine details independently. Changing expected behaviour requires a contract
update. An explicit stop instruction halts further work.

## 5. Check the tools and game

Unit tests check the generator and evidence protocols. Functional tests check
the real dependency and SC2 scenarios. Each significant trial connects sources,
the private map/mod, compilation, banks, logs and a replay. UI layout is inspected
in a real client; reading control text does not replace a rendered image.

The task plan defines the order of phase checks and the final regression suite.
We do not rerun every long trial after documentation-only changes.
New code, mismatched files or errors require appropriate revalidation.

## 6. Preserve results and limitations

A failed historical trial remains FAIL. A new PASS receives a new revision and
its own evidence. Incomplete banks, missing images and missing role tests are
stated explicitly. An exception accepted for one scene does not waive other gates.

## 7. Acceptance and publication are separate steps

The user receives the finished package and specific remaining manual items.
We publish when instructed. Publication itself does not turn open manual
acceptance into PASS. After uploading, we read the server entry and check
the version, author, settings and package contents.

Wiki changes are also prepared for review before publication.
