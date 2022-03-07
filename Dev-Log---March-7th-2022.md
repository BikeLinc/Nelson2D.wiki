# March 7th 2022 - Dev Log

### Changes
- Add Render Class
- Add Separate Scene Object Headers
- Add Geometry Struct
- Add PlaneGeometry Struct
- Add Model Struct
- Change Per-Frame Delta Time Calculation
- Fix Some Documentation Typo's

### Log
Most of this log is just housekeeping of engine files and finally implementing the `Geometry` struct and addition of `PlaneGeometry` which is a Plane generating extension of `Geometry`. I am trying to work on making sure the most primitive parts of the engine are as robust as possible because it will make adding 3D support much easier. The next Project to work on is modular shaders and the assignment of their inputs and adding a camera class. I will largely base the class off this OpenGL camera [tutorial](https://learnopengl.com/Getting-started/Camera).