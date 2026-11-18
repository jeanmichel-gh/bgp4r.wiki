# Control API and bgp4r-cli

`bgp4rd` answers on a Unix socket: one JSON object per line each way.
`bgp4r-cli` is its client. Everything routescope shows about a `bgp4rd`
comes through this socket, so you can ask for all of it by hand.

## Two forms

`bgp4r-cli` takes an **operator command**, as a router's CLI does, and
prints text. Or it takes an **API method**, a name with a dot, and
prints JSON.

```sh
bgp4r-cli show bgp summary                  # an operator command
bgp4r-cli show.peers                        # a method, as JSON
bgp4r-cli show.rib prefix=11.0.0.0/24       # parameters as key=value
bgp4r-cli route.originate '{"prefixes":["192.0.2.0/24"],"communities":["65000:7"]}'
bgp4r-cli                                   # a prompt
```

`-s PATH` names the socket, or set `BGP4R_SOCKET`. `--pretty` indents
the JSON.

## Operator commands

`?` after any words lists what can follow:

![the commands, and what follows show](images/cli-help.png)

| Command | What it does |
| --- | --- |
| `show bgp summary` | the sessions |
| `show bgp`, `show bgp PREFIX` | the Loc-RIB, or one prefix |
| `show ip bgp neighbors` | every neighbor, in detail |
| `show fib`, `show vrf`, `show link-state` | the kernel table, the VRFs, BGP-LS |
| `show configuration`, `show log` | the running configuration as set lines; the last log lines |
| `clear bgp PEER` | reset one session |
| `disable bgp PEER`, `enable bgp PEER` | keep a session down; let it come back |
| `monitor events` | the daemon's events, one line each, until Ctrl-C |
| `config ...` | the candidate configuration, as on [[The daemon]] |

`show ip bgp` is `show bgp`, for IOS habits. `--style junos` and
`--style iosxr` print the table the way those routers do.

## Methods

| Group | Methods |
| --- | --- |
| reads | `api.info`, `show.status`, `show.peers`, `show.routes`, `show.rib`, `show.adj_in`, `show.adj_out`, `show.fib`, `show.text`, `show.log`, `show.configuration` |
| L3VPN and BGP-LS reads | `show.vpn`, `show.vpn_labels`, `show.vrfs`, `show.vrf`, `show.link_state` |
| one session | `peer.clear`, `peer.stop`, `peer.start`, `peer.refresh` |
| sent by hand | `peer.specimen`, `peer.fault`, `peer.replay`, `peer.resend` |
| our routes | `route.originate`, `route.withdraw` |
| configuration | `config.changed`, `config.compare`, `config.replace`, `config.load`, `config.commit`, `config.discard`, `config.history`, `config.rollback` |
| events | `events.subscribe`, `events.unsubscribe` |

`api.info` lists every method this daemon answers. An unknown method
gets an error that lists them too.

![api.info, one page of show.routes, and a route originated by hand](images/cli-methods.png)

## Big tables come in pages

`show.routes`, `show.rib`, `show.adj_in`, `show.adj_out` and `show.fib`
answer one page at a time:

```json
{ "rows": [ ... ], "total": 101, "offset": 0, "limit": 500, "next_offset": 500 }
```

Ask again with `offset` set to `next_offset`, until it is `null`.
`limit` is 500 by default, and at most 10000. A `prefix` parameter
answers that one prefix.

## Events

`events.subscribe` keeps the connection open and sends one line per
event: sessions changing state, NOTIFICATIONs, routes, faults sent by
hand, and log lines. Each
event has a sequence number, a kind, a message for a person, and a `data`
object for a program.

```sh
bgp4r-cli events.subscribe
```

![a session cleared, as events](images/cli-events.png)

## From any language

The socket needs no client. Write one line, read one line:

```ruby
require 'socket'
require 'json'

s = UNIXSocket.new(ENV.fetch('BGP4R_SOCKET'))
s.write(JSON.generate(id: 1, method: 'show.status', params: {}) + "\n")
reply = JSON.parse(s.gets)
puts reply['result']['as']
```

A reply carries the request's `id`, and either `result` or `error`. The
socket is mode 0660, so access is by file permission.

## The tests behind this page

`test/unit/daemon/api_test.rb`, `shell_test.rb` and `cli_test.rb` hold
the socket, the commands and the client. `cli_doc_test.rb` checks what
[`docs/bgp4r-cli.md`](https://github.com/jeanmichel-gh/bgp4r/blob/master/docs/bgp4r-cli.md)
says.
