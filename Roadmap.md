- [Releases](#released)
- [In Development](#in-development)
- [Future Plans](#future)

# Released
## 1.0 Sparrow - Camera Essentials
A simple version of the camera, requiring a fair amount of hand-holding.

- [v1.0 Sparrow Download](https://github.com/jdpdev/birbcam/releases/tag/v1.0)

# In Development
## 2.0 Robin - Birbvision
Add bird identification through machine learning library.

- [v2.0-beta Robin Development Branch](https://github.com/jdpdev/birbcam/tree/v2.0-beta)
- [v2.0-beta Robin Download](https://github.com/jdpdev/birbcam/releases/tag/v2.0-beta)

# Future
## 3.0 ???
The goal for v3.0 is a major restructuring of the architecture to uncouple the essential app from Raspberry Pi internals to allow porting to other environments, and to allow using different camera interfaces.

- Extract RasPi-specific code from app loop and re-locate into own module
- Extract photo-saving code and re-locate into own module
  - Save to disk
  - Save to network
- Add configurations to allow for module switching the above
- Investigate gPhoto for external camera control

## 3.1
- Export video to stream
- Take video clips instead of single images