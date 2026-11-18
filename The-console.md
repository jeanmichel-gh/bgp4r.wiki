# The console

The console is an irb prompt with bgp4r loaded and short verbs for BGP:
open a session, announce, withdraw, send a fault, read what came back. It
is for trying things by hand, on a live session or with no session at
all.

## Five ways in

| Command | What you get |
| --- | --- |
| `bgp4r console` | the library at a prompt, no session until you open one |
| `bgp4r console --back-to-back` | two bgp4r speakers in one process, already peered; `remote` is the other side |
| `bgp4r console --peer ADDR --peer-as AS` | a session dialled before the prompt opens |
| `bgp4r routegen ... --interact` | routegen's session, with a prompt instead of exiting |
| `bgp4r-sim FILE --interact`, `bgp4rd -f FILE --interact` | a prompt on the running program; its API still answers, and `exit` stops it |

The log goes to a file, so the prompt stays readable. `-l FILE` names
it. Type `verbs` for the list of verbs, and `guide` to read the
console's own documentation at the prompt.

## No session

Build and read messages, and see what a fault case puts on the wire:

```ruby
specimens.include?(:large_communities)
Specimen.build(:large_communities).class
pa = Path_attribute.new(Fault.wire(:origin_value))
pa.errors.collect(&:reason)
exit
```

![the library at the prompt: a specimen, and a fault read back](images/console-none.png)

`specimens` and `faults` list the names: a valid UPDATE for each family,
and each malformed attribute. [[Protocol testing]] has both.

## Back to back

Two speakers in one process, AS 65001 and AS 65002, over loopback. What
one sends, the other's `last` and `received` show:

```ruby
announce '10.9.0.0/24', med: 5, communities: ['65001:100']
remote.last.nlri.to_ary
remote.last.path_attribute[:med].to_i
fault :origin_value, '10.3.0.0/24'
remote.last.path_attribute.errors.collect(&:reason)
remote.received(:update).size
exit
```

![announce, then a fault, and what the other side received](images/console-b2b.png)

## Against a router

`connect` dials a peer from the prompt. Here it dials `r1`, a `bgp4rd`
listening on 127.0.0.1 port 1179 with a neighbor 127.0.0.4 in AS 65030,
as on [[Route generation]]:

```ruby
connect '127.0.0.1', remote_as: 65000, local_as: 65030, port: 1179, local_address: '127.0.0.4'
announce '10.9.0.0/24', med: 5
peers
system 'bgp4r-cli show bgp 10.9.0.0/24 | tail -1'
exit
```

![a session opened from the prompt, and a route announced](images/console-live.png)

While the session is up, `r1` holds 10.9.0.0/24 from AS 65030. `exit`
ends the session, and `r1` drops the route. `listen` waits for a peer
instead of dialling.

## The verbs

| Group | Verbs |
| --- | --- |
| sessions | `connect`, `listen`, `shutdown`, `no_shutdown`, `clear`, `peers`, `state`, `n` for the `Neighbor` itself |
| sending | `announce`, `withdraw`, `specimen`, `fault`, `replay`, `notification`, `refresh`, `flap`, `ship` |
| generated routes | `announce spec: {...}`, with `churn:`; `withdraw spec: {...}`; `plan spec: {...}` shows what would be sent |
| watching | `received`, `last`, `watch` and `quiet`, `sent`, `announced` |
| catalogs | `specimens`, `faults` |

The sending verbs are [[The injector]]'s actions, so what works at the
prompt works over HTTP, and the other way round.

## The tests behind this page

```sh
ruby test/run_feature.rb console --list
```

`test/functional/console_examples_test.rb` types the examples of
[`docs/console-examples.md`](https://github.com/jeanmichel-gh/bgp4r/blob/master/docs/console-examples.md)
into the program and checks every answer. That document has seven
sessions, from no session to a whole lab.
