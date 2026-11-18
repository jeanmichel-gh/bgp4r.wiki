# RIB and FIB

`BGP::Rib` is the routing side of BGP (RFC 4271 section 9). It keeps an
Adj-RIB-In per peer, runs the decision process, keeps the best path per
prefix in the Loc-RIB, and can advertise and install those paths. It is
what makes `bgp4rd` a router. A script can use it alone.

It is not loaded by `require 'bgp4r'`:

```ruby
require 'bgp4r'
require 'bgp/rib'
include BGP
```

## The decision process, with no session

Two peers offer the same prefix. The table picks one and says why:

```ruby
require 'bgp4r'
require 'bgp/rib'
include BGP

rib = Rib.new(local_as: 65000, router_id: '10.0.0.1')

a = Rib::Peer.new(address: '10.0.0.2', remote_as: 65002, router_id: '2.2.2.2', local_as: 65000)
b = Rib::Peer.new(address: '10.0.0.3', remote_as: 65003, router_id: '3.3.3.3', local_as: 65000)

def route(peer, as_path, med)
  Rib::Route.new('10.1.0.0/16',
    Path_attribute.new(Origin.new(:igp), Next_hop.new(peer.address),
                       As_path.new(*as_path), Multi_exit_disc.new(med)),
    peer)
end

rib.announce(route(a, [65002, 64512], 10))
rib.announce(route(b, [65003], 20))

result = rib.result('10.1.0.0/16')
puts "best: #{result.best.peer.address}, because of #{result.reason}"
result.eliminated.each { |r, why| puts "lost: #{r.peer.address}, on #{why}" }
puts rib.show(:ios)
```

![the decision, its reason, and the table](images/rib-decision.png)

| Method | Gives |
| --- | --- |
| `announce(route)`, `withdraw(peer, prefix)` | change a peer's Adj-RIB-In, and decide again |
| `best(prefix)` | the best route, or nil |
| `result(prefix)` | the best route, the step that chose it, and what each other route lost on |
| `candidates(prefix)` | every route for the prefix |
| `show(:ios)`, `show(:junos)`, `show(:iosxr)` | the table, as each vendor prints it |
| `on_change { \|change\| }` | every change to the Loc-RIB |

`Rib.new` also takes `import:`, a block that changes or refuses each
route as it comes in, and the decision's options: `default_local_pref`,
`always_compare_med`, `missing_med_worst` and `cluster_id`.

## Fed by a session

`attach` connects a `Neighbor` to the table, so every route it receives
goes in, and every withdrawal comes out:

```ruby
require 'bgp4r'
require 'bgp/rib'
require 'socket'
include BGP

rib = Rib.new(local_as: 65001, router_id: '10.0.0.1')

# Messages take a moment to cross the session: poll until they have.
def wait_for(seconds = 5)
  deadline = Time.now + seconds
  sleep 0.1 until yield || Time.now > deadline
end

server = TCPServer.new('127.0.0.1', 1790)
r1 = Neighbor.new(:version => 4, :my_as => 65001, :id => '10.0.0.1',
                  :holdtime => 30, :remote_addr => '127.0.0.2', :local_addr => '127.0.0.1')
r1.capability :as4_byte
rib.attach(r1)                    # what r1 receives goes into the table
waiting = Thread.new { r1.start(:session => server.accept, :timeout => 10) }

r2 = Neighbor.new(:version => 4, :my_as => 65002, :id => '10.0.0.2',
                  :holdtime => 30, :remote_addr => '127.0.0.1', :local_addr => '127.0.0.2')
r2.capability :as4_byte
r2.start(:port => 1790, :timeout => 10)
waiting.join

r2.send_message Update.new(
  Path_attribute.new(Origin.new(:igp), As_path.new(65002), Next_hop.new('127.0.0.2')),
  Nlri.new('203.0.113.0/24', '198.51.100.0/24')
)
wait_for { rib.best('198.51.100.0/24') }
puts rib.show(:ios)

r2.send_message Update.new(Withdrawn.new('198.51.100.0/24'))
wait_for { rib.best('198.51.100.0/24').nil? }
puts '', 'after the withdrawal:'
puts rib.show(:ios).lines.grep(/^\*/)
r2.stop
r1.stop
```

![two routes in, one withdrawn](images/rib-feed.png)

`rib.drain` waits until the table has applied what it was already given.
It does not wait for messages still on their way, which is why the script
polls.

## Advertising and installing

`rib.advertise` starts the export side. Each attached peer gets the best
paths by the export rules: an external peer gets our AS prepended and our
next hop, and an internal peer gets no route learned from another internal
peer, unless this table is a route reflector (RFC 4456). It builds the
Adj-RIB-Out and the UPDATEs, and paces them by MRAI when that is on.

`rib.install` puts the Loc-RIB in a Linux routing table, so packets
follow it. That needs root, or a container with `NET_ADMIN`.

Both are what `bgp4rd` runs. Its node file turns them on with `export:`
and `fib:`, and [`docs/daemon.md`](https://github.com/jeanmichel-gh/bgp4r/blob/master/docs/daemon.md)
has the keys.

## The tests behind this page

```sh
ruby test/run_feature.rb rib --list
ruby test/run_feature.rb export --list
ruby test/run_feature.rb fib --list
```

`test/functional/rib_router_test.rb` runs the export side between real
sessions on loopback.
