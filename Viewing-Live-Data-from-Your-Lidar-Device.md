# Setup
- Follow connection instructions from the lidar device manual (use LAN cable between PC <> device, WIFI/router connections will cause too many UDP packet drops)

# Viewer Settings
- Disable [ ] Load At Start
- Enable [x] Use Live Streaming
- Make sure you have correct cloud material assigned:
    - If you have NOT enabled [ ] Use Mesh Rendering, use "Velodyne_DX11_Uber.mat"
    - If you have enabled [x] Use Mesh Rendering, use "Velodyne_Mesh_Uber.mat"
- Hit play in Unity