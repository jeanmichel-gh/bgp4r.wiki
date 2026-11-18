# Capabilities

A BGP speaker lists what it can do in its OPEN, as capabilities (RFC
5492). Each capability is a class under `OPT_PARM::CAP`. The rules on
[[The library]] apply to every class here.

## Every capability

| Code | Class | Example | RFC |
| ---: | --- | --- | --- |
| 1 | `Mbgp` | `Mbgp.new(:ipv6, :unicast)` | 4760 |
| 2 | `Route_refresh` | `Route_refresh.new` | 2918 |
| 3 | `Orf` | `Orf.new(:entries => [{ :afi => 1, :safi => 1, :types => [[64, 3]] }])` | 5291 |
| 5 | `Extended_nexthop` | `Extended_nexthop.new(1, 1, 2)` | 8950 |
| 6 | `Extended_message` | `Extended_message.new` | 8654 |
| 9 | `Role` | `Role.new(:customer)` | 9234 |
| 64 | `Graceful_restart` | `Graceful_restart.new(0, 120)` | 4724 |
| 65 | `As4` | `As4.new(4200000001)` | 6793 |
| 67 | `Dynamic` | `Dynamic.new` | draft-ietf-idr-dynamic-cap |
| 69 | `Add_path` | `Add_path.new(:send_and_receive, 1, 1)` | 7911 |
| 70 | `Enhanced_route_refresh` | `Enhanced_route_refresh.new` | 7313 |
| 71 | `Long_lived_graceful_restart` | `Long_lived_graceful_restart.new(1, 1, 0x80, 3600)` | 9494 |

```ruby
require 'bgp4r'
include BGP
C = OPT_PARM::CAP

[C::Mbgp.new(:ipv6, :unicast), C::Route_refresh.new, C::Orf.new(:entries => [{ :afi => 1, :safi => 1, :types => [[64, 3]] }]),
 C::Extended_nexthop.new(1, 1, 2), C::Extended_message.new, C::Role.new(:customer),
 C::Graceful_restart.new(0, 120), C::As4.new(4200000001), C::Dynamic.new,
 C::Add_path.new(:send_and_receive, 1, 1), C::Enhanced_route_refresh.new,
 C::Long_lived_graceful_restart.new(1, 1, 0x80, 3600)].each do |cap|
  puts "#{cap.to_shex.ljust(28)} #{cap.to_s_brief}"
end
```

![every capability, as wire bytes and in short](images/capabilities-all.png)

## In an OPEN

Put them after the OPEN's fixed fields ([[Messages]]):

```ruby
Open.new(4, 65000, 90, '10.0.0.1',
         OPT_PARM::CAP::As4.new(65000),
         OPT_PARM::CAP::Mbgp.new(:ipv4, :unicast),
         OPT_PARM::CAP::Add_path.new(:send_and_receive, 1, 1))
```

## On a Neighbor, by name

A `Neighbor` builds its own OPEN. Give it capabilities by name:

```ruby
neighbor.capability :as4_byte              # takes the neighbor's own AS
neighbor.capability :route_refresh
neighbor.capability :mbgp, :ipv6, :unicast
neighbor.capability :mbgp_ipv6_unicast     # the same, in one name
neighbor.capability :add_path, :send_and_receive, 1, 1
neighbor.capability :role, :customer
neighbor.capability OPT_PARM::CAP::Graceful_restart.new(0, 120)
```

A name it does not know raises an error that lists the names it does.
The node files of `bgp4rd` and `bgp4r-sim` use the same names, under a
neighbor's `capabilities` key.

## Add-Path

`Add_path.new(send_receive, afi, safi)`. `send_receive` is `:receive`,
`:send` or `:send_and_receive`, or 1, 2 and 3. Once both sides agree,
each route carries a Path Identifier; [[NLRI and address families]]
shows how to give one.

## Outbound Route Filtering

The `Orf` capability says which ORF types a speaker takes, per family.
The filters themselves travel in a ROUTE-REFRESH message, as
`Orf_route_refresh` with `Prefix_orf` entries (RFC 5291, 5292).

## The tests behind this page

```sh
ruby test/run_feature.rb open --list
```

`test/unit/optional_parameters/` has one test file per capability.
