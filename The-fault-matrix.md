# The fault matrix

`lab/fault_matrix.rb` sends every case of the fault catalog to a router
and scores what it did against RFC 7606. Each case gets a session of its
own, since a reset leaves nothing to reuse:

1. open a session, and send a clean route, to check the router installs
   it;
2. send the faulty UPDATE;
3. see whether the session reset, with which NOTIFICATION, and whether
   the route is in the router's RIB;
4. compare that with the action the catalog expects.

It is in the repository, not in the gem's programs, so run it from the
folder you cloned.

## Run it

Against the GoBGP 4.10.0 of [[Protocol testing]], with the same
`gobgp.toml` and the injector stopped, since the matrix is AS 65001 now:

```sh
ruby -I. lab/fault_matrix.rb --peer 127.0.0.2 --peer-as 65002 \
  --listen 127.0.0.1 --port 1181 --my-as 65001 --dial 1180 \
  --rib-command 'gobgp -u 127.0.0.2 -p 50051 global rib'
```

![the fault matrix against GoBGP 4.10.0](images/fault-matrix.png)

18 cases in 2 minutes 41 seconds. GoBGP agrees on 16. On both tunnel
encapsulation cases it keeps the route, where RFC 9012 section 13 asks
for a treat-as-withdraw. The exit status is 0 only when every row
agrees.

| Option | Does |
| --- | --- |
| `--peer`, `--peer-as` | the router's address and AS |
| `--listen`, `--port`, `--my-as` | where bgp4r listens, and its AS |
| `--dial PORT` | dial the router's own BGP port instead of waiting for it; about twice as fast |
| `--rib-command CMD` | a command that prints the router's RIB |
| `--only NAMES` | some cases, by name, comma separated |
| `--settle SECS` | how long to wait after each fault |
| `--json FILE` | the results as JSON |

The two route reflection cases run only on an internal session. Run the
matrix a second time with `--my-as` equal to `--peer-as`, against an
internal neighbor, to get them.

## Reading the verdicts

| RFC 7606 action | What the router does |
| --- | --- |
| session reset | sends a NOTIFICATION and drops the session |
| treat as withdraw | keeps the session, and not the route |
| attribute discard | keeps the session, and the route without the attribute |

The last two look the same from the session. `--rib-command` is what
tells them apart. Without it, or when the clean route was not
installed, those rows say `session only` and are not scored.

**A verdict can be right for the wrong reason.** An attribute discard
case agrees whenever the route is installed, so a router that never
checked the attribute agrees too. A session reset case agrees on any
reset. `duplicate_mp_reach` carries IPv6 routes: with `ipv6-unicast`
left out of `gobgp.toml`, GoBGP closes the session with no NOTIFICATION,
`reset 0/0`, and the row still says `agrees`. Read the reset column,
and when a result matters, the router's own log.

## What the routers do

`docs/protocol-testing.md` keeps the measured table for GoBGP 4.10.0
and 3.23.0, FRR 10.5.1 and 8.4.4, and BIRD 2.14, with each router's log
for the cases where they differ. In short:

| Router | Agrees on | Where it differs |
| --- | --- | --- |
| GoBGP 4.10.0 | 18 of 20 | keeps the route on both tunnel encapsulation cases |
| GoBGP 3.23.0 | 17 of 20 | the same, and resets on `attr_overrun`, which GoBGP 4 fixed |
| FRR 10.5.1 | 17 of the 18 external cases | keeps the session on `unknown_wellknown`, where RFC 4271 asks for a reset |
| FRR 8.4.4 | 6 of 20 | resets on most treat-as-withdraw cases |

GoBGP's columns are measured again each time the tests below run. The
run above is one of them.

## From a test

```sh
GOBGPD=/path/to/gobgpd GOBGP=/path/to/gobgp \
  ruby -I. test/functional/lab/fault_matrix_native_test.rb
```

It starts a `gobgpd` of its own on loopback, runs the matrix on an
external and an internal session, and checks every row against what that
GoBGP version is known to do. It needs no root and no container, and it
is skipped when `gobgpd` is not installed. Against GoBGP 4.10.0 it took
143 seconds: 9 tests, 51 assertions, all passed.
`fault_matrix_frr_test.rb` does the same with FRR, and
`fault_matrix_test.rb` runs it in containers.

## Beyond faults

The matrix tests bad input. Good input is tested the same way, family by
family: `test/functional/lab/` has 19 files that send each address
family and attribute to GoBGP or FRR and read back what the router
holds, `*_gobgp_test.rb` and `*_frr_test.rb`. [[The tests]] has them.

## The tests behind this page

```sh
ruby test/run_feature.rb validation --list
```
