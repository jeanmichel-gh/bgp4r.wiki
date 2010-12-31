```ruby
irb> Route_target.new '1.1.1.1', 100
=> #<BGP::Route_target:0x101660790 @local=100, @type=1, @subtype=2, @global=16843009>

irb> Route_origin.new '2.2.2.2', 200
=> #<BGP::Route_origin:0x1015e3df8 @local=200, @type=1, @subtype=3, @global=33686018>

irb> Ospf_domain_id.new '1.1.1.1'
=> #<BGP::Ospf_domain_id:0x10157a1c8 @local=0, @type=1, @subtype=5, @global=16843009>

irb> Ospf_router_id.new '1.2.3.4'
=> #<BGP::Ospf_router_id:0x101537238 @local=0, @type=1, @subtype=7, @global=16909060>
```