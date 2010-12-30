# Creating a Prefix Orf:

```ruby
   orf = Prefix_orf.new([
       Prefix_entry.add_and_permit(10,'10.0.0.0/8'),
       Prefix_entry.add_and_permit(20,'20.0.0.0/8'),
       Prefix_entry.add_and_permit(30,'30.0.0.0/8'),
       Prefix_entry.add_and_permit(40,'40.0.0.0/8'),
       Prefix_entry.add_and_permit(50,'50.0.0.0/8'),
     ])
```

**OR**

```ruby
    orf = Prefix_orf.new
    orf << Prefix_entry.add_and_permit(10,'10.0.0.0/8')
    orf << Prefix_entry.add_and_permit(20,'20.0.0.0/8')
    orf << Prefix_entry.add_and_permit(30,'30.0.0.0/8')
    orf << Prefix_entry.add_and_permit(40,'40.0.0.0/8')
    orf << Prefix_entry.add_and_permit(50,'50.0.0.0/8')

```
</br>
</br>
</br>

<pre>

irb> puts orf

BGP::Prefix_orf, 5 entries:
  seq  10    add 10.0.0.0/8 permit
  seq  20    add 20.0.0.0/8 permit
  seq  30    add 30.0.0.0/8 permit
  seq  40    add 40.0.0.0/8 permit
  seq  50    add 50.0.0.0/8 permit
=> nil
</pre>
</br>
</br>

<pre>
irb> puts orf.to_shex
40002d000000000a0000080a000000001400000814000000001e0000081e000000002800000828000000003200000832
=> nil
</pre>