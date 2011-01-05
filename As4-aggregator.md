```ruby
ruby-1.9.2-preview3 > as4g = As4_aggregator.new '10.0.0.1',100
 => [OTcr] (18) As4 Aggregator: [c01208000000640a00000...] '10.0.0.1, 0.100' 

ruby-1.9.2-preview3 > puts as4g.to_s :tcpdump
As4 Aggregator (18), length: 8, Flags [OT]: 10.0.0.1, 0.100
   0x0000:  0000 0064 0a00 0001
```