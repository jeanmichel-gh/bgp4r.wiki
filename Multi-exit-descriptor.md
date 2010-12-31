```ruby
irb> Multi_exit_disc.new 100
=> #<BGP::Multi_exit_disc:0x1014960b8 @med=100, @flags=8, @type=4>

irb> Multi_exit_disc.new 10
=> #<BGP::Multi_exit_disc:0x101489b38 @med=10, @flags=8, @type=4>

irb> Multi_exit_disc.new(10).to_shex
=> "8004040000000a"
```