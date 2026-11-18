# The daemon, `bgp4rd`

`bgp4rd` is a BGP router. It holds sessions, keeps an Adj-RIB-In per
peer, decides, and passes its best paths on. It can install them in the
kernel, reflect routes, be an L3VPN PE, and feed BGP-LS. It is built on
[[Neighbor]] and [[RIB and FIB]].

You configure it with one YAML file, and change it while it runs through
its control API. [[Control API and bgp4r-cli]] has the API.

## Run it

```sh
bgp4rd -f r1.yml -l r1.log &
```

| Option | What it does |
| --- | --- |
| `-f FILE` | the YAML node file (required) |
| `-s PATH` | the control socket. Default: `$BGP4R_SOCKET`, else `/run/bgp4r/bgp4rd.sock`, else `$XDG_RUNTIME_DIR/bgp4r/bgp4rd.sock` |
| `-l FILE` | the log, or `-` for standard output |
| `-d` | log every message too |
| `--interact` | an irb prompt on the running daemon |

`SIGHUP` reads the file again and applies it, the same way a commit
does (below). `SIGINT` and `SIGTERM` stop it.

## Three routers on one machine

`bgp4r-sim` (AS 65010) sends 100 routes to `r1`, a `bgp4rd` in AS 65000.
`r1` adds one route of its own and passes its best paths on to `r2`,
another `bgp4rd` in AS 65020. All three use loopback addresses and
ports above 1024, so no root is needed.

`r1.yml`:

```yaml
router_id: 10.0.0.1
as: 65000
local_address: 127.0.0.1
port: 1179
neighbors:
  - address: 127.0.0.2
    as: 65010
    description: sim
  - address: 127.0.0.3
    as: 65020
    port: 1180
    connect: true
    description: r2
originate:
  - prefixes: [10.255.0.0/24]
export: {}
```

`r2.yml`:

```yaml
router_id: 10.0.0.3
as: 65020
local_address: 127.0.0.3
port: 1180
neighbors:
  - address: 127.0.0.1
    as: 65000
    description: r1
```

`sim.yml`:

```yaml
router_id: 10.0.0.2
as: 65010
local_address: 127.0.0.2
neighbors:
  - address: 127.0.0.1
    as: 65000
    port: 1179
    connect: true
announce:
  - generate: { start: 11.0.0.0/24, count: 100 }
    as_path: [64512]
```

```sh
bgp4rd -f r2.yml -s /tmp/r2.sock -l r2.log &
bgp4rd -f r1.yml -s /tmp/r1.sock -l r1.log &
bgp4r-sim sim.yml -l sim.log &
bgp4r-cli -s /tmp/r1.sock show bgp summary
bgp4r-cli -s /tmp/r2.sock show bgp
```

![r1 holds both sessions; r2 has the routes, with r1's AS in front](images/daemon-three.png)

**`export` is what makes `r1` pass routes on.** Without an `export`
block, or a route reflector client, `bgp4rd` decides and prints but
advertises nothing.

## The node file

| Key | What it is |
| --- | --- |
| `router_id`, `as` | the BGP Identifier and the AS |
| `local_address`, `listen_address`, `port` | where sessions come from and where it listens; port 179 by default |
| `socket`, `state_file`, `log_level` | the control socket, a JSON state file, and how much to log |
| `neighbors` | one entry per peer (below) |
| `originate` | our own prefixes, with any path attributes |
| `export` | advertise the best paths; `next_hops`, `mrai`, and the route reflector keys |
| `fib` | install the Loc-RIB in a kernel table: `table`, `netns`, `dev`, `proto` |
| `vrfs`, `labels`, `transport`, `tunnels` | an L3VPN PE |
| `link_state` | a BGP-LS Producer, from isis4r's or ospfv2's daemon |
| `mark` | communities added to routes originated by hand |

A neighbor takes `address`, `as`, `capabilities`, `connect`,
`description`, `hold_time`, `open_timeout`, `port`, `record`, `retry`,
`route_reflector_client`, `vrf`, `as_override` and `soo`. Any other key
is refused at start-up, by name, so a typo cannot pass silently.

[`docs/daemon.md`](https://github.com/jeanmichel-gh/bgp4r/blob/master/docs/daemon.md)
has every key and its default.

## Change it while it runs

`bgp4rd` keeps a **candidate** configuration beside the running one. You
change the candidate, compare it, check it, and commit it. The
configuration is written as **set lines**, one per value:

```sh
bgp4r-cli show configuration
bgp4r-cli config.load '{"lines":["set neighbors 127.0.0.3 hold_time 60"]}'
bgp4r-cli config.compare
bgp4r-cli config.commit '{"check":true}'
bgp4r-cli config.commit '{"comment":"hold time"}'
```

![set lines, a check, a commit that bounces one session, and a refused change](images/daemon-commit.png)

A commit says what it does to the running router:

| Change | Keys | What a commit does |
| --- | --- | --- |
| live | `log_level`, `originate`, `mark`, `link_state unreachable`, a neighbor's `description` | applies it; nothing on the wire stops |
| bounce | a neighbor's `as`, `hold_time`, `capabilities`, `connect`, `port`, `retry` | ends that session and lets it come back |
| bounce all | `announce` | ends every session and lets them come back |
| restart | everything else, such as `router_id` | **refused**, with the reason; edit the file and restart |

`config.discard` drops the candidate. `config.history` lists the
commits, and `config.rollback` loads an older one as the candidate.

## The tests behind this page

```sh
ruby test/run_feature.rb daemon --list
```

`test/functional/daemon_test.rb` runs `bgp4rd` on loopback, with real
sessions. `test/unit/daemon/candidate_test.rb` and `config_test.rb` hold
the candidate and the set lines.
