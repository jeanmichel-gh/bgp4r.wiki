# How the pieces fit

bgp4r is one library and the programs built on it. This page shows what
each piece is for, which one to pick, and how routescope reaches them.

![the library, the Speaker, the programs and who drives them](images/pieces.png)

## The layers

**The library** is at the bottom. Everything else uses it.

| Part | Where | What it does |
| --- | --- | --- |
| Messages | `bgp/messages`, `bgp/path_attributes`, `bgp/nlris`, `bgp/optional_parameters` | one Ruby class per message, attribute, NLRI and capability; each encodes to the wire and decodes back |
| Neighbor | `bgp/neighbor` | one BGP session: the finite state machine, sending and receiving |
| RIB and FIB | `bgp/rib` | Adj-RIB-In, the decision process, the Loc-RIB, export, VRFs, and the kernel's forwarding table |
| Generation | `bgp/gen` | UPDATEs and withdrawals in bulk, in every address family |
| Faults | `bgp/fault.rb`, `bgp/specimen.rb` | the UPDATEs no RFC allows, by name |
| Capture | `bgp/capture` | BGP read off an interface or a pcap file |

**The Speaker** (`bgp/daemon/speaker.rb`) is in the middle. It reads one
YAML node file, opens the sessions it lists, and records what they do.
`bgp4rd`, `bgp4r-sim` and `bgp4r routegen` all use it, so the three read
the same node file.

**The programs** are at the top:

| | `bgp4rd` | `bgp4r-sim` |
| --- | --- | --- |
| What it is | a BGP router | an injector and a source of faults |
| Holds a Loc-RIB | yes | no |
| Takes orders | reload, clear a peer, originate, withdraw | announce, withdraw, generate, fault, replay, flap |
| Checks what it sends | no | no, and that is the point |
| Control | a Unix socket, one JSON object per line; `bgp4r-cli` | HTTP on 127.0.0.1:8080 |

They are two programs on purpose. A router answers questions about its
state. An injector changes what it sends whenever it is told. A node
that did both would have a state that no test could trust halfway
through a scenario.

`bgp4r` holds the rest as subcommands: `routegen`, `console`,
`capture`, `lab new`, and `sim`, which is `bgp4r-sim` under another
name.

## Which one to use

| You want to | Use |
| --- | --- |
| build or decode one message | the library: [[The library]] |
| hold one session and send exactly what you choose | a script with `Neighbor` (below) |
| have a router that learns, decides and passes routes on | `bgp4rd` |
| send many routes, change them, or send faults on command | `bgp4r-sim` |
| send one generated range and stop | `bgp4r routegen` |
| try things by hand on a live session | `bgp4r console` |
| read BGP from a wire or a pcap file | `bgp4r capture` |

## A script with one session

When neither program says what you need, write a script. This one opens
a session to the `bgp4rd` from [[Getting started]] and sends one UPDATE.
Add a second neighbor to `r1.yml` first, and restart `bgp4rd`:

```yaml
  - address: 127.0.0.3
    as: 65020
```

```ruby
require 'bgp4r'
include BGP

peer = Neighbor.new(:version => 4, :my_as => 65020, :id => '10.0.0.3',
                    :holdtime => 30,
                    :remote_addr => '127.0.0.1', :local_addr => '127.0.0.3')
peer.capability :as4_byte
peer.start :port => 1179
puts "session: #{peer.state}"

peer.send_message Update.new(
  Path_attribute.new(
    Origin.new(:igp),
    As_path.new(65020),
    Next_hop.new('127.0.0.3')
  ),
  Nlri.new('203.0.113.0/24')
)
sleep 1
system 'bgp4r-cli show bgp 203.0.113.0/24'
peer.stop
```

![a script opens a session and sends one UPDATE](images/pieces-script.png)

`Neighbor` sends what it is given and checks nothing. That is what
[[Protocol testing]] builds on.

## One API, two forms

Everything `bgp4r-cli` prints as text, it can also give as JSON. A
first word with a dot is an API method:

```sh
bgp4r-cli show bgp summary
bgp4r-cli show.peers --pretty
```

![the same peers as text and as JSON](images/pieces-api.png)

`bgp4r-sim` answers the same way over HTTP, with the same peer fields:

```sh
curl 127.0.0.1:8080/api/status
```

## Where routescope comes in

Neither program knows about routescope. routescope is one more client
of the same APIs. It reaches a node with `docker exec`: `bgp4rd`
through its socket, and `bgp4r-sim` through HTTP on the node's own
loopback. So every number routescope shows is one command away in a
terminal, and every action it takes is a command too.

![routescope showing a bgp4rd node](images/pieces-routescope.png)

This is `pe1-bgp`, a `bgp4rd` in the `l3vpn-lab`, as routescope's device
details show it. [[Labs]] has the labs built for routescope.

## The tests behind this page

| File | What it shows |
| --- | --- |
| `test/functional/daemon_test.rb` | `bgp4rd` and `bgp4r-cli` over a real socket and a real session |
| `test/functional/sim_test.rb` | `bgp4r-sim`'s HTTP API, and the bytes another speaker receives |
| `test/functional/routescope_api_test.rb` | every key routescope reads from `bgp4rd`, still there |
| `test/unit/daemon/` | the Speaker, the views, the configuration, the shell |

```sh
ruby test/run_feature.rb daemon --list
ruby test/run_feature.rb injector --list
```

## More

- [`docs/daemon.md`](https://github.com/jeanmichel-gh/bgp4r/blob/master/docs/daemon.md):
  both programs, their configuration and every API method.
- [`docs/routescope-labs.md`](https://github.com/jeanmichel-gh/bgp4r/blob/master/docs/routescope-labs.md):
  how routescope drives bgp4r.
