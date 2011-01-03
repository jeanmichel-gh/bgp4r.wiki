```ruby
irb> Labeled.new(Prefix.new('10.0.0.1/24'),1,2,3).to_s
=> "Label Stack=1,2,3 (bottom) 10.0.0.0/24"

irb> Labeled.new(Vpn.new('192.168.0.0/19', Rd.new(100,100)),101).to_s
=> "Label Stack=101 (bottom) RD=100:100, IPv4=192.168.0.0/19"

irb> Labeled.new(Vpn.new('2009:4:5::1', Rd.new(100,100)),101).to_s
=> "Label Stack=101 (bottom) RD=100:100, IPv6=2009:4:5::1/128"
irb> Labeled.new(Vpn.new('2009:4:5::1', Rd.new(100,100)),101).bit_length
=> 216
irb> Labeled.new(Vpn.new('2009:4:5::1', Rd.new(100,100)),101).to_shex
=> "d8000651000000640000006420090004000500000000000000000001"

irb> Labeled.new(Vpn.new('2009:4:5::1/48', Rd.new(100,100)),101,102,103).to_s
=> "Label Stack=101,102,103 (bottom) RD=100:100, IPv6=2009:4:5::/48"
irb> Labeled.new(Vpn.new('2009:4:5::1/48', Rd.new(100,100)),101,102,103).bit_length
=> 184

```