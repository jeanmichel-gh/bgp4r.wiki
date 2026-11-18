# NLRI and address families

NLRI is the list of routes an UPDATE announces or withdraws. Each
address family, an AFI and a SAFI, has its own NLRI format, and bgp4r
has a class for each. The rules on [[The library]] apply to every class
here.

## Where the routes go

IPv4 unicast routes go in the UPDATE's own NLRI and Withdrawn fields:

```ruby
pa = Path_attribute.new(Origin.new(:igp), As_path.new(65010), Next_hop.new('192.0.2.1'))
Update.new(pa, Nlri.new('198.51.100.0/24'))      # announce
Update.new(Withdrawn.new('198.51.100.0/24'))     # withdraw
```

Every other family goes in the `MP_REACH_NLRI` attribute to announce,
and `MP_UNREACH_NLRI` to withdraw ([[Path attributes]]).

## Every family

| Family | AFI | SAFI | Class | RFC |
| --- | ---: | ---: | --- | --- |
| IPv4 and IPv6 unicast | 1, 2 | 1 | `Prefix` | 4271, 4760 |
| IPv4 and IPv6 multicast | 1, 2 | 2 | `Prefix` | 4760 |
| Labeled unicast | 1, 2 | 4 | `Labeled` | 8277 |
| VPN-IPv4 and VPN-IPv6 | 1, 2 | 128 | `Labeled` around a `Vpn` | 4364, 4659 |
| MCAST-VPN | 1, 2 | 5 | `Mcast_vpn` | 6514 |
| RT-Constrain | 1 | 132 | `Rt_constrain` | 4684 |
| Flow Spec | 1, 2 | 133, 134 | `Flow_spec` | 8955, 8956 |
| EVPN | 25 | 70 | `Evpn` | 7432 |
| BGP-LS | 16388 | 71, 72 | `Link_state` | 9552 |
| NSAP | 3 | 1 | `Nsap` | 4760 |

## One route of each

```ruby
require 'bgp4r'
include BGP

routes = [
  Prefix.new('2001:db8:1::/48'),
  Labeled.new(Prefix.new('10.1.0.0/16'), 100),
  Labeled.new(Vpn.new('10.1.0.0/16', Rd.new(65000, 1)), 100),
  Rt_constrain.new(65000, [65000, 100]),
  Evpn.new(Evpn::Inclusive_multicast.new([65000, 1], 100, '10.0.0.1')),
  Flow_spec.new(:destination_prefix => '192.0.2.0/24', :port => [[:eq, 25]]),
  Mcast_vpn.new(Mcast_vpn::Intra_as_i_pmsi.new([65000, 1], '10.0.0.1')),
  Link_state.new(Link_state::Node.new(:node => {
    :protocol_id => 2, :identifier => 0,
    :tlvs => [{ :local_node_descriptors => [{ :igp_router_id => '1921.6800.1001' }] }] })),
]
routes.each do |r|
  puts "#{r.class.name.sub('BGP::', '').ljust(13)} #{r.to_s.split("\n").map(&:strip).join(' ')}"
end
```

![one route of each family](images/nlri-each.png)

A Route Distinguisher is `Rd.new(asn, number)` or
`Rd.new('10.0.0.1', number)`. An EVPN, MCAST-VPN or BGP-LS route is a
route type wrapped in its family class, as above.

## In MP_REACH_NLRI

Give `Mp_reach` the AFI, the SAFI, the next hop and the routes. Most
families take the route objects:

```ruby
require 'bgp4r'
include BGP

evpn = Mp_reach.new(:afi => 25, :safi => 70, :nexthop => '10.0.0.1',
  :nlris => [Evpn.new(Evpn::Inclusive_multicast.new([65000, 1], 100, '10.0.0.1'))])

flow = Mp_reach.new(:afi => 1, :safi => 133,
  :nlris => [Flow_spec.new(:destination_prefix => '192.0.2.0/24', :port => [[:eq, 25]])])

puts evpn
puts flow
```

![EVPN and Flow Spec routes in MP_REACH_NLRI](images/nlri-mpreach.png)

**Labeled and VPN routes take a hash instead**, one per route, with
`:prefix`, `:label`, and `:rd` for a VPN route:

```ruby
require 'bgp4r'
include BGP

vpn = Mp_reach.new(:afi => 1, :safi => 128, :nexthop => '10.0.0.1',
                   :nlris => [{ :rd => [65000, 1], :prefix => '10.1.0.0/16', :label => 100 },
                              { :rd => [65000, 1], :prefix => '10.2.0.0/16', :label => 100 }])
puts vpn
```

![VPN-IPv4 routes in MP_REACH_NLRI](images/nlri-vpn.png)

## Several paths to one prefix

With Add-Path, each route carries a Path Identifier (RFC 7911). Add
`:path_id` to a route's hash, or give it to `Mp_reach` for all of them.
The session must have agreed on Add-Path, or the receiver reads the
bytes wrongly; [[Capabilities]] has the capability.

## Each family in depth

| Family | Document |
| --- | --- |
| EVPN, all eleven route types | [`docs/evpn.md`](https://github.com/jeanmichel-gh/bgp4r/blob/master/docs/evpn.md) |
| Flow Spec | [`docs/flow-spec.md`](https://github.com/jeanmichel-gh/bgp4r/blob/master/docs/flow-spec.md) |
| MCAST-VPN, all seven route types | [`docs/mcast-vpn.md`](https://github.com/jeanmichel-gh/bgp4r/blob/master/docs/mcast-vpn.md) |
| BGP-LS | [`docs/bgp-ls.md`](https://github.com/jeanmichel-gh/bgp4r/blob/master/docs/bgp-ls.md) |

## The tests behind this page

One feature per family:

```sh
ruby test/run_feature.rb --area families
ruby test/run_feature.rb evpn --list
```

`test/unit/nlris/` has one test file per class. `test/unit/evpn_doc_test.rb`,
`flow_spec_doc_test.rb`, `mcast_vpn_doc_test.rb` and `bgp_ls_doc_test.rb`
check what the documents above say.
