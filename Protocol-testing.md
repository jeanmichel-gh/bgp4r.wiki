# Protocol testing

A router is a poor test peer: it checks and tidies what it sends, so it
cannot send a bad message on purpose. bgp4r sends exactly what it is
told, good or bad, on a session that is otherwise normal. So it can test
how a router handles both.

Two catalogs name what it sends. **Specimens** are valid: one for each
path attribute and each address family. **Faults** are invalid: one for
each malformed case RFC 7606 and its neighbours name, with the action a
receiver should take. The two have the same shape, so a reader who knows
one knows the other.

[`docs/protocol-testing.md`](https://github.com/jeanmichel-gh/bgp4r/blob/master/docs/protocol-testing.md)
is the full account. This page is the short one.

## Specimens

```ruby
require 'bgp4r'
include BGP

puts "#{Specimen.names.size} specimens, #{Fault.names.size} faults"
puts Specimen.update(:large_communities, :my_as => 65001, :next_hop => '10.0.0.1',
                     :prefixes => ['203.0.113.0/24'])
```

There are 34: 22 path attributes and 12 address families, from `:origin`
to `:attr_set` and from `:unicast` to `:flow_spec_vpn`. `Specimen.build`
gives the attribute, `Specimen.wire` its octets, and `Specimen.update` a
whole UPDATE with the ORIGIN, AS_PATH and NEXT_HOP it needs. Every one
was built, encoded, read back byte for byte and found clean. They are
examples, not a rule: nothing in the library checks against them.

## The faults

`BGP::Fault::CATALOG` has 20 cases. Each names the RFC 7606 action, the
UPDATE error subcode a NOTIFICATION would carry, and the section that
makes it malformed:

| Case | What is wrong | Action | Subcode | RFC |
| --- | --- | --- | --- | --- |
| `origin_length` | ORIGIN length not 1 | treat as withdraw | 5 | 7606 7.1 |
| `origin_value` | ORIGIN value undefined | treat as withdraw | 6 | 7606 7.1 |
| `origin_flags` | ORIGIN flags conflict | treat as withdraw | 4 | 7606 3 (c) |
| `next_hop_length` | NEXT_HOP length not 4 | treat as withdraw | 5 | 7606 7.3 |
| `med_length` | MULTI_EXIT_DISC length not 4 | treat as withdraw | 5 | 7606 7.4 |
| `as_path_segment` | AS_PATH segment overruns | treat as withdraw | 11 | 7606 7.2 |
| `atomic_length` | ATOMIC_AGGREGATE length not 0 | attribute discard | 5 | 7606 7.6 |
| `aggregator_length` | AGGREGATOR length wrong | attribute discard | 5 | 7606 7.7 |
| `community_length` | COMMUNITIES length not a multiple of 4 | treat as withdraw | 5 | 7606 7.8 |
| `originator_id_length` | ORIGINATOR_ID length not 4, internal session | treat as withdraw | 5 | 7606 7.9 |
| `cluster_list_length` | CLUSTER_LIST length not a multiple of 4, internal session | treat as withdraw | 5 | 7606 7.10 |
| `unknown_wellknown` | unrecognized well-known type | session reset | 2 | 4271 6.3 |
| `attr_overrun` | length past the attribute list | treat as withdraw | 1 | 7606 4 |
| `duplicate_attr` | attribute sent twice | attribute discard | 1 | 7606 3 (g) |
| `duplicate_mp_reach` | MP_REACH_NLRI sent twice | session reset | 1 | 7606 3 (g) |
| `prefix_sid_tlv` | Prefix-SID TLV overruns | attribute discard | 5 | 8669 6 |
| `prefix_sid_label_index` | Label-Index TLV length not 7 | attribute discard | 5 | 8669 3.1 |
| `pmsi_length` | PMSI_TUNNEL shorter than 5 | treat as withdraw | 5 | 6514 5 |
| `tunnel_encap_tlv` | tunnel TLV overruns | treat as withdraw | 5 | 9012 13 |
| `tunnel_encap_sub_tlv` | sub-TLV overruns its TLV | treat as withdraw | 5 | 9012 13 |

`Fault.build(:med_length)` gives the faulty attribute,
`Fault.wire(:med_length)` its octets, and `Fault.update` a whole UPDATE
around it, ready for `Neighbor#send_message`:

```ruby
u = Fault.update(:med_length, :my_as => 65001, :next_hop => '10.0.0.1',
                 :prefixes => ['203.0.113.0/24'])
```

The two route reflection cases hold only on an internal session, and the
catalog marks them so.

## A fault of your own

The catalog is built from helpers you can use on any attribute. None of
them checks anything:

| Helper | Gives |
| --- | --- |
| `Fault.truncate(attr, n)` | the value cut to n octets |
| `Fault.pad(attr, n)` | n octets too many |
| `Fault.length(attr, len)` | a length field that lies; the value is unchanged |
| `Fault.flags(attr, flags)` | other flags |
| `Fault.retype(attr, type)` | another type code |
| `Fault.value(attr, bytes)` | any value octets |
| `Fault.duplicate(attr)` | the attribute twice in one list |

Each attribute also takes `flags:`, `type:` and `length:` when built,
and `Attr::Raw` carries any flags, type and value at all.
[[Path attributes]] has both.

## Reading what comes back

bgp4r checks what it receives against RFC 7606, and a policy says what
it does then. Building and encoding are never checked.

| Policy | Does |
| --- | --- |
| `:lenient` | the default: decode, and list each problem in `errors` |
| `:strict` | raise `Malformed_attribute` |
| `:raw` | decode the headers only, so `encode` gives back the octets received |

```ruby
require 'bgp4r'
include BGP

wire = Path_attribute.new(Fault.build(:origin_flags), As_path.new(65001),
                          Next_hop.new('10.0.0.1')).encode

pa = Path_attribute.new(wire.dup)
puts pa.action
f = pa.errors.first
puts f.type, f.subcode, f.reason
puts f.notification

begin
  Path_attribute.new(wire.dup, :policy => :strict)
rescue Malformed_attribute => e
  puts "strict: #{e.action}, subcode #{e.subcode}"
end

puts Path_attribute.new(wire.dup, :policy => :raw).encode == wire
```

![a faulty attribute list read three ways](images/fault-read.png)

`Path_attribute.new` consumes the string it reads, hence `wire.dup`.
Each finding gives the NOTIFICATION to send. A `Neighbor` takes the
policy for its session with `:policy`.

## Sending one to a router

The injector sends any fault by name, on a session that is up. Here it
feeds GoBGP 4.10.0, run on loopback from its release binary:

```toml
# gobgp.toml
[global.config]
  as = 65002
  router-id = "10.0.0.2"
  local-address-list = ["127.0.0.2"]
  port = 1180

[[neighbors]]
  [neighbors.config]
    neighbor-address = "127.0.0.1"
    peer-as = 65001
  [neighbors.transport.config]
    local-address = "127.0.0.2"
    remote-port = 1181
  [[neighbors.afi-safis]]
    [neighbors.afi-safis.config]
      afi-safi-name = "ipv4-unicast"
  [[neighbors.afi-safis]]
    [neighbors.afi-safis.config]
      afi-safi-name = "ipv6-unicast"
```

```yaml
# sim.yml
router_id: 10.0.0.1
as: 65001
local_address: 127.0.0.1
neighbors:
  - address: 127.0.0.2
    as: 65002
    port: 1180
    connect: true
```

```sh
gobgpd -f gobgp.toml --api-hosts 127.0.0.2:50051 &
bgp4r-sim sim.yml -l sim.log &
```

One good route, then three faults, one of each action:

```sh
H='X-BGP4R: routescope'
curl -s -X POST -H "$H" -d '{"prefixes":["203.0.113.0/24"]}' 127.0.0.1:8080/api/announce
curl -s -X POST -H "$H" -d '{"case":"origin_value","prefixes":["198.51.100.0/24"]}' 127.0.0.1:8080/api/fault
curl -s -X POST -H "$H" -d '{"case":"atomic_length","prefixes":["192.0.2.0/24"]}' 127.0.0.1:8080/api/fault
gobgp -u 127.0.0.2 -p 50051 global rib
curl -s -X POST -H "$H" -d '{"case":"unknown_wellknown","prefixes":["192.0.2.128/25"]}' 127.0.0.1:8080/api/fault
curl -s 127.0.0.1:8080/api/events | jq -r '.events[] | select(.kind != "session") | .message'
```

![three faults sent to GoBGP: one route dropped, one kept, and a reset](images/fault-gobgp.png)

GoBGP does what RFC 7606 asks for all three:

| Fault | Action | What GoBGP did |
| --- | --- | --- |
| `origin_value` | treat as withdraw | kept the session; 198.51.100.0/24 is not in its RIB |
| `atomic_length` | attribute discard | kept the session; 192.0.2.0/24 is in its RIB without the attribute |
| `unknown_wellknown` | session reset | sent a NOTIFICATION, 3/2; the injector logged it |

The session comes back by itself, and the injector sends what it
announced by hand again.

A treat-as-withdraw and an attribute discard both keep the session, so
only the router's RIB tells them apart. [[The fault matrix]] does this
for every case.

## Specimens and replays

A specimen goes out the same way, under `announce`:

```sh
curl -s -X POST -H "$H" -d '{"specimen":"large_communities","prefixes":["192.0.2.0/26"]}' 127.0.0.1:8080/api/announce
```

`/api/replay` sends octets exactly as given: a capture, or a message
built in a script. Nothing is parsed or checked, not even the marker.

```sh
HEX=$(ruby -rbgp4r -e 'include BGP
  u = Update.new(Path_attribute.new(Origin.new(0), As_path.new(65001),
                   Next_hop.new("127.0.0.1"), Communities.new("65001:7")),
                 Nlri.new("192.0.2.64/26"))
  puts u.encode4.unpack1("H*")')
curl -s -X POST -H "$H" -d "{\"hex\":\"$HEX\"}" 127.0.0.1:8080/api/replay
gobgp -u 127.0.0.2 -p 50051 global rib 192.0.2.64/26
```

`encode4` encodes AS numbers in 4 octets, as the session negotiated.
Plain `encode` gives 2-octet AS numbers, and GoBGP drops that route: a
replay is sent as built, wrong or not.

[[The console]] has the same verbs: `fault :origin_value, '10.3.0.0/24'`,
`specimen`, `replay`.

## The tests behind this page

```sh
ruby test/run_feature.rb fault --list
ruby test/run_feature.rb validation --list
```

`test/unit/fault_test.rb` builds every case and reads it back.
`test/unit/specimen_test.rb` checks every specimen round trips clean,
and pairs each fault with the specimen for the same attribute.
`test/unit/path_attributes/validation_test.rb` covers the three
policies.
