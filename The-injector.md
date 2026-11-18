# The injector, `bgp4r-sim`

`bgp4r-sim` holds BGP sessions and sends what it is told, when it is
told: routes by hand, generated feeds, changed attributes, withdrawals,
faults, NOTIFICATIONs, flaps. It keeps no Loc-RIB and checks nothing it
sends. It takes its orders over HTTP, so a scenario, a test or `curl` can
drive it.

## It starts silent

An injector sends nothing until asked, so a test can check that the
router holds nothing, announce, then check again. The one exception is
an `announce` block in its node file: it is sent each time a session
comes up, for a lab that wants a feed from the start.

## Run it

The node file has the keys of `bgp4rd`'s that hold sessions:
`router_id`, `as`, `local_address`, `listen_address`, `port`,
`neighbors`, `log_level`, `state_file`, and `announce`. It adds `api`,
where the HTTP API listens, and `specs`, named feeds a scenario sends by
name. It refuses the keys that build a Loc-RIB, `rib`, `originate`,
`export`, `fib` and `route_reflector_client`, with the reason:

```yaml
router_id: 10.0.0.2
as: 65010
local_address: 127.0.0.2
neighbors:
  - address: 127.0.0.1
    as: 65000
    port: 1179
    connect: true
```

```sh
bgp4r-sim sim.yml -l sim.log &
curl 127.0.0.1:8080/
```

`--api HOST:PORT` moves the HTTP API from 127.0.0.1:8080. `GET /` lists
every path. Below, the sim feeds `r1`, a `bgp4rd` in AS 65000 set up as
in [[Getting started]], and `bgp4r-cli` shows what `r1` received.

## Driving it

Every action is a POST with the header `X-BGP4R: routescope`, which a
page of another site cannot send.

```sh
H='X-BGP4R: routescope'
curl -s -X POST -H "$H" -d '{"prefixes":["192.0.2.0/24","198.51.100.0/24"],"med":50,"as_path":[64512]}' 127.0.0.1:8080/api/announce
curl -s -X POST -H "$H" -d '{"generate":{"start":"11.0.0.0/24","count":1000,"per_update":100}}' 127.0.0.1:8080/api/announce
bgp4r-cli show bgp summary
curl -s -X POST -H "$H" -d '{"prefixes":["192.0.2.0/24"],"med":10}' 127.0.0.1:8080/api/attribute
bgp4r-cli show bgp 192.0.2.0/24
curl -s -X POST -H "$H" -d '{"generate":{"start":"11.0.0.0/24","count":1000,"per_update":100}}' 127.0.0.1:8080/api/withdraw
bgp4r-cli show bgp summary
```

![announce, a generated feed, a changed MED, and the feed withdrawn](images/injector-actions.png)

A generated range is not stored: the withdrawal makes the same prefixes
again. That is what lets it send a million.

## The actions

| Path | Does | Body |
| --- | --- | --- |
| `/api/announce` | send routes | `prefixes` or `generate`, and the attributes: `next_hop`, `as_path`, `med`, `local_pref`, `origin`, `communities`, `extended_communities`, `large_communities`, `path_id`; `peer` for one session. Or a `spec`, below |
| `/api/withdraw` | withdraw them | the same `prefixes`, `generate` or `spec` |
| `/api/attribute` | announce again with changed attributes | `prefixes` and the attributes |
| `/api/fault` | send an UPDATE no RFC allows | `case`, one of 20 named faults, and `prefixes` |
| `/api/replay` | send bytes unchanged | `hex` |
| `/api/notification` | send a NOTIFICATION | `code`, `subcode`, `data` |
| `/api/session/stop`, `/api/session/start` | end a session and keep it down; let it come back | `peer` |
| `/api/session/flap` | drop and restore a session | `peer`, `count`, `interval` |
| `/api/refresh` | send a ROUTE-REFRESH | `peer`, `afi`, `safi`, `subtype` |

What was announced by hand is sent again when a session comes back. A
generated feed is not.

An action it cannot carry out is refused with the reason: an unknown key,
an unknown fault, a peer that is not configured, no session. An unknown
fault lists the ones that exist.

[[Route generation]] has the `spec` key, for every family and for
attributes that change from route to route. [[Protocol testing]] has
the faults.

## What it reports

| Path | Answers |
| --- | --- |
| `GET /api/status` | its sessions, in the shape `bgp4rd`'s `show.status` has |
| `GET /api/peers` | one row per neighbor |
| `GET /api/sent` | what it sent: counts, each feed, and the rate |
| `GET /api/topology` | what it is configured to send |
| `GET /api/events?since=N` | its events, as `bgp4rd` gives them |

```sh
curl -s 127.0.0.1:8080/api/sent
```

![what the injector sent, and how fast](images/injector-sent.png)

## In a lab

routescope drives `bgp4r-sim` through the same HTTP API, from inside its
container. `bgp4r-lab` has two injectors feeding a `bgp4rd`; [[Labs]]
has it.

## The tests behind this page

```sh
ruby test/run_feature.rb injector --list
```

`test/functional/sim_test.rb` drives the API over real sessions and
checks the bytes another speaker receives.
`test/unit/sim/injector_test.rb` shows that nothing is checked on the
way out.
