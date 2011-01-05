```ruby
 rr =  Orf_route_refresh.new
 rr.afi=1
 rr.safi=1
orf = Prefix_orf.new([
      Prefix_entry.add_and_permit(10,'10.0.0.0/8'),
      Prefix_entry.add_and_permit(20,'20.0.0.0/8'),
      Prefix_entry.add_and_permit(30,'30.0.0.0/8'),
      Prefix_entry.add_and_permit(40,'40.0.0.0/8'),
      Prefix_entry.add_and_permit(50,'50.0.0.0/8'),
 ])
 rr << orf
```
```ruby
ruby-1.9.2-preview3 > rr
 => ORF Route Refresh (5), length: 71
AFI IPv4 (1), SAFI Unicast (1):
BGP::Prefix_orf, 5 entries:
  seq  10    add 10.0.0.0/8 permit
  seq  20    add 20.0.0.0/8 permit
  seq  30    add 30.0.0.0/8 permit
  seq  40    add 40.0.0.0/8 permit
  seq  50    add 50.0.0.0/8 permit 
```
