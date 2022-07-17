### HDRP Support?
- Check https://github.com/unitycoder/VelodyneLidarViewer/issues/5

### Velodyne site sample files do not work?
- These files are from 2014/2015, they are older file format version https://velodynelidar.com/downloads/ (if you need to view these samples files, should use their own viewer, it probably supports that old deprecated format)
- All the new files recorded with current hardware should work fine

### Does this support new iPad Lidar?
- No, and it won't be supported with this plugin.

### Points are not visible/rendering?
- If using HDRP: Custom pass must be enabled on Camera
- If they are visible in scene, but not in Game View and its HDRP : Custom pass must be enabled on Camera