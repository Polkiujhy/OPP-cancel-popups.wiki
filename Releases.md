# Releases

**Language / Język:** [Polski](https://github.com/Polkiujhy/OPP-cancel-popups/wiki/Wydania) | **English**

Battle.net provides the playable mod and its dependencies. GitHub provides
our sources, tools and integration package for mod authors. The integration ZIP
is not a standalone document to launch in the game.

## Before publication

We check the approved scope, required test results and explicit limitations.
We prepare a separate release copy with production code, real public dependencies
and the correct description. Private bridges, probes, data overrides and debug
settings are excluded.

Battle.net identifiers are read from the editor. DocumentInfo and DocumentHeader
must reference the same dependencies. After a native save, we compare the code
with the candidate and compile the full context.

## Battle.net

When publication is requested, we upload to available regions. Identical code
does not necessarily receive the same regional version number.

| Region | Overlay after the 2026-10-19 release | Popup Fix |
| --- | --- | --- |
| EU | 1.4 | 1.0 |
| US | 1.1 | 1.0 |
| KR / Asia | 1.1 | 1.0 |

After uploading, we check Complete 100%, then Manage Published: name, version,
author, Public and Locked: No. Starting an upload or seeing a green Ready to
publish screen does not mean publication is complete.

For this release, CN remains unavailable without a suitable account.
A separate private testing line is not a public update and keeps its own settings.

## GitHub

We work in a separate checkout of the public repository. The export uses an
explicit set of our files; it excludes the full local SC2 environment, accounts,
caches and third-party assets. We check the generator after extraction,
checksums and package/source consistency.

We create a commit, tag and final change description. After publication, we verify
that main/tag reference the correct commit, the release has the intended status
and the downloaded attachment is byte-identical to the prepared ZIP.

Historical ZIPs and tags are not routinely overwritten. Adding tests to main
does not automatically change an existing release package or Battle.net mod code.

The wiki lives in this repository's Wiki tab. Documentation updates are published
separately from mod code releases.
