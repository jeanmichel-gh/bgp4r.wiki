# Capture

`bgp4r capture` reads BGP off the wire, or out of a pcap file, and prints
one JSON line per BGP message: its flow, a summary, its octets, each
field with its byte offset, the message decoded, and anything wrong with
it. It is what the routescope console runs to show a bgp4r lab's
packets, and it works on any capture of any router.

The unit is a **message**, not a frame. BGP runs over TCP, so one
message may arrive in two frames and one frame may hold two messages.
The capture puts each direction back together and cuts the messages out
of it.

## Live

tcpdump does the capturing, so it needs root, and `bgp4r capture` reads
what it writes. Here it watches the two programs of [[Getting started]],
`bgp4rd` on port 1179 and the injector, while the injector announces one
route and withdraws it:

```sh
sudo tcpdump -i lo -U -w - 'tcp port 1179' | bgp4r capture -r - | jq -c '.capture // (.packet | [.seq, .flow, .summary, .errors])'
```

![a session captured live](images/capture-live.png)

The first line says what was captured. Then one line per message, in
the order they were seen: the two OPENs, the KEEPALIVEs, and the two
UPDATEs.

| Flag | Does |
| --- | --- |
| `-i IFACE` | capture on an interface, with tcpdump; `eth0` by default |
| `-f EXPR` | tcpdump's filter; `tcp port 179` by default |
| `-r FILE` | read a pcap file instead; `-` reads standard input |
| `-c N` | stop after N messages |

`sudo bgp4r capture -i lo -f 'tcp port 1179'` does the same in one
command, when `bgp4r` is on root's path.

## A pcap file

A file needs no root. Record one with tcpdump, or take one from
Wireshark or a router:

```sh
sudo tcpdump -i lo -U -w bgp.pcap 'tcp port 1179'
bgp4r capture -r bgp.pcap
```

Each `packet` line has:

| Key | Is |
| --- | --- |
| `seq`, `time` | its number in the capture, and when it was seen |
| `flow` | the direction, `src:port > dst:port` |
| `length`, `hex` | the message's own octets |
| `summary` | one line, such as `OPEN AS 65010 holdtime 90s id 10.0.0.2` |
| `fields` | every field, with its offset and length in the message, nested |
| `decoded` | the message as [[Messages]] prints it |
| `errors` | what is wrong, and whose fault it is |
| `as_octets`, `as_octets_from` | on an UPDATE: whether its AS numbers are 2 or 4 octets, and how that was learnt |

One UPDATE, field by field:

```sh
bgp4r capture -r bgp.pcap | jq -r 'select(.packet.seq == 7) | .packet | .summary, "AS numbers: \(.as_octets) octets, from the \(.as_octets_from)"'
bgp4r capture -r bgp.pcap | jq -r 'select(.packet.seq == 7) | .packet.fields[] | "\(.offset)\t\(.length)\t\(.name): \(.show)", (.children[]? | "\(.offset)\t\(.length)\t  \(.name): \(.show)")'
```

![one UPDATE, field by field, with byte offsets](images/capture-update.png)

Every octet of a message belongs to a field, so a viewer can light up the
bytes of a field, or the field of a byte.

## What `errors` says

`errors` holds three kinds of entry, and the wording says which:

- **`the sender got this wrong: ...`** is a finding of RFC 7606, as in
  [[Protocol testing]]: the message is malformed.
- **`bgp4r could not decode this: ...`** is bgp4r's own gap: something it
  has no code for. The octets are still there.
- The rest are about framing: a Length below 19, a Marker that is not
  all ones, a frame cut short.

A message that bgp4r cannot read is printed all the same, with its
fields and its hex. Nothing is dropped.

## AS numbers, 2 or 4 octets

An UPDATE does not say how big its AS numbers are; the session does.
RFC 6793 section 3: they are 4 octets when both OPENs carried the 4-octet
AS capability. So the capture notes each connection's OPENs, and reads
its UPDATEs to match: `as_octets_from` is `open`.

A capture that starts after the OPENs, on a session already up, has not
seen them. It reads each UPDATE with 4 octets, then with 2, and keeps
the reading with fewer findings. `as_octets_from` is then `guess`. A
real fault is still reported, since neither reading clears it.

## In a script

`require 'bgp/capture'` gives the same pieces the command uses:

```ruby
require 'bgp4r'
require 'bgp/capture'
include BGP::Capture

reader = Pcap::Reader.new(File.open('bgp.pcap', 'rb'))
link = Dissect::LINKS[reader.link]
stream, sessions = Stream.new, Sessions.new

reader.each do |rec|
  stream.push(Dissect.segment(rec.data, :link => link)).each do |msg|
    sessions.saw(msg.flow, msg.octets)
    d = Dissect.message(msg.octets, :as4byte => sessions.as4byte(msg.flow))
    puts "#{rec.time.strftime('%T.%L')}  #{msg.flow}  #{d.summary}"
  end
end
```

![reading a pcap file from a script](images/capture-script.png)

| Piece | Does |
| --- | --- |
| `Pcap::Reader` | reads a pcap file: Ethernet, Linux cooked or raw IP, either byte order |
| `Dissect.segment` | a frame down to its TCP payload and flow |
| `Stream` | puts each direction back together and cuts out the messages |
| `Sessions` | each connection's AS number size, from its OPENs |
| `Dissect.message` | one message: summary, fields, decoded, errors |

## In routescope

The routescope console runs `bgp4r capture -i IFACE` in a container of
its own, on a lab node's interface, and shows the lines in its capture
pane. [[Labs]] has the labs.

## The tests behind this page

```sh
ruby test/run_feature.rb capture --list
```

`test/unit/capture/` builds pcap files from known messages and checks
each line: the framing in `stream_test.rb`, the fields in
`dissect_test.rb`, the command in `cli_test.rb`, and the AS number size
in `as4_test.rb`.
