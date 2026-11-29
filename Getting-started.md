
This page installs bgp4r and runs one BGP session on your own machine.
`bgp4r-sim` sends 1000 routes to `bgp4rd`, and you look at them with
`bgp4r-cli`. You need no root and no containers, because both ends use
loopback addresses and port 1179.

## Install

bgp4r runs on Ruby 3.3, 3.4 and 4.0. CI tests all three.

**Install from git.** The `bgp4r` gem on rubygems.org dates from 2014. It
has the library but not the daemon, the injector or anything else on this
page. bgp4r needs [bfd4r](https://github.com/jeanmichel-gh/bfd4r), for
BFD, and bfd4r is not on rubygems.org either, so install it first.

```sh
git clone https://github.com/jeanmichel-gh/bfd4r.git
git clone https://github.com/jeanmichel-gh/bgp4r.git
(cd bfd4r && gem build bfd4r.gemspec && gem install ./bfd4r-*.gem)
(cd bgp4r && gem build bgp4r.gemspec && gem install ./bgp4r-*.gem)
```

bgp4r installs six commands:

| Command | What it is |
| --- | --- |
| `bgp4rd` | the BGP daemon |
| `bgp4r-cli` | the daemon's client, with IOS-style commands |
| `bgp4r-sim` | the route injector, with an HTTP API |
| `bgp4r-rtr` | an RPKI cache, which serves VRPs over RTR |
| `bgp4r-bmp` | a BMP station, which writes what routers send as JSON lines |
| `bgp4r` | everything else, as subcommands (below) |

bfd4r installs its own: `bfdd4r`, `bfd4r-cli`, `bfd4r-sim` and
`with-bfdd4r`. This page does not need them.

## Two configuration files

`r1.yml` is the daemon, AS 65000, listening on 127.0.0.1 port 1179. It
expects one neighbor, 127.0.0.2.

```yaml
router_id: 10.0.0.1
as: 65000
local_address: 127.0.0.1
port: 1179
neighbors:
  - address: 127.0.0.2
    as: 65010
```

`sim.yml` is the injector, AS 65010, on 127.0.0.2. It dials the daemon.
When the session comes up, it sends 1000 /24 prefixes from 11.0.0.0.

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
  - generate: { start: 11.0.0.0/24, count: 1000 }
    as_path: [64512]
```

The injector puts its own AS in front of `as_path`, so the routes arrive
with the path `65010 64512`.

## Run them

```sh
bgp4rd -f r1.yml -l r1.log &
bgp4r-sim sim.yml -l sim.log &
```

`bgp4rd` makes its control socket in `$XDG_RUNTIME_DIR/bgp4r/`, and
`bgp4r-cli` finds it there. Ask the daemon what it has:

```sh
bgp4r-cli show bgp summary
bgp4r-cli show bgp
```

![show bgp summary and show bgp](images/getting-started-summary.png)

## Announce a route by hand

`bgp4r-sim` takes orders over HTTP, on 127.0.0.1 port 8080 by default.
A POST needs the header `X-BGP4R: routescope`, which a page from
another site cannot send.

```sh
curl -X POST -H 'X-BGP4R: routescope' \
     -d '{"prefixes":["192.0.2.0/24"],"med":50}' \
     127.0.0.1:8080/api/announce
bgp4r-cli show bgp 192.0.2.0/24
```

![one route announced through the HTTP API](images/getting-started-announce.png)

## Stop them

```sh
kill %1 %2
```

## The library on its own

The programs above are built on the library. This script builds one
UPDATE, prints it, encodes it to wire bytes and decodes those bytes
back.

```ruby
require 'bgp4r'
include BGP

update = Update.new(
  Path_attribute.new(
    Origin.new(:igp),
    As_path.new(65010, 64512),
    Next_hop.new('192.0.2.1'),
    Multi_exit_disc.new(50)
  ),
  Nlri.new('198.51.100.0/24', '203.0.113.0/24')
)

puts update
wire = update.encode

puts Update.new(wire).encode == wire ? "decoded back: same bytes" : "decoded back: different"
```

![the UPDATE, printed and decoded back](images/getting-started-library.png)

Encode, decode and encode again, and the bytes are the same. The
library section of this wiki shows how to build each class.

## Run the tests

The tests are the most complete set of examples there is. Every class
has a unit test that builds it, prints it and checks its wire bytes.
This one is from `test/unit/path_attributes/origin_test.rb`:

```ruby
assert_equal("40010101", Origin.new(:egp).to_shex)
assert_equal("40010101", Origin.new(1).to_shex)
assert_equal("40010101", Origin.new(:origin => 1).to_shex)
assert_equal("Origin (1), length: 1, Flags [T]: igp\n   0x0000:  00",
             Origin.new.to_s(:tcpdump))
```

Run them from the folder you cloned. You need plain `ruby`, without
Bundler.

```sh
cd bgp4r
ruby test/run_unit.rb
```

There are three tiers. Measured on 2026-11-18, on the lab VM:

| Tier | What it needs | Files | Tests | Time |
| --- | --- | ---: | ---: | --- |
| unit | Ruby | 172 | 4001 | 27 s |
| functional | a loopback socket | 18 | 251 | about a minute |
| lab | FRR, GoBGP, Docker or root | 35 | | per group |

Every test file is tagged with the BGP feature it tests. So you can
list and run the tests for one feature, such as EVPN:

```sh
ruby test/run_feature.rb                 # every feature
ruby test/run_feature.rb evpn --list     # its files, and what each needs
ruby test/run_feature.rb evpn --unit     # its unit tests
```

![the tests listed and run by feature](images/getting-started-tests.png)

[`docs/running-tests.md`](https://github.com/jeanmichel-gh/bgp4r/blob/master/docs/running-tests.md)
has every feature and the lab groups.

## The `bgp4r` command

| Subcommand | What it does |
| --- | --- |
| `bgp4r sim` | runs the injector; the same as `bgp4r-sim` |
| `bgp4r routegen` | sends one generated range to a peer, then exits |
| `bgp4r console` | an irb prompt with bgp4r loaded, to open sessions by hand |
| `bgp4r capture` | decodes BGP from an interface or a pcap file |
| `bgp4r lab new` | copies a lab topology into a folder of your own |
| `bgp4r version` | prints the version |

Every command takes `--help`.

## Next

- [[How the pieces fit]]: the library, the daemon and the injector, and
  where routescope comes in.
- [`docs/daemon.md`](https://github.com/jeanmichel-gh/bgp4r/blob/master/docs/daemon.md):
  everything `bgp4rd` and `bgp4r-sim` take.
