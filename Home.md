This wiki provides comprehensive information on configuring and using the pi_camera for video streaming, along with detailed technical insights on encoders, signaling protocols, and recording options.

# Outline
- [Flags](https://github.com/TzuHuanTai/RaspberryPi_WebRTC/wiki/Home#flags)
- [Encoders](https://github.com/TzuHuanTai/RaspberryPi_WebRTC/wiki/Home#encoders)
  - [Software H264](https://github.com/TzuHuanTai/RaspberryPi_WebRTC/wiki/Home#software-h264)
  - [Hardware H264](https://github.com/TzuHuanTai/RaspberryPi_WebRTC/wiki/Home#hardware-h264)
  - [VP8](https://github.com/TzuHuanTai/RaspberryPi_WebRTC/wiki/Home#vp8)
  - [VP9](https://github.com/TzuHuanTai/RaspberryPi_WebRTC/wiki/Home#vp9)
  - [AV1](https://github.com/TzuHuanTai/RaspberryPi_WebRTC/wiki/Home#av1)
- [Signaling](https://github.com/TzuHuanTai/RaspberryPi_WebRTC/wiki/Home#signaling)
  - [MQTT](https://github.com/TzuHuanTai/RaspberryPi_WebRTC/wiki/Home#mqtt)
- [Recording](https://github.com/TzuHuanTai/RaspberryPi_WebRTC/wiki/Home#recording)
- [Misc](https://github.com/TzuHuanTai/RaspberryPi_WebRTC/wiki/Home#misc)
  - [Useful Commands](https://github.com/TzuHuanTai/RaspberryPi_WebRTC/wiki/Home#useful-commands)

## Flags
Avaliable flags for `pi_webrtc`.

| Option | Default | Description |
|--------|---------|-------------|
| -h, --help | | Display help information about the available options. |
| --fps | 30 | Set the camera frame rate (frames per second) via V4L2. |
| --width | 640 | Set the camera frame width (in pixels) via V4L2. |
| --height | 480 | Set the camera frame height (in pixels) via V4L2. |
| --rotation_angle | 0 | Set the rotation angle of the frame (0, 90, 180, 270) via V4L2. |
| --device | /dev/video0 | Set the specific camera device file. |
| --uid | | Set the unique identifier for the device. |
| --stun_url | stun:stun.l.google.com:19302 | Set the STUN server URL for WebRTC. Example: `stun:xxx.xxx.xxx`. |
| --turn_url | | Set the TURN server URL for WebRTC. Example: `turn:xxx.xxx.xxx:3478?transport=tcp`. |
| --turn_username | | Set the TURN server username for WebRTC authentication. |
| --turn_password | | Set the TURN server password for WebRTC authentication. |
| --mqtt_port | 1883 | Set the MQTT server port. Default is `1883`. |
| --mqtt_host | localhost | Set the MQTT server host. Default is `localhost`. |
| --mqtt_username | | Set the MQTT server username. |
| --mqtt_password | | Set the MQTT server password. |
| --record_path | | Set the path where recording video files will be saved. If the value is empty or unavailable, the recorder will not start.|
| --hw_accel | | Enable hardware acceleration by sharing DMA buffers between decoder, scaler, and encoder to reduce CPU usage. |
| --v4l2_format | mjpeg | Set the V4L2 input format (i420, mjpeg, h264) if supported by the camera. |

## Encoders
Which encoder will be used depends on both flags setting and the client-side offered `SDP` context.

### Software H264 
### Hardware H264
### VP8
### VP9
### AV1

## Signaling

### MQTT

## Recording

## Misc
Other useful tools, commands, or information not included in this project but potentially useful.

### Useful Commands

| Command | Description |
|--|--|
| `v4l2-ctl --list-devices` | Show available devices in V4L2. |
| `v4l2-ctl -d /dev/video0 --list-formats-ext` | Show supported formats for the camera `/dev/video0`. |
| `sudo fdisk -l` | List partition tables to help set up USB disks. |