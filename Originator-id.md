```ruby
irb> Originator_id.new '10.0.0.1'
=> #<BGP::Originator_id:0x1013f1950 @flags=8, @type=9, @next_hop=#<IPAddr: IPv4:10.0.0.1/255.255.255.255>>

irb> Originator_id.new('10.0.0.1').to_shex
=> "8009040a000001"
```