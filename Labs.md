# Labs

A lab is a few BGP speakers in containers, wired together, with a
question to ask them. bgp4r has two kinds:

| | Compose topologies | routescope labs |
| --- | --- | --- |
| Folder | `lab/topologies/` | `routescope/labs/` |
| Run with | `docker compose` | containerlab, from the routescope console |
| Made for | bgp4r's own lab tests | seeing and driving a lab in the console |
| Each node runs | `lab/speaker.rb` | `bgp4rd`, `bgp4r-sim`, FRR, BIRD, GoBGP, isis4r |

Both need Docker, and a clone of the repository, since the images are
built from it.

## Compose topologies

| Folder | What it shows |
| --- | --- |
| `two-speakers` | eBGP between AS 65001 and AS 65002, routes crossing both ways |
| `routegen` | a generator sending 10000 prefixes to a sink that counts and times them |
| `add-path` | one prefix, two paths, RFC 7911, read by GoBGP and by bgp4r |
| `fault-matrix` | [[The fault matrix]] against GoBGP, in one command |

Every node runs `lab/speaker.rb`, driven by its own YAML file. From the
folder you cloned:

```sh
docker compose -f lab/topologies/two-speakers/compose.yml build
docker compose -f lab/topologies/two-speakers/compose.yml up -d
docker compose -f lab/topologies/two-speakers/compose.yml exec r1 cat /tmp/bgp4r-state.json
docker compose -f lab/topologies/two-speakers/compose.yml down
```

Build first, then start. `up --build` builds the same image once per
node, at the same time, and the second build can fail on the first
one's image.

Each speaker rewrites `/tmp/bgp4r-state.json` twice a second: each
session's state, what the peer's OPEN offered, every route received, and
counters and times. It is what the lab tests read. `lab/README.md` has
every key.

### The node file

`r1.yml` of `two-speakers`:

```yaml
router_id: 10.10.0.1
as: 65001
neighbors:
  - address: 10.10.0.2
    as: 65002
    hold_time: 30
announce:
  - prefixes: [192.168.1.0/24, 192.168.11.0/24]
    med: 10
    communities: ['65001:100']
```

`connect: true` on a neighbor makes this end dial; without it, it waits.
An `announce` block is one UPDATE. A `generate` block is many, as in
[[Route generation]]. Four more keys, `rib`, `originate`, `export` and
`fib`, turn the speaker into a router. They are the keys of
[[The daemon]], since `bgp4rd` reads the same file. `lab/README.md` has
them all.

## A lab of your own

`bgp4r lab new` copies a topology into a folder of yours and makes it a
git repository, so your edits have a history. It copies `two-speakers`
unless you name another; with no folder it lists them.

```sh
bgp4r lab new ~/my-lab
cd ~/my-lab
docker compose up -d
```

![a copy of two-speakers, running](images/lab-new.png)

The copy runs the image the clone built, `bgp4r-speaker`, and cannot
build it, so build it once in the clone as above. The copy keeps the
topology's Compose name, `bgp4r-two-speakers`, so do not run it and the
original at once.

## routescope labs

These are for the routescope console, which sees, drives and records
every node of a lab from one page. Each is a containerlab topology with
an `ABOUT.md`, a `README.md` and a `scenarios/` folder of checks the
console runs.

| Lab | Nodes | What it exercises | Scenarios |
| --- | --- | --- | --- |
| `bgp4r-lab` | 7 | two injectors feeding a `bgp4rd` that feeds FRR, BIRD and GoBGP: the decision process, communities, a flap | 6 |
| `fwd-lab` | 4 | four `bgp4rd` routers installing routes in the kernel, so pings really cross them, and a link failing | 4 |
| `rr-lab` | 9 | route reflection, RFC 4456, across `bgp4rd`, FRR, BIRD and GoBGP | 9 |
| `l3vpn-lab` | 10 | an L3VPN over SR-MPLS, `bgp4rd` as one PE and FRR as the other; [[L3VPN PE]] has it | 1 |

On the machine routescope runs on:

```sh
routescope-labs install bgp4r/bgp4r-lab
```

The lab then shows in the console's Labs panel. **Start** builds the
images it needs and deploys it. Without the console:

```sh
sudo containerlab deploy -t routescope/labs/bgp4r-lab/bgp4r-lab.clab.yml
sudo containerlab destroy -t routescope/labs/bgp4r-lab/bgp4r-lab.clab.yml
```

### bgp4r-lab

```
AS 65010                    AS 65000       AS 65001 (iBGP full mesh)

inj1 .10.1 --eBGP--\
 (bgp4r-sim)         >-- rtr --eBGP-- r1 ------- r2
inj2 .11.1 --eBGP--/  (bgp4rd)  |   (FRR) \     / (FRR)
 (bgp4r-sim)                    |          r3 (BIRD)
                                |
                              eBGP           AS 65002
                                |
                               g1 (GoBGP)
```

Both injectors are in one AS, so `rtr`'s decision reaches the MED step,
and one change of MED flips the winner. The injectors start silent:
every route in the lab comes from a scenario.

![bgp4r-lab in routescope, every session up](images/lab-map.png)

With its images built, it was up in under half a minute. Its six
scenarios each passed, in 3.6 to 8.6 seconds:

![the six scenarios of bgp4r-lab](images/lab-scenarios.png)

Run them on a lab just started. Each checks first that its prefixes are
absent, so a second run fails there.

Each router can be read by hand too. Here `inj1` announces a prefix, and
`rtr`, FRR, BIRD and GoBGP each say what they hold:

```sh
docker exec clab-bgp4r-lab-inj1 ruby -rnet/http -e 'puts Net::HTTP.post(URI("http://127.0.0.1:8080/api/announce"), %q({"prefixes":["10.9.1.0/24"],"med":50}), "X-BGP4R" => "routescope").body'
docker exec clab-bgp4r-lab-rtr ruby -I/app exe/bgp4r-cli -s /run/bgp4r/bgp4rd.sock -c 'show bgp 10.9.1.0/24'
docker exec clab-bgp4r-lab-r1 vtysh -c 'show bgp ipv4 unicast 10.9.1.0/24'
docker exec clab-bgp4r-lab-r3 birdc show route 10.9.1.0/24 all
docker exec clab-bgp4r-lab-g1 gobgp global rib 10.9.1.0/24
```

![one prefix, read on four routers](images/lab-reads.png)

`rtr` lists two paths. The second came back from `r1` with `rtr`'s own
AS in it, so `rtr` keeps it, rules it out (RFC 4271 section 9.1.2) and
prints it without the `*` that marks a valid path.

The lab's `README.md` has the addresses, the images and the reasons for
each choice. `docs/routescope-labs.md` is the design behind all four.

## The tests behind this page

```sh
ruby test/run_feature.rb speaker --list
```

`two_speakers_test.rb` starts `two-speakers` and needs Docker. The
`*_topology_test.rb` files need no Docker: they parse each lab's
topology, load its node files, and hold its scenarios and README to what
the files say. routescope's CI deploys `bgp4r-lab` and runs its six
scenarios on each of its pull requests that is not a draft. bgp4r's `capture` workflow
deploys `bgp4r-lab` and `rr-lab` when a file under `routescope/labs/`
changes.
