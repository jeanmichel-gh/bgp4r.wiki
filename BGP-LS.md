# BGP-LS

BGP-LS carries an IGP's link-state database in BGP (RFC 9552), so a box
outside the IGP, a collector or a controller, sees the whole topology.
Each node, each link and each prefix becomes a BGP-LS route.

`bgp4rd` plays both parts:

- **a Producer** reads its router's LSDB, from isis4r's `isisd` or
  ospfv2's `ospfd`, and sends it as BGP-LS routes. When the IGP changes,
  it sends the new routes and withdraws the old ones.
- **a collector** keeps the BGP-LS routes it receives, in a table of its
  own, and shows them.

## The Producer

The Producer runs in the IGP router's network namespace, and reads its
daemon through the daemon's socket. This is `p1` in `bgp-ls-mini`:

```yaml
router_id: 10.255.0.1
as: 65000
socket: /run/bgp4r/bgp4rd.sock
neighbors:
  - address: 10.2.0.2
    as: 65100
    connect: true
    hold_time: 30
    description: col
    capabilities: [as4_byte, route_refresh, { mbgp: [16388, 71] }]
link_state:
  isisd: /run/isis4r/isisd.sock
  levels: [1]
  identifier: 0
  peers: [10.2.0.2]
```

| Key | What it does |
| --- | --- |
| `isisd`, `levels` | read isis4r's LSDB at these levels; Level 1 by default |
| `ospfd`, `areas`, `external` | or read ospfv2's LSDB: these areas, and AS externals too |
| `identifier` | the Instance-ID, which tells two IGP domains apart at one collector |
| `peers` | who gets the BGP-LS routes |
| `unreachable` | `withdraw`, the default: a node SPF cannot reach is withdrawn. Or `keep` |

The session needs the BGP-LS family, AFI 16388 and SAFI 71, on both
sides: `{ mbgp: [16388, 71] }`.

## The collector

A collector needs no `link_state` block: a session that agreed on
16388/71 is enough. This is `col`:

```yaml
router_id: 10.255.0.10
as: 65100
socket: /run/bgp4r/bgp4rd.sock
neighbors:
  - address: 10.2.0.1
    as: 65000
    connect: false
    hold_time: 30
    description: p1
    capabilities: [as4_byte, route_refresh, { mbgp: [16388, 71] }]
```

## The lab

`bgp-ls-mini` is in routescope's `routescope/labs/`. `r1` and `r2` run
isis4r at Level 1 over one link. `p1`, the Producer, shares `r1`'s
network namespace and sends to `col`. Everything in it is our own code.
The whole BGP-LS table is six routes.

```
  r2 ---- r1 + p1 ---- col
  isis4r  isis4r       bgp4rd collector
          bgp4rd Producer
```

```sh
docker exec clab-bgp-ls-mini-col bgp4r-cli -c 'show bgp summary'
docker exec clab-bgp-ls-mini-col bgp4r-cli -c 'show link-state'
```

![col: the session to p1, and the six BGP-LS routes](images/bgpls-collector.png)

Two nodes, a link each way, and each router's loopback as a prefix.
`p1` shows the same six routes under peer `-`: what it sends.

**When the IGP changes, BGP-LS follows.** Take the link down:

```sh
docker exec clab-bgp-ls-mini-r1 ip link set eth1 down
docker exec clab-bgp-ls-mini-col bgp4r-cli -c 'show link-state'
```

![after the link goes down: r2 and both links withdrawn](images/bgpls-down.png)

`r2` is unreachable, so `p1` withdraws its node and prefix, and both
links (RFC 9552 section 5.9). `ip link set eth1 up` brings all six back.

routescope reads the collector's table, with the router names in place
of the system IDs:

![routescope: col's BGP-LS table](images/bgpls-routescope.png)

`bgp-ls-ospf` does the same with an OSPF domain beside the IS-IS one:
two Producers send to one collector, with Instance-IDs 0 and 1.

## Read more

| Document | What it covers |
| --- | --- |
| [`docs/bgp-ls-howto.md`](https://github.com/jeanmichel-gh/bgp4r/blob/master/docs/bgp-ls-howto.md) | questions and answers: how the Producer reads the LSDB, which routes one LSP makes, what a change sends |
| [`docs/bgp-ls.md`](https://github.com/jeanmichel-gh/bgp4r/blob/master/docs/bgp-ls.md) | the encoding: every NLRI and attribute TLV |

## The tests behind this page

```sh
ruby test/run_feature.rb bgp-ls --list
```

`test/functional/link_state_daemon_test.rb` and
`link_state_ospf_daemon_test.rb` run a Producer over a fake `isisd` and
a fake `ospfd`, on loopback.
