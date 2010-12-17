#  Graceful Restart

Since you can have multiple [afi, safi, forwarding_state] tuples in a gr cap,  Graceful_restart object are created in two steps:

## 1/ Instantiate a Graceful_restart object and 2/ add [afi, safi, fwd_state] tuples

```ruby
  gr = Graceful_restart.new  0, 120
  gr.add :ipv4, :unicast, 1
  gr.add :ipv4, :multicast, 1
```

## Produces:

irb> puts gr
  Option Capabilities Advertisement (2): [020c400a00780001010100010201]
     Graceful Restart Extension (64), length: 4
       Restart Flags: [none], Restart Time 120s
         AFI IPv4 (1), SAFI Unicast (1), Forwarding state preserved (0x1)
         AFI IPv4 (1), SAFI Multicast (2), Forwarding state preserved (0x1)
  =>
