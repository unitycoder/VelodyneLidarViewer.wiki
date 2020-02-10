## TroubleShooting

### Playing PCAP file fails: "Unknown model (xx) - unable to parse"

This is some older version pcap, or not (yet) supported model.
Use more recent recording for the supported devices.

### I'm seeing points around the center (0,0,0)

Those are erroneous or early hitting points from device.<br>
In viewer: Set filter by distance to 1 (or larger value, until nearby points are filtered)<br>
Or, in Velodyne_DX11_Uber or Velodyne_Mesh_Uber-material, enable DistanceFilter, and set distance value (to remove points within range).
