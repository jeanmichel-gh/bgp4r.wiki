# Route reflection

Inside one AS, a router does not pass a route learned from one internal
peer to another. So every internal router must peer with every other. A
route reflector removes that need: it passes routes between its clients
(RFC 4456). `bgp4rd` can be one.

## Make a reflector

Mark each client with `route_reflector_client: true`. That turns
reflection on by itself, as IOS's `neighbor X route-reflector-client`
does. No `export` block is needed.

## A reflector and two clients on one machine

`rr` reflects for `c1` and `c2`, all three in AS 65000. `bgp4r-sim`, in
AS 65010, sends one route to `c1`. `c1` passes it to `rr`, and `rr`
reflects it to `c2`.

`rr.yml`:

```yaml
router_id: 10.0.0.1
as: 65000
local_address: 127.0.0.1
port: 1179
neighbors:
  - address: 127.0.0.11
    as: 65000
    route_reflector_client: true
    description: c1
  - address: 127.0.0.12
    as: 65000
    route_reflector_client: true
    description: c2
```

`c1.yml`, which has `export` so that it passes the external route on:

```yaml
router_id: 10.0.0.11
as: 65000
local_address: 127.0.0.11
port: 1181
neighbors:
  - address: 127.0.0.1
    as: 65000
    port: 1179
    connect: true
    description: rr
  - address: 127.0.0.2
    as: 65010
    description: sim
export: {}
```

`c2.yml`:

```yaml
router_id: 10.0.0.12
as: 65000
local_address: 127.0.0.12
port: 1182
neighbors:
  - address: 127.0.0.1
    as: 65000
    port: 1179
    connect: true
    description: rr
```

`sim.yml`:

```yaml
router_id: 10.0.0.2
as: 65010
local_address: 127.0.0.2
neighbors:
  - address: 127.0.0.11
    as: 65000
    port: 1181
    connect: true
announce:
  - prefixes: [203.0.113.0/24]
    as_path: [64512]
```

```sh
bgp4rd -f rr.yml -s /tmp/rr.sock -l rr.log &
bgp4rd -f c1.yml -s /tmp/c1.sock -l c1.log &
bgp4rd -f c2.yml -s /tmp/c2.sock -l c2.log &
bgp4r-sim sim.yml -l sim.log &
bgp4r-cli -s /tmp/rr.sock show bgp summary
bgp4r-cli -s /tmp/c2.sock show bgp
bgp4r-cli -s /tmp/c2.sock show.rib prefix=203.0.113.0/24 --pretty
```

![the reflector's sessions, and the reflected route on c2 with its ORIGINATOR_ID and CLUSTER_LIST](images/rr-loopback.png)

`c2` has the route from `rr`, with its next hop unchanged. The reflector
added two attributes: ORIGINATOR_ID, the router that sent it into the
AS (`c1`), and CLUSTER_LIST, the reflectors it passed through (`rr`).
`rr` did not send the route back to `c1`.

## What the reflector does

| A route from | goes to |
| --- | --- |
| a client | every client but the one that sent it, and every non-client |
| a non-client internal peer | every client |
| an external peer | every internal peer, client or not |

It drops a route whose CLUSTER_LIST holds its own cluster ID, or whose
ORIGINATOR_ID is its own router ID. Both are loops. Among paths that tie
on everything else, the shorter CLUSTER_LIST wins.

## The keys

| Key | Where | What it does |
| --- | --- | --- |
| `route_reflector_client: true` | a neighbor | makes it a client, and turns reflection on |
| `cluster_id` | `export` | the cluster ID; the router ID by default |
| `route_reflector: true` | `export` | reflect, with `clients` naming the clients |

`show.status` answers `route_reflector` and `cluster_id`, and
`show.peers` marks each client.

## The lab

`rr-lab` runs a `bgp4rd` reflector with clients from four
implementations: FRR, BIRD, GoBGP, a second `bgp4rd` and an injector.
Nine scenarios check every row of the table above, and the loop checks.
It is the interop check for this page.
[[Labs]] has how to run it.

## The tests behind this page

```sh
ruby test/run_feature.rb export --list
```

`test/functional/lab/reflector_test.rb` runs the reflector against
FRR and GoBGP. `test/unit/rib/export_test.rb` holds the rules in the
table.
