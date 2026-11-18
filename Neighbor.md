# Neighbor

A `Neighbor` is one BGP session, driven from a script. It runs the
finite state machine, sends what you give it, and hands you what the
peer sends. It checks nothing you send, which is what
[[Protocol testing]] needs.

`bgp4rd` and `bgp4r-sim` hold their sessions with the same class.

## Two peers in one script

This script needs no router. `r1` waits for a connection on 127.0.0.1
port 1790, and `r2` dials it. `r2` sends one UPDATE and then a
NOTIFICATION, and `r1` prints what arrives.

```ruby
require 'bgp4r'
require 'socket'
include BGP

# The side that waits: accept one TCP connection, then run BGP on it.
server = TCPServer.new('127.0.0.1', 1790)
r1 = Neighbor.new(:version => 4, :my_as => 65001, :id => '10.0.0.1',
                  :holdtime => 30, :remote_addr => '127.0.0.2', :local_addr => '127.0.0.1')
r1.capability :as4_byte
r1.capability :route_refresh

# Every message r1 receives goes to this object's update method.
class Printer
  def update(msg)
    puts "r1 received #{msg.class.name.sub('BGP::', '')}"
    if msg.is_a?(Update)
      puts "   AS path #{msg.path_attribute[As_path].as_path}, routes #{msg.nlri}"
    end
  end
end
r1.add_observer(Printer.new)
r1.on_state_change { |now, was| puts "r1 #{was} -> #{now}" }

waiting = Thread.new { r1.start(:session => server.accept, :timeout => 10) }

# The side that dials.
r2 = Neighbor.new(:version => 4, :my_as => 65002, :id => '10.0.0.2',
                  :holdtime => 30, :remote_addr => '127.0.0.1', :local_addr => '127.0.0.2')
r2.capability :as4_byte
r2.start(:port => 1790, :timeout => 10)
waiting.join

puts "r2 is #{r2.state}; the peer is AS #{r2.rmt_as}, id #{r2.rmt_bgp_id}, " \
     "4-octet AS: #{r2.as4byte?}"

r2.send_message Update.new(
  Path_attribute.new(Origin.new(:igp), As_path.new(65002), Next_hop.new('127.0.0.2')),
  Nlri.new('203.0.113.0/24')
)
sleep 1
r2.send_message Notification.new(6, 2)
sleep 1
r2.stop
r1.stop
```

![two peers: the states, the messages, and what the session agreed](images/neighbor-two-peers.png)

## Opening a session

| Call | What it does |
| --- | --- |
| `Neighbor.new(:version, :my_as, :id, :holdtime, :remote_addr, :local_addr)` | the session's settings |
| `capability(...)` | a capability for the OPEN; [[Capabilities]] has the names |
| `start(:port => 179)` | dials the peer, and returns once the session is Established |
| `start(:session => socket)` | runs BGP on a TCP connection you accepted |
| `start(:auto_retry => true)` | dials again whenever the session drops |
| `start(:timeout => 60)` | how long `start` waits, in seconds |
| `start(:no_blocking => true)` | returns as soon as the OPEN is queued |

`start` returns true or false. On false, `last_error` says why.

## Sending

`send_message` takes any message object: `Update`, `Notification`,
`Route_refresh`, `Keepalive`. It also takes a String of wire bytes,
which goes out exactly as given.

## Receiving

| Call | Gets |
| --- | --- |
| `add_observer(obj)` | every message received, as an object, through `obj.update(msg)` |
| `on_state_change { \|now, was\| }` | every change of state, such as `:Established` to `:Idle` |
| `events` | the session's events, each with a kind, a message and its data |

The observer and the state block run on the session's own thread. Do not
block in them.

## What the session agreed

After the OPENs, these say what the peer sent and what was agreed:

| Method | Gives |
| --- | --- |
| `state` | `:Idle`, `:Active`, `:OpenSent`, `:OpenConfirm` or `:Established` |
| `rmt_as`, `rmt_bgp_id`, `rmt_version` | what the peer's OPEN said |
| `as4byte?` | whether both sides sent the 4-octet AS capability |
| `session_info` | what decoding needs: 4-octet AS, Add-Path per family |

## Stopping

`stop` closes the session and can be followed by another `start`.
`close` ends the Neighbor for good.

## The tests behind this page

```sh
ruby test/run_feature.rb fsm --list
```

`test/unit/neighbor/` has the state machine and the session.
`test/functional/daemon_test.rb` hands accepted sockets to `start`, as
this page does.
