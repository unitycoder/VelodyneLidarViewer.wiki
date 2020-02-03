## TroubleShooting

### Playing PCAP file fails: "Unknown model (33) - unable to parse"

This is old version pcap, not supported. Use more recent recording.

### I'm seeing points at the center (0,0,0)

Those are erroneous points from device
In viewer: Set filter by distance to 1 (or larger value, until nearby points are filtered)
Or, in uber shader, enable DistanceFilter, and set distance value.

  