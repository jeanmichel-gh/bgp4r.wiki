```ruby
mbgp = BGP::OPT_PARM::CAP::Mbgp.new :ipv6, :multicast

```
<pre>

irb> puts mbgp
Option Capabilities Advertisement (2): [0206010400020002]
    Multiprotocol Extensions (1), length: 4
      AFI IPv6 (2), SAFI Multicast (2)
=> nil

irb> puts mbgp.to_shex
0206010400020002
=> nil
