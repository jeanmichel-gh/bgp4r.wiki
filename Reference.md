# Reference

The flags of each program, the operator commands, the environment, the
RFCs bgp4r covers, the documents in the repository, and what is known
to be wrong. Each program prints its own flags with `--help`.

## The programs

### `bgp4rd`

```
bgp4rd -f FILE [options]
```

| Flag | Does |
| --- | --- |
| `-f`, `--config FILE` | the YAML configuration; required |
| `-s`, `--socket PATH` | the control socket |
| `--state FILE` | write the state file here as well |
| `-l`, `--log FILE` | the log file; `-` is standard output |
| `-d`, `--debug` | log every message too |
| `--interact` | an irb prompt on the running daemon; exit stops it |
| `-v`, `--version` | the bgp4r version |

The socket is, in order: `-s`, `$BGP4R_SOCKET`,
`/run/bgp4r/bgp4rd.sock`, or `$XDG_RUNTIME_DIR/bgp4r`.
[[The daemon]] has the configuration.

### `bgp4r-cli`

```
bgp4r-cli [options] [METHOD [JSON | KEY=VALUE...] | COMMAND...]
```

| Flag | Does |
| --- | --- |
| `-s`, `--socket PATH` | `bgp4rd`'s socket, found as above |
| `-c`, `--command CMD` | run one operator command and print text |
| `--style NAME` | `ios`, the default, `junos` or `iosxr` |
| `--pretty` | indent the JSON |

With no argument it opens a prompt, where `?` lists the commands. A
word with a dot, such as `show.peers`, is a Control API method and
answers JSON; [[Control API and bgp4r-cli]] lists them.

### `bgp4r-sim`

```
bgp4r-sim FILE [options]
```

| Flag | Does |
| --- | --- |
| `-f`, `--config FILE` | the node file, named |
| `--api HOST:PORT` | where the HTTP API listens; `127.0.0.1:8080` by default, or `$BGP4R_SIM_API` |
| `-l`, `--log FILE` | the log file; `-` is standard output |
| `-d`, `--debug` | log every message too |
| `--interact` | an irb prompt on the running injector |

It starts silent. [[The injector]] has the HTTP API.

### `bgp4r`

| Subcommand | Does | Page |
| --- | --- | --- |
| `capture` | BGP messages off an interface or out of a pcap file, as JSON | [[Capture]] |
| `sim` | the same as `bgp4r-sim` | [[The injector]] |
| `routegen` | sends one generated range to a peer, then exits | [[Route generation]] |
| `console` | an irb prompt with bgp4r loaded | [[The console]] |
| `lab new` | copies a lab topology into a folder of yours | [[Labs]] |
| `version` | prints the version | |

`bgp4r routegen --help` and `bgp4r console --help` list their flags.

![bgp4r's subcommands, and its version](images/reference-bgp4r.png)

## Operator commands

What `bgp4r-cli` takes as a command, at its prompt or after `-c`.
`show ip bgp ...` is the same as `show bgp ...`, and `clear ip bgp` the
same as `clear bgp`.

| Command | Answers |
| --- | --- |
| `show bgp summary` | one line per neighbor |
| `show bgp` | the Loc-RIB |
| `show bgp PREFIX` | one prefix, every path |
| `show bgp neighbors [PEER]` | each neighbor in detail |
| `show bgp neighbors PEER received-routes` | the Adj-RIB-In of one neighbor |
| `show bgp neighbors PEER advertised-routes` | the Adj-RIB-Out of one neighbor |
| `show bgp vpnv4 [unicast [all]]`, `show bgp vpnv6 ...` | the VPN table |
| `show vrf [NAME]` | the VRFs, or one |
| `show fib` | what is in the kernel's table |
| `show link-state` | BGP-LS routes, sent and received |
| `show configuration [candidate]` | the configuration as `set` lines |
| `show log` | the daemon's last log lines |
| `clear bgp PEER [soft in]` | reset one session, or ask it for a refresh |
| `enable bgp PEER`, `disable bgp PEER` | start or stop one session |
| `monitor events` | the event stream, until Ctrl-C |
| `config set PATH... VALUE`, `config delete PATH...` | change the candidate |
| `config show [candidate]`, `config compare`, `config check` | read it |
| `config commit [comment TEXT]`, `config discard` | apply it, or drop it |
| `config history`, `config rollback N` | earlier commits |

`docs/bgp4r-cli.md` shows what each one prints.

## Environment

| Variable | Read by | Does |
| --- | --- | --- |
| `BGP4R_SOCKET` | `bgp4rd`, `bgp4r-cli` | the control socket, when `-s` is not given |
| `BGP4R_SIM_API` | `bgp4r-sim` | where the HTTP API listens, when `--api` is not given |
| `LAB_LOG_LEVEL` | `bgp4rd`, `bgp4r-sim`, `lab/speaker.rb` | `debug`, `info` or `warn`, over the file's `log_level` |
| `ROUTEGEN_COUNT`, `ROUTEGEN_PER_UPDATE` | every `generate` block | the prefix count, and prefixes per UPDATE |
| `PAGER` | the irb prompts: `bgp4r console`, `--interact` | long text goes through it; `less` by default |

[[The tests]] has the variables the tests read.

## RFCs

What bgp4rd and the library do with each RFC, measured from the code on
2026-11-16 and, for L3VPN, 2026-11-18.

- **done**: the daemon runs it in a live session.
- **partial**: the daemon runs part of it.
- **library**: the library builds and parses it, and has tests; the
  daemon does not use it. Most can be sent with [[Route generation]].

| RFC | What | Status | What is missing |
| --- | --- | --- | --- |
| 4271 | BGP-4: FSM, OPEN, decision, export, MRAI | partial | collision detection (6.8); OPEN checks of peer AS, BGP identifier and hold time; IGP cost (decision step e) |
| 4456 | route reflection | done | `client_to_client: false` |
| 4760 | multiprotocol | partial | the RIB takes SAFI 1 and 2, and the VPN table SAFI 128; other SAFIs are dropped on receipt |
| 5492 | capabilities | partial | only AS4, ADD-PATH and extended next hop are acted on |
| 6793 | 4-octet AS | partial | AS4_PATH not merged on receipt |
| 7911 | ADD-PATH | partial | path identifiers received, never sent by the router |
| 1997, 4360 | communities, extended communities | done | no policy |
| 8092 | large communities | partial | carried, no policy |
| 4364, 4659 | L3VPN, VPN-IPv6 | done | PE to CE by an IGP; a label per prefix; inter-AS; IPv6 transport ([[L3VPN PE]]) |
| 7752, 9552 | BGP-LS | partial | propagation ([[BGP-LS]]) |
| 7606 | error handling | partial | in the library and [[Protocol testing]]; the daemon does not act on it |
| 4486, 6286 | cease subcodes, BGP identifier | partial | max-prefix; identifier checks |
| 2918, 7313 | route refresh | library | the daemon sends one and never answers one |
| 4724, 9494 | graceful restart, long-lived | library | |
| 8277, 3107 | labelled unicast | library | |
| 7432 | EVPN | library | |
| 8955, 8956 | flow specification | library | |
| 6513, 6514 | multicast VPN | library | |
| 4684 | RT constraint | library | |
| 4893, 8654 | extended message | library | |
| 5291, 5292 | ORF | library | |
| 9234 | role, OTC | library | |
| 8950 | extended next hop | library | |
| 5065 | confederations | library | |

Not covered: 9085 and 9086 (BGP-LS for segment routing; unknown TLVs
are kept and echoed), 8212, MD5 and TCP-AO, GTSM, RPKI, BMP, damping,
and ECMP in the FIB.

## The documents

`docs/` in the repository has the depth this guide leaves out:

| Document | Is |
| --- | --- |
| `daemon.md` | `bgp4rd` and `bgp4r-sim`: configuration, programs, APIs |
| `bgp4r-cli.md` | each operator command, and what it prints |
| `building-objects.md` | the ways to build each class |
| `protocol-testing.md` | faults, specimens, and what routers do with them |
| `route-generation.md` | generating traffic in every family |
| `console.md`, `console-examples.md` | the irb prompt, and sessions to type |
| `bgp-ls.md`, `bgp-ls-howto.md` | BGP-LS: the encoding, and the producer |
| `evpn.md`, `flow-spec.md`, `mcast-vpn.md` | each family's encoding |
| `routescope-labs.md` | how bgp4r runs in routescope, and its labs |
| `running-tests.md` | every test, by feature |
| `design/` | the designs behind larger features |

## Known issues

Found while this guide was written, and checked again on 2026-11-18:

| Issue | Instead |
| --- | --- |
| `Path_attribute.new(bytes)` empties the string it reads | pass `bytes.dup` |
| `Update#encode(true)` raises `NoMethodError` | use `encode4` |
| An UPDATE parsed with `Update.new(bytes, info)` prints with 2-octet AS numbers, since it does not keep `info` | `to_s(info)` |
| The daemon does not act on RFC 7606: a malformed UPDATE is not turned into a withdrawal | the library's `:lenient` policy, as in [[Protocol testing]] |
| After a session goes down, `show bgp summary` says `never` in Up/Down | `show bgp neighbors PEER` |
| `bgp4r capture --help` prints `Usage: bgp4r` without `capture` | |

## Version

The version is 0.0.19. rubygems.org has a 0.0.19 too: the 2014 library,
without the programs, so [[Getting started]] installs from git. There
is no release since. What changed is in the merged pull requests on
GitHub.

## The tests behind this page

```sh
ruby test/run_feature.rb daemon --list
ruby test/run_feature.rb contracts --list
```

`test/unit/daemon/cli_doc_test.rb` holds `docs/bgp4r-cli.md` to the
commands the shell takes.
