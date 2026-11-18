# The tests

bgp4r has 228 test files. They are the best reference there
is: each one builds real messages, or runs real sessions, and says what
must come out. Every page of this guide ends with the tests behind it.
This page says how to run them.

Run them from the folder you cloned.

## Three tiers

| Tier | Needs | Files | Time | Command |
| --- | --- | ---: | --- | --- |
| unit | Ruby | 175 | 28 s | `ruby test/run_unit.rb` |
| functional | a loopback socket | 18 | 68 s | one file at a time |
| lab | GoBGP, FRR, Docker or root | 35 | seconds to minutes a group | `ruby test/run_lab.rb GROUP` |

Measured on 2026-11-18, on an arm64 VM: 4054 unit tests, and 251
functional tests, all passed. The first two tiers need nothing
installed. Reach for a lab test when the question is what another
router makes of it.

```sh
ruby test/run_unit.rb
ruby -I. test/unit/path_attributes/origin_test.rb
for f in test/functional/*_test.rb; do ruby -I. "$f"; done
```

![the unit suite](images/tests-unit.png)

A single file needs `-I.`; `run_unit.rb` sets the load path itself.
Run a file you changed both ways, alone and in the suite: a missing
`require` passes in the suite and fails alone.

With Docker and no Ruby, the `test` stage of the `Dockerfile` runs the
unit suite:

```sh
docker build --target test -t bgp4r-test .
docker run --rm bgp4r-test
```

## By feature

Every test file is tagged with the BGP feature it exercises, in
`test/features.rb`. A feature is the way in when you want one thing:

```sh
ruby test/run_feature.rb                    # every feature, by area
ruby test/run_feature.rb rib                # every tier of one feature
ruby test/run_feature.rb rib --unit         # only the tier that needs nothing
ruby test/run_feature.rb rib --list         # the files, and what each needs
ruby test/run_feature.rb --area families    # every feature of one area
```

![the features, by area](images/tests-features.png)

![one feature, every tier](images/tests-feature-rib.png)

A new test file must be tagged: `test/unit/features_test.rb` fails the
unit suite until it is.

## Lab groups

The lab tests are grouped by what they need, one CI job each:

| Group | Needs | What it measures |
| --- | --- | --- |
| `local` | nothing, and root for two files | the speaker, the topology files, the FIB in a network namespace |
| `compose` | Docker | the Compose topologies of [[Labs]] |
| `gobgp-matrix` | `gobgpd` | [[The fault matrix]] against GoBGP |
| `gobgp-families` | `gobgpd` | each address family and attribute, as GoBGP reads it |
| `gobgp-router` | `gobgpd` | the export side and ADD-PATH, as GoBGP reads them |
| `frr` | FRR's `bgpd` | the same, against FRR |
| `reflector` | both | `bgp4rd` reflecting to an FRR client and a GoBGP client |

```sh
ruby test/run_lab.rb local
sudo ruby -I. test/functional/lab/fib_test.rb
GOBGPD=/path/to/gobgpd GOBGP=/path/to/gobgp ruby test/run_lab.rb gobgp-router
```

![a lab group, against GoBGP 3.23.0](images/tests-lab.png)

`local` took 10 seconds. It omits 21 tests without root:
`fib_test.rb` and `fwd_lab_netns_test.rb` build network namespaces.
Run those two with `sudo`; they took 30 seconds. `gobgp-router` took
290 seconds, and `frr` 152 seconds against FRR 10.5.1, with one test
omitted on purpose: FRR 10 refuses IPv6 unicast without `zebra`.

**Use the GoBGP version the tests were measured on.** CI installs
GoBGP 3.23.0 for these groups, and the tests assert what that version
does. Against GoBGP 4.10.0, `gen_gobgp_test.rb` failed 7 of its tests,
on cases where the two versions answer differently. The fault matrix
knows both versions; the other files know 3.23.0.

**FRR from Ubuntu's packages is confined by AppArmor**, which stops
the tests' `bgpd` from writing its pid file. The test says so, and the
fix is a copy of the binary, since the profile goes by path:

```sh
cp /usr/lib/frr/bgpd ~/frr-test/bgpd
FRR_BGPD=~/frr-test/bgpd ruby test/run_lab.rb frr
```

A feature run takes the lab tier too, whenever the router is found, so
the same variables apply to `run_feature.rb`.

A test whose router is missing is omitted, not failed. Set
`LAB_REQUIRE_GOBGPD=1`, `LAB_REQUIRE_FRR=1` or `LAB_REQUIRE_DOCKER=1`
to make it fail instead; CI does. A run that printed no failures and no
assertions omitted everything.

## When a test fails

`BGP4R_LOG=debug` turns the library's log on, on standard error. A
single file needs `-rtest/log_on` as well:

```sh
BGP4R_LOG=debug ruby test/run_feature.rb evpn 2> evpn.log
BGP4R_LOG=debug ruby -I. -rtest/log_on test/functional/rib_router_test.rb 2> rib.log
```

At `debug` each message is logged decoded and in hex, and a hex line can
be pasted into a test as a fixture. `LAB_LOG_LEVEL=debug` does the same
for the speakers a lab test starts as processes.

## In CI

Each push and pull request runs, on GitHub:

| Job | Runs |
| --- | --- |
| `ruby 3.3`, `3.4`, `4.0` | the unit suite, and 15 of the 18 functional tests |
| `docker ruby 3.3`, `3.4`, `4.0` | the unit suite in the `test` image |
| `lab GROUP` | each lab group, with the router it needs installed |

A draft pull request runs the `ruby` jobs only. bgp4r's `capture`
workflow deploys `bgp4r-lab` and `rr-lab` when a file under
`routescope/labs/` changes.

## More

`docs/running-tests.md` is the full map: every feature and its files,
every environment variable, and the logging flags of each program. It is
generated from `test/features.rb`, so it stays true.

## The tests behind this page

```sh
ruby test/run_feature.rb contracts --list
```

`features_test.rb` and `lab_groups_test.rb` hold the tags and the groups
to the files on disk, and `docs/running-tests.md` to `test/features.rb`.
