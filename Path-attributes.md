# Path attributes

Each path attribute is a class. `Path_attribute` holds a set of them,
and is what an UPDATE carries. The rules on [[The library]] apply to
every class here.

## Every attribute

| Type | Class | Example | RFC |
| ---: | --- | --- | --- |
| 1 | `Origin` | `Origin.new(:igp)` | 4271 |
| 2 | `As_path` | `As_path.new(65010, 64512)` | 4271 |
| 3 | `Next_hop` | `Next_hop.new('192.0.2.1')` | 4271 |
| 4 | `Multi_exit_disc` | `Multi_exit_disc.new(50)` | 4271 |
| 5 | `Local_pref` | `Local_pref.new(200)` | 4271 |
| 6 | `Atomic_aggregate` | `Atomic_aggregate.new` | 4271 |
| 7 | `Aggregator` | `Aggregator.new('10.0.0.1', 65010)` | 4271 |
| 8 | `Communities` | `Communities.new('65010:1 no_export')` | 1997 |
| 9 | `Originator_id` | `Originator_id.new('10.0.0.9')` | 4456 |
| 10 | `Cluster_list` | `Cluster_list.new('1.1.1.1', '2.2.2.2')` | 4456 |
| 14 | `Mp_reach` | `Mp_reach.new(:afi => 2, :safi => 1, :nexthop => '2001:db8::1', :nlris => ['2001:db8:1::/48'])` | 4760 |
| 15 | `Mp_unreach` | `Mp_unreach.new(:afi => 2, :safi => 1, :nlris => ['2001:db8:1::/48'])` | 4760 |
| 16 | `Extended_communities` | `Extended_communities.new(Route_target.new(65000, 7))` | 4360 |
| 17 | `As4_path` | `As4_path.new(4200000001)` | 6793 |
| 18 | `As4_aggregator` | `As4_aggregator.new('10.0.0.1', 4200000001)` | 6793 |
| 22 | `Pmsi_tunnel` | `Pmsi_tunnel.new(:ingress_replication, '10.0.0.1', :label => 100)` | 6514 |
| 23 | `Tunnel_encap` | `Tunnel_encap.new(Tunnel_encap::Tunnel.new(:vxlan, Tunnel_encap::Egress_endpoint.new('10.0.0.1')))` | 9012 |
| 25 | `Ipv6_extended_communities` | `Ipv6_extended_communities.new(Ipv6_extended_communities::Ipv6_extended_community.new(:route_target, '2001:db8::1', 100))` | 5701 |
| 26 | `Aigp` | `Aigp.new(100)` | 7311 |
| 32 | `Large_communities` | `Large_communities.new('65000:1:1')` | 8092 |
| 35 | `Otc` | `Otc.new(65010)` | 9234 |
| 40 | `Prefix_sid` | `Prefix_sid.new(Prefix_sid::Label_index.new(100))` | 8669 |
| 128 | `Attr_set` | `Attr_set.new(65000, Origin.new(:igp), Local_pref.new(100))` | 6368 |
| any | `Attr::Raw` | `Attr::Raw.new(ATTR::OPTIONAL_TRANSITIVE, 99, "\x01\x02")` | |

Every example in the table, built and encoded:

![every attribute in the table, built and printed](images/attributes-all.png)

## A set of attributes

`Path_attribute` takes attribute objects, or a hash keyed by attribute:

```ruby
require 'bgp4r'
include BGP

pa = Path_attribute.new(
  Origin.new(:igp),
  As_path.new(65010, 64512),
  Next_hop.new('192.0.2.1'),
  Local_pref.new(200),
  Communities.new('65010:1 no_export')
)
p pa.to_hash
p Path_attribute.new(pa.to_hash).to_shex == pa.to_shex

p pa.has?(Local_pref)
puts pa[Local_pref]
pa.replace(Local_pref.new(300))
puts pa[Local_pref]
```

![a Path_attribute: as a hash, and one attribute read and replaced](images/attributes-set.png)

`pa[Class]` reads one attribute, `has?` asks for it, and `<<`,
`replace` and `delete` change the set.

## Values with more than one part

**AS_PATH segments.** A list of numbers is one AS_SEQUENCE. For a set,
or a mix, give segments:

```ruby
As_path.new(As_path::Segment.new(:set, 64512, 64513))   # {64512, 64513}
```

**Communities** take `AS:VALUE` and the well-known names, such as
`no_export`.

**Extended communities** are classes too: `Route_target`,
`Route_origin`, `Color`, `Ospf_domain_id` and others. Put one or more
in `Extended_communities.new`.

## The tests behind this page

One test file per attribute, in `test/unit/path_attributes/`. Each
builds its attribute every way it can be built, and checks the bytes.

```sh
ruby test/run_feature.rb path-attributes --list
ruby test/run_feature.rb communities --list
```
