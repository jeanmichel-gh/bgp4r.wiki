```ruby

irb> Local_pref.new 100
=> #<BGP::Local_pref:0x101501ac0 @flags=4, @local_pref=100, @type=5>

irb> Local_pref.new 10
=> #<BGP::Local_pref:0x1014f5608 @flags=4, @local_pref=10, @type=5>

irb> Local_pref.new(10).to_shex
=> "4005040000000a"

```