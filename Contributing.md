# Contributing

How the repository is laid out, the rules a change follows, and how a
pull request gets in. `CLAUDE.md` at the top of the repository has every
rule in full, with the reason for each; it is written for AI agents and
holds for everyone.

## The layout

| Path | Holds |
| --- | --- |
| `bgp4r.rb` | the entry point; requires the library |
| `bgp/messages/` | OPEN, UPDATE, NOTIFICATION, KEEPALIVE, ROUTE-REFRESH |
| `bgp/path_attributes/` | each path attribute, and `validation.rb`, the receive-side checks |
| `bgp/nlris/` | each address family's NLRI |
| `bgp/optional_parameters/` | the OPEN capabilities |
| `bgp/orfs/` | outbound route filters |
| `bgp/neighbor/` | `Neighbor`, one BGP session |
| `bgp/rib/` | Adj-RIB-In, the decision process, Loc-RIB, export, FIB, VRFs |
| `bgp/daemon/` | `bgp4rd`: speaker, Control API, configuration, `bgp4r-cli` |
| `bgp/sim/` | `bgp4r-sim`, `routegen` and the console |
| `bgp/gen/` | route generation in every family |
| `bgp/capture/` | `bgp4r capture` |
| `bgp/fault.rb`, `bgp/specimen.rb` | malformed UPDATEs, and one valid sample of each attribute and family |
| `exe/` | the four programs |
| `test/` | `unit/`, `functional/`, `functional/lab/`, and the runners |
| `lab/` | `speaker.rb`, the Compose topologies, the fault matrix |
| `routescope/labs/` | the labs for the routescope console |
| `docs/` | one document per feature; `docs/design/` for the larger ones |
| `examples/` | scripts and node files to start from |

## The rules a change follows

**Building is never validated.** bgp4r exists to put on the wire what
no RFC allows, so a router can be watched handling it. Never add a
check to a constructor, to `encode` or to `to_hash` that refuses a
value that is merely wrong. Checks live in one place,
`bgp/path_attributes/validation.rb`, and run only on what was received.

**Every class is built three ways**: from field values, from a hash, and
from its wire bytes. `encode` returns the bytes, and what parsing cannot
read is kept and written back, so a message goes back out byte for
byte.

**Tests check round trips**: build, encode, parse back, compare. One
test file per source file, with the same name and `_test.rb`. A new
behaviour needs a test; a fix needs a test that failed before it.

**A new test file is tagged** with its feature in `test/features.rb`,
and `docs/running-tests.md` is regenerated. The unit suite fails until
both are done:

```sh
ruby test/features_doc.rb > docs/running-tests.md
```

![the guard, before and after tagging a new test file](images/contributing-guard.png)

**No runtime gem.** The library needs only Ruby and `logger`, which
ships with it.

**Strings are not mutated.** CI runs the unit suite a second time with
frozen string literals:

```sh
ruby --enable-frozen-string-literal test/run_unit.rb
```

**Cite the RFC section** in a comment where code builds or reads wire
format.

Two-space indent, and the copyright header of the other files at the top
of a new one.

## A pull request

1. Work on a branch. `master` is protected: it takes pull requests
   only, and the `ruby 3.3`, `ruby 3.4` and `ruby 4.0` jobs must pass
   before one merges.
2. One topic per pull request, and a small diff. Do not open one on
   another pull request's branch: when that one merges, GitHub closes
   yours.
3. Run the full unit suite first, as in [[The tests]]. CI runs it
   again, with the functional tests and the lab groups.
4. Do not delete or weaken a test to make a change pass.
5. If you find a bug you are not fixing, say so in the description.
6. A plan that spans more than one session goes in `CLAUDE.md`, under
   "Where the work is going", before the work starts. Keep `CLAUDE.md`
   true in the pull request that makes it false.

## Reporting a bug

Open an issue on GitHub. The best report is a test: a few lines that
build the message, or run the session, and show what comes out. A pcap
file read with `bgp4r capture` is the next best thing.

## The license

`LICENSE.txt` says how bgp4r may be used and changed: under the GPL, in
`COPYING`, or under the conditions `LICENSE.txt` lists.

## The tests behind this page

```sh
ruby test/run_feature.rb contracts --list
```

`features_test.rb` and `lab_groups_test.rb` are the guards above;
`to_hash_round_trip_test.rb` holds every class to the hash round trip.
