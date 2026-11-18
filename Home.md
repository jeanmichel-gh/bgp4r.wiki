# bgp4r

**bgp4r** is BGP written in Ruby. It began as a library for building and
parsing BGP messages, where every message, attribute, NLRI and capability
is a Ruby class. It is now a set of tools built on that library.

- **The library** builds any BGP message object by object, encodes it to
  the wire and decodes it back. It covers IPv4 and IPv6, labeled unicast,
  L3VPN, RT-Constrain, EVPN, Flow Spec, MCAST-VPN and BGP-LS.
- **`bgp4rd`** is a BGP daemon. It has a RIB, a decision process and a
  FIB. It can be a route reflector, an L3VPN PE and a BGP-LS Producer.
  You configure it with set lines and drive it through a control API or
  `bgp4r-cli`.
- **`bgp4r-sim`** is an injector. It holds sessions and sends routes in
  bulk, generated or by hand, when its HTTP API asks.
- **Testing tools** let a script act as a peer that sends exactly what
  you want, malformed messages, faults and replays included, and check
  how the device under test answers.
- **`bgp4r capture`** decodes BGP from a live interface or a pcap file.
- **Tests**: about 4000 unit tests, functional tests on loopback, and
  lab tests against FRR and GoBGP. Each file is tagged with the BGP
  feature it tests, so the tests are also a reference: they show how to
  build every class and what each one puts on the wire.
- **Labs** run all of this in containers, alone or against FRR, BIRD and
  GoBGP. The [routescope](https://github.com/jeanmichel-gh/routescope)
  console sees and drives every node.

![bgp4rd answering bgp4r-cli](images/getting-started-summary.png)

## Where to start

- New to bgp4r: [[Getting started]] has a session with 1000 routes on
  your own machine in five minutes.
- The contents are in the sidebar.

## This wiki and `docs/`

This wiki is the user guide. The design documents and the RFC detail
are in the repository's
[`docs/`](https://github.com/jeanmichel-gh/bgp4r/tree/master/docs), and
each page links to them. Every example in this wiki was run against the
code before it went in.

Each page ends with **the tests behind it**: the test files for its
feature, which you can read as more examples and run to check.

The wiki of 2011 and 2012 is in this wiki's git history.
