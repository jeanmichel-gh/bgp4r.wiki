# The library

Every BGP message, path attribute, NLRI and capability is a Ruby class.
You build an object, encode it to wire bytes, and decode wire bytes back
into an object. This page shows the rules every class follows. The pages
after it go through the classes.

```ruby
require 'bgp4r'
include BGP
```

`include BGP` lets you write `Origin` rather than `BGP::Origin`. Every
example in this wiki starts with these two lines.

## Four ways to build an object

Every class takes field values, and most take three more forms. All of
them give the same object, and the wire bytes are how to check it.

```ruby
require 'bgp4r'
include BGP

forms = {
  'field values'     => Origin.new(:egp),
  'a number'         => Origin.new(1),
  'a hash'           => Origin.new(:origin => :egp),
  'wire bytes'       => Origin.new(['40010101'].pack('H*')),
  'another instance' => Origin.new(Origin.new(:egp)),
}
forms.each { |how, o| puts "#{how.ljust(18)} #{o.to_shex}" }
```

![five ways to build the same Origin](images/library-forms.png)

## Four ways to read it back

| Method | Gives |
| --- | --- |
| `encode` | the wire bytes, as a binary String |
| `to_shex` | the same bytes, as hex |
| `to_s` | one line: flags, type, hex and value |
| `to_s(:tcpdump)` | the way tcpdump prints it, with a hex dump |
| `to_hash` | plain data, which `new` takes back |

```ruby
require 'bgp4r'
include BGP

nh = Next_hop.new('192.0.2.1')
puts nh.to_shex
puts nh.to_s
puts nh.to_s(:tcpdump)
p nh.to_hash
p Next_hop.new(nh.to_hash).to_shex
```

![a Next Hop read back four ways](images/library-out.png)

## Wire bytes must carry the mark

A String counts as wire bytes only if it came from `Array#pack`. The
library marks every `pack` result. A String from a file, a socket or a
literal has no mark. Without it, `new` reads the String as a field value
and fails, or builds something else.

```ruby
Origin.new(['40010101'].pack('H*'))     # wire bytes: works
Origin.new("\x40\x01\x01\x01")          # ArgumentError: no mark
Origin.new((+"\x40\x01\x01\x01").is_packed)  # marked by hand: works
```

Two more things to know:

- `new` may use up the String it is given. Pass a `dup` if you need the
  bytes afterwards.
- `Prefix` takes a prefix such as `'192.0.2.0/24'`, never bytes. Wire
  bytes for prefixes go to `Nlri` or `Withdrawn`.

## Nothing is checked on the way out

The library exists to send what no RFC allows, so that you can watch a
router handle it. A constructor takes any value and any combination. It
refuses only what it cannot encode at all, such as a number too wide for
its field.

```ruby
Origin.new(7).to_s        # [wTcr]  (1)     Origin: [40010107] 'bogus'
Attr::Raw.new(ATTR::OPTIONAL_TRANSITIVE, 99, "\x01\x02")  # any type, flags and bytes
```

[[Protocol testing]] is built on this.

## The pages that follow

| Page | What it covers |
| --- | --- |
| [[Messages]] | OPEN, UPDATE, NOTIFICATION, KEEPALIVE, ROUTE-REFRESH; decoding any message |
| [[Path attributes]] | every attribute, from ORIGIN to ATTR_SET |
| [[NLRI and address families]] | IPv4 and IPv6, labeled, VPN, RT-Constrain, EVPN, Flow Spec, MCAST-VPN, BGP-LS |
| [[Capabilities]] | the OPEN's capabilities, Add-Path, Graceful Restart, ORF |
| [[Neighbor]] | one session from a script, and its events |
| [[RIB and FIB]] | Adj-RIB-In, the decision process, the Loc-RIB, export and the FIB |

## The tests behind this page

| File | What it shows |
| --- | --- |
| `test/unit/building_objects_test.rb` | every rule on this page, asserted |
| `test/unit/to_hash_catalog.rb` | each class: does its `to_hash` build it back? |

```sh
rake to_hash:status    # every class, grouped by whether to_hash reads back
```

[`docs/building-objects.md`](https://github.com/jeanmichel-gh/bgp4r/blob/master/docs/building-objects.md)
has the detail, and what to check first when an object does not come
back the same.
