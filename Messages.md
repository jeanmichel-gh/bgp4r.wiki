# Messages

BGP has six message types, and bgp4r has a class for each. This page
builds each one and decodes a message from its bytes. The rules on
[[The library]] apply to every class here.

| Type | Class | RFC |
| --- | --- | --- |
| 1 OPEN | `Open` | 4271 |
| 2 UPDATE | `Update` | 4271 |
| 3 NOTIFICATION | `Notification` | 4271 |
| 4 KEEPALIVE | `Keepalive` | 4271 |
| 5 ROUTE-REFRESH | `Route_refresh`, and `Orf_route_refresh` with ORF entries | 2918, 5291 |
| 6 CAPABILITY | `Capability` | draft-ietf-idr-dynamic-cap |

## OPEN

`Open.new(version, my_as, hold_time, router_id, capability...)`. The
capabilities are classes under `OPT_PARM::CAP`; Capabilities has them
all.

```ruby
require 'bgp4r'
include BGP

open = Open.new(4, 65000, 90, '10.0.0.1',
                OPT_PARM::CAP::As4.new(65000),
                OPT_PARM::CAP::Route_refresh.new,
                OPT_PARM::CAP::Mbgp.new(:ipv6, :unicast))
puts open
```

![an OPEN with three capabilities](images/messages-open.png)

## UPDATE

An UPDATE holds three things: withdrawn routes, path attributes, and
NLRI. Give them to `Update.new` as objects:

```ruby
Update.new(
  Path_attribute.new(Origin.new(:igp), As_path.new(65010),
                     Next_hop.new('192.0.2.1')),
  Nlri.new('198.51.100.0/24', '203.0.113.0/24')
)
```

Or build it up in a block, which reads like the message:

```ruby
update = Update.new do
  path_attribute << Origin.new(:igp)
  path_attribute << Next_hop.new('10.1.1.1')
  path_attribute << Local_pref.new(100)
  3.times { |i| nlri << "10.0.#{i}.0/24" }
end
```

Or give it a hash, the same one `to_hash` returns:

```ruby
update = Update.new(
  :path_attributes => { :origin => :igp, :next_hop => '10.1.1.1',
                        :as_path => { :sequence => [65010, 64512] } },
  :nlris => ['10.0.0.0/24', '10.0.1.0/24']
)
```

Withdrawals go in `Withdrawn`, the first argument of `Update.new`:

```ruby
Update.new(Withdrawn.new('10.0.0.0/24'))
```

**IPv6 and every other family** travel in the `MP_REACH_NLRI` and
`MP_UNREACH_NLRI` attributes, not in the NLRI field:

```ruby
require 'bgp4r'
include BGP

update = Update.new(
  Path_attribute.new(
    Origin.new(:igp),
    As_path.new(65010),
    Mp_reach.new(:afi => 2, :safi => 1, :nexthop => '2001:db8::1',
                 :nlris => ['2001:db8:1::/48', '2001:db8:2::/48'])
  )
)
puts update
```

![an IPv6 UPDATE](images/messages-ipv6.png)

## NOTIFICATION

`Notification.new(code, subcode, data)`. The text names the code and
subcode from RFC 4271 and the RFCs that add to them.

```ruby
require 'bgp4r'
include BGP

puts Notification.new(6, 2)
puts Notification.new(2, 2, 'some data')
```

![two NOTIFICATIONs](images/messages-notification.png)

## KEEPALIVE and ROUTE-REFRESH

```ruby
Keepalive.new                 # nothing but the header
Route_refresh.new(2, 1)       # AFI 2 (IPv6), SAFI 1 (unicast)
```

## Decoding a message

`Message.factory` reads the type from the header and returns the right
class:

```ruby
require 'bgp4r'
include BGP

hex = 'ffffffffffffffffffffffffffffffff' \
      '00330200000014400101004002060202fdf2fc00400304c0000201' \
      '18c6336418cb0071'
msg = Message.factory([hex].pack('H*'))
puts msg.class
p msg.to_hash
```

![a message decoded from its bytes](images/messages-decode.png)

**An UPDATE needs to know about its session.** The same bytes mean
different things when the session uses 4-octet AS numbers, or Add-Path.
Pass that as an `Update::Info`:

```ruby
msg = Message.factory(bytes, Update::Info.new(true))   # 4-octet AS
```

`Neighbor` does this for you, from what the two OPENs agreed.

## The tests behind this page

```sh
ruby test/run_feature.rb messages --list
ruby test/run_feature.rb open --list
ruby test/run_feature.rb route-refresh --list
```

`test/unit/messages/update_test.rb` has the block and hash forms, and
decoding with `Update::Info`.
