# L3VPN PE

`bgp4rd` can be a PE of a BGP/MPLS IP VPN (RFC 4364, and RFC 4659 for
IPv6). It keeps one VRF per customer, sends each VRF's routes to the
other PEs as VPN routes with a label, imports theirs by Route Target,
and installs them in the VRF's kernel table so packets cross the core
with two labels.

The IGP and the core's labels are not `bgp4rd`'s job. In the lab below,
isis4r runs IS-IS with SR-MPLS beside it, in the same network namespace.

## The configuration

This is `pe1` in `l3vpn-lab`:

```yaml
router_id: 10.255.0.1
as: 65000
local_address: 10.255.0.1
neighbors:
  - { address: 10.255.0.3, as: 65000, description: pe2, hold_time: 30, connect: true,
      capabilities: [as4_byte, route_refresh, mbgp_ipv4_mpls_vpn_unicast, mbgp_ipv6_mpls_vpn_unicast] }
  - { address: 192.168.1.2, as: 65101, description: ce1a, hold_time: 30, vrf: A,
      as_override: true, soo: "65000:11" }
vrfs:
  - { name: A, table: 100, rd: "65000:1", import: ["65000:100"], export: ["65000:100"] }
  - { name: B, table: 200, rd: "65000:2", import: ["65000:200"], export: ["65000:200"] }
l3vpn:
  labels: { start: 24000, size: 1000 }
```

| Key | What it does |
| --- | --- |
| `vrfs` | one entry per VRF: its kernel device `name` and `table`, its `rd`, and its `import` and `export` Route Targets. `prefixes` adds routes beside the VRF's connected ones |
| a neighbor's `vrf` | the session runs inside that VRF: a CE |
| `as_override` | replace the CE's AS by ours in what we send it, so sites that share one AS accept each other's routes |
| `soo` | the Site of Origin, added to the CE's routes |
| `l3vpn.labels` | the block VPN labels come from, one per VRF |
| `l3vpn.transport` | `mpls`, the default: push the IGP's label to the next hop under the VPN label. Or GRE, with `tunnels` |

The kernel VRF devices must exist. The lab's start command makes them.

## The lab

`l3vpn-lab` is in bgp4r's `routescope/labs/`. `pe1` is isis4r and
`bgp4rd`. The other PE, `pe2`, is FRR, so the lab is also an interop
check. The core has two paths, through `p1` (isis4r) and `p2` (FRR).
VRFs A and B use the same customer addresses, kept apart by their RDs
and Route Targets.

```
  ce1a, ce1b --- pe1 --- p1 --- pe2 --- ce2a, ce2b
                    \           /
                     --- p2 ---
```

Run it from routescope's Labs panel, or on the lab VM:

```sh
routescope-labs install bgp4r/l3vpn-lab
```

## What it shows

```sh
docker exec clab-l3vpn-lab-pe1-bgp bgp4r-cli show vrf
docker exec clab-l3vpn-lab-pe1-bgp bgp4r-cli show vrf A
docker exec clab-l3vpn-lab-ce1a bgp4r-cli show bgp
docker exec clab-l3vpn-lab-ce1a ping -c 2 -I 172.16.1.1 172.16.2.1
```

![pe1's VRFs, VRF A with the labels it pushes, ce1a's routes, and a ping across the VPN](images/l3vpn-lab.png)

- **Push** is what goes on a packet into the core: 17003 is `pe2`'s
  segment in `p1`'s label block, and 18 is the VPN label `pe2` gave.
- `ce1a` learns the other site, 172.16.2.0/24, with AS path
  `65000 65000`: each PE put its own AS in place of the CE's.
- The ping from one site's loopback to the other crosses the core.

`show.vpn` lists every VPN route, sent and received, with its RD,
labels and Route Targets. `show.vpn_labels` lists the label of each
VRF and whether it is in the kernel.

routescope's BGP routes view puts the CEs side by side: each site's routes, as
both CEs see them.

![routescope: the routes of l3vpn-lab, per CE](images/l3vpn-routescope.png)

The lab's `scenarios/gate.yml` checks the pings, the labels on the wire,
and a failover: when the `p1` to `pe2` link fails, `pe1`'s routes move to
`p2`, and back when it returns.

## The tests behind this page

```sh
ruby test/run_feature.rb vrfs --list
ruby test/run_feature.rb vpn-table --list
```

`test/functional/vpn_daemon_test.rb` runs a `bgp4rd` on loopback, fed VPN-IPv4
routes by a library `Neighbor`.
[`docs/design/l3vpn-pe.md`](https://github.com/jeanmichel-gh/bgp4r/blob/master/docs/design/l3vpn-pe.md)
is the design.
