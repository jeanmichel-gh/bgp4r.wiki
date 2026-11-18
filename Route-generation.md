# Route generation

bgp4r generates routes in bulk, in every address family: a million IPv4
prefixes, an EVPN MAC table, a BGP-LS topology that does not exist. The
routes are built one UPDATE at a time and never held in memory, so the
size is limited by the receiver, not by bgp4r.

A **spec** describes one stream of routes. The same spec works three
ways: in a script, sent to the injector, or from the command line.

## The spec

```json
{
  "family": "unicast",
  "start": "10.0.0.0/24",
  "count": 1000,
  "per_update": 100,
  "group": 50,
  "attributes": {
    "next_hop": "192.0.2.1",
    "as_path": [65010],
    "med": { "cycle": [10, 20, 30] }
  }
}
```

| Key | What it is |
| --- | --- |
| `family` | `unicast`, `multicast`, `labelled`, `vpn`, `vpn_multicast`, `flow_spec`, `flow_spec_vpn`, `evpn`, `rt_constrain`, `mcast_vpn`, `bgp_ls` or `bgp_ls_vpn` |
| `afi` | 1 for IPv4, 2 for IPv6, where the family has both |
| `start`, `count` | where the routes start, and how many |
| `per_update` | the most routes in one UPDATE |
| `attributes` | `origin`, `next_hop`, `as_path`, `med`, `local_pref`, `communities`, `extended_communities`, `large_communities`: a value, or a pattern |
| `group` | keep N routes on one set of attributes |
| `path_id` | a Path Identifier per route, for Add-Path |
| `seed` | required when a pattern is random, so a run can be repeated |

Each family adds its own keys: a label, an RD and VRFs, an EVPN route
type, a BGP-LS topology.
[`docs/route-generation.md`](https://github.com/jeanmichel-gh/bgp4r/blob/master/docs/route-generation.md)
section 6 lists them.

## Attributes that change

A pattern gives the value for each route, from the route's number and the
seed alone. So a withdrawal makes the same routes again, and nothing is
stored.

| Pattern | Gives |
| --- | --- |
| a plain value | the same value every time |
| `{ "cycle": [a, b, c] }` | the list, again and again |
| `{ "step": { "start": 100, "by": 10, "wrap": 200 } }` | add `by` each route, back to `start` at `wrap` |
| `{ "random": { "min": 1, "max": 100 } }` | a value in the range, from the seed |
| `{ "every": { "n": 10, "values": [...] } }` | change the value every n routes |
| `{ "prepend": { "as": 65010, "count": 3, "path": [64512] } }` | an AS_PATH with a prepend |
| `{ "count": { "base": "65000:1", "n": 4 } }` | a community list: `65000:1` to `65000:4` |

**Changing attributes means more UPDATEs.** Routes share an UPDATE only
when their attributes are the same. A MED that changes on every route
sends one route per UPDATE, whatever `per_update` says. `group` holds one
set of attributes for N routes, to trade variety against packing.

## In a script

```ruby
require 'bgp4r'
require 'bgp/gen'

spec = {
  'family' => 'unicast', 'start' => '10.0.0.0/24', 'count' => 1000, 'per_update' => 100,
  'group' => 50,
  'attributes' => { 'next_hop' => '192.0.2.1', 'as_path' => [65010],
                    'med' => { 'cycle' => [10, 20, 30] } },
}
g = BGP::Gen.new(spec)
puts "#{g.total} routes in #{g.updates.count} UPDATEs"
g.expected.each_slice(50).first(4).each { |group| puts group.first.slice('prefix', 'med').inspect }

ls = BGP::Gen.new('family' => 'bgp_ls', 'start' => '10.255.0.1', 'count' => 16,
                  'topology' => 'grid', 'columns' => 4, 'prefixes' => 1,
                  'prefix_start' => '10.10.0.0/24', 'per_update' => 10,
                  'attributes' => { 'next_hop' => '192.0.2.1' })
puts "BGP-LS: a 4x4 grid is #{ls.total} routes in #{ls.updates.count} UPDATEs"

evpn = BGP::Gen.new('family' => 'evpn', 'route_type' => 2, 'start' => '00:00:5e:00:53:00',
                    'count' => 100, 'rd' => '65000:1', 'label' => 100, 'per_update' => 20,
                    'attributes' => { 'next_hop' => '192.0.2.1' })
puts "EVPN: #{evpn.total} MAC routes in #{evpn.updates.count} UPDATEs"
```

![1000 unicast routes, a BGP-LS grid and an EVPN MAC table, generated](images/gen-library.png)

| Method | Gives, one at a time |
| --- | --- |
| `updates` | the UPDATEs, for `Neighbor#send_message` |
| `withdrawals` | the UPDATEs that withdraw the same routes |
| `expected` | each route as a receiver should hold it, to compare with its RIB |
| `total` | how many routes |

## Sent by the injector

The same spec goes to [[The injector]] under `spec`:

```sh
curl -s -X POST -H 'X-BGP4R: routescope' \
  -d '{"spec":{"family":"unicast","start":"10.0.0.0/24","count":1000,"per_update":100,"group":50,"attributes":{"med":{"cycle":[10,20,30]}}}}' \
  127.0.0.1:8080/api/announce
bgp4r-cli show bgp 10.0.0.0/24
bgp4r-cli show bgp 10.0.50.0/24
```

![the spec sent to bgp4rd: the MED changes every 50 routes](images/gen-sim.png)

The injector adds the session's half: its own AS in front of the path,
and its own next hop when the spec gives none. A `specs` block in its
node file names specs, so a scenario sends `{"spec": "NAME"}`.

## Churn

Churn changes routes a spec already announced: some withdrawn, some
announced again with new attributes. It tests a receiver's decision
process and its timers. Add `churn` beside the spec:

```sh
curl -s -X POST -H 'X-BGP4R: routescope' \
  -d '{"spec":{"family":"unicast","start":"10.0.0.0/24","count":1000,"per_update":100,"group":50,"attributes":{"med":{"cycle":[10,20,30]}}},"churn":{"events":200,"routes":10,"withdraw":0.2,"seed":3}}' \
  127.0.0.1:8080/api/announce
```

The answer says, before anything is sent, what the receiver should hold
afterwards: here 200 events, 2 routes withdrawn, 998 held. `BGP::Gen#churn`
does the same in a script.

## From the command line

`bgp4r routegen` dials a router, sends one range, and exits. It needs no
node file. The router must expect it: here `r1` gets one more neighbor,

```yaml
  - address: 127.0.0.4
    as: 65030
```

and then:

```sh
bgp4r routegen --peer 127.0.0.1 --port 1179 --peer-as 65000 --my-as 65030 \
  --local-address 127.0.0.4 --count 5000 --per-update 127 -l routegen.log
```

![5000 prefixes in 40 UPDATEs](images/gen-routegen.png)

`--keep` keeps the session up afterwards, so the router keeps the routes.
`--interact` opens a prompt on the session instead: [[The console]].
`bgp4r routegen FILE` sends the `announce` blocks of a node file.

## The tests behind this page

```sh
ruby test/run_feature.rb gen --list
ruby test/run_feature.rb routegen --list
```

`test/unit/gen_test.rb` checks the generator's properties over random
specs. `test/functional/gen_test.rb` compares a receiver's Adj-RIB-In
with `expected`, and the lab tests do the same with GoBGP and FRR.
