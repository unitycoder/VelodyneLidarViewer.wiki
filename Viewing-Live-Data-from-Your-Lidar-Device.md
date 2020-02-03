# Setup
- Follow connection instructions from the Lidar device manual
- Use LAN cable between PC <> device, WIFI/router connections will cause too many UDP packet drops

# Viewer Settings
- Disable [ ] Load At Start (to not load any local file for viewing)
- Enable [x] Use Live Streaming (to open UDP listener)
- Make sure you have correct cloud material assigned:
    - If you have NOT enabled [ ] Use Mesh Rendering, use "Velodyne_DX11_Uber.mat"
    - If you have enabled [x] Use Mesh Rendering, use "Velodyne_Mesh_Uber.mat"
- Hit play in Unity (and start your lidar device)