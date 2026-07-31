This wiki provides comprehensive information on configuring and using the `pi-webrtc` for video streaming, along with detailed technical insights on encoders, signaling protocols, and recording options.

# Outline
- [Architecture](#architecture)
- [Flags](#flags)
- [Camera Mode](#camera-mode)
  - [V4L2](#v4l2)
  - [Libcamera](#libcamera)
- [Encoding Mode](#encoding-mode)
  - [Hardware (V4L2 H264)](#hardware-v4l2-h264)
  - [Software (H264/VP8/VP9/AV1)](#software-h264vp8vp9av1)
- [Signaling](#signaling)
  - [MQTT](#mqtt)
  - [WHEP](#whep)
  - [WebSocket](#websocket)
- [Recording](#recording)
- [Misc](#misc)
  - [Make Timelapse Video from .jpg Files](#make-timelapse-video-from-jpg-files)
  - [Useful Commands](#useful-commands)
  - [Use the Eclipse Mosquitto debian repository](#use-the-eclipse-mosquitto-debian-repository)

# Architecture

![Raspberry Pi WebRTC Architecture](https://github.com/user-attachments/assets/17e68c46-27f8-4ab3-92af-e3f474b2c03d)

# Flags

The camera control options are fully compatible with official `rpicam-apps`. Just follow the [instructions](https://www.raspberrypi.com/documentation/computers/camera_software.html#camera-control-options).

Available flags for `pi-webrtc`:

| Option              | Default                         | Description |
|---------------------|---------------------------------|-------------|
| `-h`, `--help`      |                                 | Display the help message. |
| `--camera`          | `libcamera:0`                   | Specify the camera using V4L2 or Libcamera. e.g. "libcamera:0" for Libcamera, "v4l2:0" for V4L2 at `/dev/video0`. |
| `--v4l2-format`     | `i420`                          | The input format (`i420`, `yuyv`, `mjpeg`, `h264`) of the V4L2 camera. |
| `--uid`             |                                 | The unique id to identify the device. |
| `--fps`             | `30`                            | Specify the camera frames per second. |
| `--width`           | `640`                           | Set camera frame width. |
| `--height`          | `480`                           | Set camera frame height. |
| `--rotation`        | `0`                             | Set the rotation angle of the camera (0, 90, 180, 270). |
| `--sample-rate`     | `48000`                         | Set the audio sample rate (in Hz). |
| `--no-audio`        | `false`                         | Runs without audio source. |
| `--sharpness`       | `1.0`                           | Adjust the sharpness of the libcamera output in range 0.0 to 15.99. |
| `--contrast`        | `1.0`                           | Adjust the contrast of the libcamera output in range 0.0 to 15.99. |
| `--brightness`      | `0.0`                           | Adjust the brightness of the libcamera output in range -1.0 to 1.0. |
| `--saturation`      | `1.0`                           | Adjust the saturation of the libcamera output in range 0.0 to 15.99. |
| `--ev`              | `0.0`                           | Set the EV (exposure value compensation) in range -10.0 to 10.0. |
| `--shutter`         | `0`                             | Set manual shutter speed in microseconds (0 = auto). |
| `--gain`            | `0.0`                           | Set manual analog gain (0 = auto). |
| `--metering`        | `centre`                        | Metering mode: centre, spot, average, custom. |
| `--exposure`        | `normal`                        | Exposure mode: normal, sport, short, long, custom. |
| `--awb`             | `auto`                          | AWB mode: auto, incandescent, tungsten, fluorescent, indoor, daylight, cloudy, custom. |
| `--awbgains`        | `0,0`                           | Custom AWB gains as comma-separated Red, Blue values. e.g. '1.2,1.5'. |
| `--denoise`         | `auto`                          | Denoise mode: off, cdn_off, cdn_fast, cdn_hq, auto. |
| `--tuning-file`     | `-`                             | Name of camera tuning file to use, omit this option for libcamera default behaviour. |
| `--autofocus-mode`  | `default`                       | Autofocus mode: default, manual, auto, continuous. |
| `--autofocus-range` | `normal`                        | Autofocus range: normal, macro, full. |
| `--autofocus-speed` | `normal`                        | Autofocus speed: normal, fast. |
| `--autofocus-window`| `0,0,0,0`                       | Autofocus window as x,y,width,height. e.g. '0.3,0.3,0.4,0.4'. |
| `--lens-position`   |                                 | Set the lens to a particular focus position, `0` moves the lens to infinity, or `default` for the hyperfocal distance. Leave unset to keep libcamera's own behaviour. |
| `--record-type`     | `both`                          | Recording type: 'video' to record MP4 files, 'snapshot' to save periodic JPEG images, or 'both' to do both simultaneously. |
| `--record-mode`     | `both`                          | Recording mode: 'background' to record continuously, 'on-demand' to record only when triggered via DataChannel, or 'both'. |
| `--record-path`     |                                 | Set the path where background recording video files will be saved. If the value is empty or unavailable, the background recorder will not start. |
| `--record-ondemand-path` |                            | Path for on-demand recordings triggered via DataChannel. Defaults to `${record-path}/on-demand/` if not set. |
| `--file-duration`   | `60`                            | The duration (in seconds) of each video file, or the interval between snapshots. |
| `--jpeg-quality`    | `30`                            | Set the quality of the snapshot and thumbnail images in range 0 to 100. |
| `--peer-timeout`    | `60`                            | The connection timeout (in seconds) after receiving a remote offer. |
| `--hw-accel`        | `false`                         | Enable hardware acceleration by sharing DMA buffers between the decoder, scaler, and encoder to reduce CPU usage. |
| `--no-adaptive`     | `false`                         | Disable WebRTC's adaptive resolution scaling. When enabled, the output resolution will remain fixed regardless of network or device conditions. |
| `--enable-ipc`      | `false`                         | Enable IPC relay using a WebRTC DataChannel, lossy (UDP-like) or reliable (TCP-like) based on client preference. |
| `--ipc-channel`     | `both`                          | IPC channel mode: both, lossy, reliable. |
| `--stun-url`        | `stun:stun.l.google.com:19302`  | Set the STUN server URL for WebRTC. e.g. `stun:xxx.xxx.xxx`. |
| `--turn-url`        |                                 | Set the TURN server URL for WebRTC. e.g. `turn:xxx.xxx.xxx:3478?transport=tcp`. |
| `--turn-username`   |                                 | Set the TURN server username for WebRTC authentication. |
| `--turn-password`   |                                 | Set the TURN server password for WebRTC authentication. |
| `--use-mqtt`        | `false`                         | Use MQTT to exchange sdp and ice candidates. |
| `--mqtt-host`       | `localhost`                     | Set the MQTT server host. |
| `--mqtt-port`       | `1883`                          | Set the MQTT server port. |
| `--mqtt-username`   |                                 | Set the MQTT server username. |
| `--mqtt-password`   |                                 | Set the MQTT server password. |
| `--use-whep`        | `false`                         | Use WHEP (WebRTC-HTTP Egress Protocol) to exchange SDP and ICE candidates. |
| `--http-port`       | `8080`                          | Local HTTP server port to handle signaling when using WHEP. |
| `--use-websocket`   | `false`                         | Enables the WebSocket client to connect to the SFU server. |
| `--use-tls`         | `false`                         | Use TLS for the WebSocket connection. Use it when connecting to a `wss://` URL. |
| `--ws-host`         |                                 | The WebSocket host address of the SFU server. |
| `--ws-room`         |                                 | The room name to join on the SFU server. |
| `--ws-key`          |                                 | The API key used to authenticate with the SFU server. |

> [!IMPORTANT]
> **Breaking change:** `--record-mode` used to select `video` / `snapshot` / `both`. That meaning now belongs to `--record-type`, and `--record-mode` selects `background` / `on-demand` / `both` instead. If you were running `--record-mode=video` or `--record-mode=snapshot`, rename it to `--record-type=`.

> [!NOTE]
> By default, WebRTC may dynamically reduce the streaming `fps`, `width`, or `height` based on network or device performance. However, video recording will always use the specified resolution regardless of adaptive adjustments.

# Camera Mode
There are two ways to read images from the camera. The `V4L2` supports legacy camera modules and USB cameras. Camera module 3 and the latest CSI cameras will be based on `Libcamera`.

## V4L2

By default on modern Raspberry Pi OS, standard USB cameras are automatically recognized as V4L2 devices without any additional configuration in config.txt.

Follow the steps below to find the correct parameters for your pi-webrtc application:

### Step 1: Find your Camera Index
List all available V4L2 devices to identify your camera's video node number (e.g., /dev/videoX):
```
v4l2-ctl --list-devices
```

### Step 2: Check Supported Formats and Resolutions
Query the capabilities of your identified camera (replace X with your actual device index, such as 0 or 2) to see the supported pixel formats, resolutions, and frame rates:
```
v4l2-ctl -d /dev/videoX --list-formats-ext
```

### Step 3: Run pi-webrtc
Pass the gathered hardware capabilities directly into the tool. For example, if your camera is at /dev/videoX and supports YUYV 720p at 60 FPS, execute:
```
/path/to/pi-webrtc --camera=v4l2:X --v4l2-format=yuyv --fps=60 --width=1280 --height=720 ...
```

## Libcamera
This is the Raspberry Pi officially recommended way to read the camera.

Use the default setting `camera_auto_detect=1` in `/boot/firmware/config.txt`. 
In this project, Libcamera only provides the `yuv420` format, and the `--v4l2-format` flags will be disabled.
Since `yuv420` is an uncompressed format, you should check the bandwidth of the CSI/USB interface to ensure the camera can handle high resolution and frame rate images. 
Each MIPI lane provides 1.5 Gbps bandwidth on the Pi 5, but each MIPI lane provides 1 Gbps on earlier models. [[ref](https://datasheets.raspberrypi.com/rpi5/raspberry-pi-5-product-brief.pdf)]

| Interface | 1-lane MIPI (older Pi) | 2-lane MIPI (Pi 4) | 4-lane MIPI (Pi 5) | USB 2.0 | USB 3.0 |
|:--:|:--:|:--:|:--:|:--:|:--:|
| Bandwith | 1 Gbps | 2 Gbps | 6 Gbps | 0.48 Gbps | 5 Gbps |

For example:

YUV 4:2:0 need 12 bits/pixel. 4Kp60 = 3840 x 2160 x 60 x 12 = 5.56 Gbps. 
| Resolution | 4Kp60 | 4Kp30 | 1080p60 | 1080p30 | 
|:--:|:--:|:--:|:--:|:--:|
| Bandwith | 5.56 Gbps | 2.78 Gbps | 1.39 Gbps | 0.70 Gbps | 

# Encoding Mode
The encoder used in WebRTC depends on whether the `--hw-accel` flag is set and the SDP context offered by the client. I recommend running `v4l2-ctl -d /dev/video0 --list-formats-ext` to check which formats your camera supports before specifying the V4L2 source format, allowing you to choose the most suitable encoding mode.

Hardware H264 encoding is only available on the Raspberry Pi 3, 4, and Zero 2. The Raspberry Pi 5 no longer supports the hardware encoder. For other single-board computers, such as Radxa, Odroid, etc., H264 hardware encoding may be supported according to their specifications. However, if their codecs do not implement the V4L2 driver, it is recommended to use [Software encoding](#software-h264vp8vp9av1) instead. The Raspberry Pi codec device files are located at [[ref](https://github.com/raspberrypi/documentation/blob/develop/documentation/asciidoc/computers/camera/v4l2.adoc)]:
| Codec   | Location       |
|---------|----------------|
| decoder | `/dev/video10` |
| encoder | `/dev/video11` |
| scaler  | `/dev/video12` |

## Hardware (V4L2 H264)

`pi-webrtc` only list `H264` codecs in the `SDP` while running with the `--hw-accel` flag.

- For `h264` camera source
  ```bash
  /path/to/pi-webrtc --camera=v4l2:0 --v4l2-format=h264 --fps=30 --width=1280 --height=960 --hw-accel ...
  ```
  ```mermaid
  graph LR
  A(Camera) -- h264 --> B(hw decoder) -- yuv420 --> C(hw scaler) --yuv420--> D(hw encoder) --h264-->E(webrtc client)
  A --h264--> F(mp4)
  ```
  This command grabs the `h264` stream directly from the camera and uses the hardware decoder to convert it to `yuv420`. If WebRTC detects network or device performance issues, the hardware scaler will automatically adjust by scaling down the decoded `yuv420` frame resolution, and vice versa when conditions improve. When the resolution changes, the hardware encoder will be reset to match the new resolution. All frame data is transferred via DMA (zero-copy) between hardware codecs. Furthermore, if the `--record-path` flag is set (enabling recording), the `h264` packets from the camera are directly copied into MP4 files.

- For `mjpeg` camera source
  ```bash
  /path/to/pi-webrtc --camera=v4l2:0 --v4l2-format=mjpeg --fps=30 --width=1280 --height=960 --hw-accel ...
  ```
  ```mermaid
  graph LR
  A(camera) -- mjpeg --> B(hw decoder) -- yuv420 --> C(hw scaler) --yuv420--> D(hw encoder) --h264-->E(webrtc client)
  B --yuv420--> F(openh264) -- h264--> G(mp4)
  ```
  All processes are similar to the `h264` source camera in hardware mode. The main difference is `OpenH264` software encoder will be used in video recording.

- For `i420` camera source
  ```bash
  # use v4l2 camera
  /path/to/pi-webrtc --camera=v4l2:0 --v4l2-format=i420 --fps=30 --width=1280 --height=960 --hw-accel ...

  # use libcamera
  /path/to/pi-webrtc --camera=libcamera:0 --fps=30 --width=1280 --height=960 --hw-accel ...
  ```
  ```mermaid
  graph LR
  A(camera) -- yuv420 --> C(hw scaler) --yuv420--> D(hw encoder) --h264-->E(webrtc client)
  A --yuv420--> F(openh264) -- h264--> G(mp4)
  ```
  This command captures uncompressed `yuv420` from the camera. Since it is uncompressed, the CSI/USB bandwidth may not support high resolution and fps. `i420` is useful when running on a Pi Zero or if CPU usage is excessively high due to many background services. The `OpenH264` software encoder will be used for video recording, but this method is typically chosen because of limited system resources, and the recorder is usually not enabled.

## Software (H264/VP8/VP9/AV1)

`pi-webrtc` will list all `H264`, `VP8`, `VP9` and `AV1` codecs in the `SDP` while running without the `--hw-accel` flag. The encoder used depends on the `SDP` provided by the client. For example, if the client's `SDP` only includes H264, WebRTC will use the `H264` encoder for live streaming. Make sure the client's `SDP` contains the only codec you want to use."

- For `h264` camera source
  ```bash
  /path/to/pi-webrtc --camera=v4l2:0 --v4l2-format=h264 --fps=30 --width=1280 --height=960 ...
  ```
  It's not available in `pi-webrtc`. I didn't implement H264 software decoding.

- For `mjpeg` camera source
  ```bash
  /path/to/pi-webrtc --camera=v4l2:0 --v4l2-format=mjpeg --fps=30 --width=1280 --height=960 ...
  ```
  ```mermaid
  graph LR
  A(camera) -- mjpeg --> B(libyuv) -- yuv420 --> C(libyuv scaler) --yuv420--> D(openh264) --h264-->E(webrtc client)
  B --yuv420--> F(openh264) -- h264--> G(mp4)
  ```
  It's suitable for most devices that do not support the V4L2 hardware encoder. 
  The `mjpeg` frames will be decoded into `yuv420` by `libyuv`. If WebRTC requires a lower resolution for live streaming, the scaling will also be handled by `libyuv`. The recording will use separate instances of the `OpenH264` encoder.

- For `i420` camera source
  ```bash
  # use v4l2 camera
  /path/to/pi-webrtc --camera=v4l2:0 --v4l2-format=i420 --fps=30 --width=1280 --height=960  ...

  # use libcamera
  /path/to/pi-webrtc --camera=libcamera:0 --fps=30 --width=1280 --height=960 ...
  ```
  ```mermaid
  graph LR
  A(camera) -- yuv420 --> C(libyuv scaler) --yuv420--> D(openh264) --h264-->E(webrtc client)
  A --yuv420--> F(openh264) -- h264--> G(mp4)
  ```
  It's suitable for devices do not support the V4L2 hardware encoder, but it provides a very high CSI/USB bandwidth.

# Signaling

## MQTT

![rpi-mqtt](https://github.com/user-attachments/assets/e4081437-6bb6-4b54-aa90-250c9e0828f4)

`pi-webrtc` registers itself with the `MQTT server` at the beginning and waits for the `app client` to send a request to initiate the connection. The diagram below shows how the connection process operates between the `app client`, `MQTT server`, and `pi-webrtc`. Assume that the `--uid=home-pi-5`, and `${mqttId}` is another random UID used to identify each MQTT connection.

```bash
/path/to/pi-webrtc --camera=libcamera:0 \
  --fps=30 \
  --width=1280 \
  --height=960 \
  --use-mqtt \
  --mqtt-host=your.mqtt.cloud \
  --mqtt-port=8883 \
  --mqtt-username=hakunamatata \
  --mqtt-password=Wonderful \
  --uid=home-pi-5 \
  --no-audio
```

```mermaid
sequenceDiagram
Note over pi-webrtc, mqtt server: sub: home-pi-5/sdp/+/offer<br>sub: home-pi-5/ice/+/offer

client--> pi-webrtc: start connecting

Note over client, mqtt server: sub: home-pi-5/sdp/${mqttId}<br>sub: home-pi-5/ice/${mqttId}

client ->> mqtt server: client's SDP
Note over client, mqtt server: pub: home-pi-5/sdp/${mqttId}/offer

mqtt server ->> pi-webrtc: client's SDP

pi-webrtc ->> mqtt server : pi's SDP
Note over pi-webrtc, mqtt server: pub: home-pi-5/sdp/${mqttId}

mqtt server ->> client: pi's SDP

client ->> mqtt server: client's ICE
Note over client, mqtt server: pub: home-pi-5/ice/${mqttId}/offer

mqtt server ->> pi-webrtc: client's ICE

pi-webrtc ->> mqtt server : pi's ICE
Note over pi-webrtc, mqtt server: pub: home-pi-5/ice/${mqttId}

mqtt server ->> client: pi's ICE
client ->pi-webrtc: connected
```

## WHEP

![rpi-whep](https://github.com/user-attachments/assets/6b999188-f97c-4bcb-b081-85fa7c63dcaf)

You can play the video directly using a URL like `https://your.ddns-to-pi.net` by [WHEP player](https://www.npmjs.com/package/@eyevinn/webrtc-player) without server registration. This allows you to stream video like a traditional RTSP/RTMP stream using a simple URL.
Most of web require TLS/SSL, you might need [nginx proxy](https://github.com/TzuHuanTai/RaspberryPi-WebRTC/wiki/Advanced-Settings#whep-with-nginx-proxy). 

```bash
/path/to/pi-webrtc --camera=libcamera:0 \
  --fps=30 \
  --width=1280 \
  --height=960 \
  --use-whep \
  --http-port=8080 \
  --uid=home-pi-5 \
  --no-audio
```

```mermaid
sequenceDiagram
    participant Server as pi-webrtc
    participant Client as WHEP Player

    Client->>Server: client's SDP/ICE
    Note over Client, Server: POST to `https://your.ddns-to-pi.net`
    Server->>Client: pi's SDP/ICE
    Note over Client, Server: 201 Created

    Client->Server: connected
```

## WebSocket

![rpi-sfu](https://github.com/user-attachments/assets/2329c736-8d98-4148-af01-1966bce9af41)

The websocket is designed to connect with a SFU (Selective Forwarding Unit) server.

# Recording

The video files will be recorded every minute, and each video file will generate a snapshot image for preview. If the disk space falls below `400MB`, it will start rotation.

|       | Format  |
|:-----:|:-------:|
| Video | H264    |
| Audio | AAC     |

# Misc

## Make Timelapse Video from .jpg Files

This will create a 30fps MP4 timelapse video from all `.jpg` images under a specific folder, including subfolders.

### 1. Generate the file list

Use `find` and `sed` to recursively list all `.jpg` files and format them in a way that `ffmpeg` expects (`file '...'` per line):

```bash
find /mnt/ext_disk/video/20250509/ -type f -iname "*.jpg" | sort | sed "s/^/file '/; s/$/'/" > file_list.txt
```

> This ensures all files are listed in order and quoted properly (required by `ffmpeg -f concat`).

---

### 2. Create the timelapse video with ffmpeg

```bash
ffmpeg -f concat -safe 0 -i file_list.txt -r 30 -c:v libx264 -pix_fmt yuv420p timelapse.mp4
```

- `-f concat`: Tells ffmpeg to read input from the list file.
- `-safe 0`: Allows using absolute paths.
- `-r 30`: Sets the output frame rate to 30fps.
- `-c:v libx264`: Encodes the video with H.264 codec.
- `-pix_fmt yuv420p`: Ensures compatibility with most players (e.g., browsers, mobile devices).

The result will be saved as `timelapse.mp4` in the current directory.

## Useful Commands

| Command | Description |
|--|--|
| `v4l2-ctl --list-devices` | Show available devices in V4L2. |
| `v4l2-ctl -d /dev/video0 --list-formats-ext` | Show supported formats from devices. Not only the camera but also the codecs. |
| `sudo fdisk -l` | List partition tables to help set up USB disks. |
| `vcgencmd get_camera` | Check whether the camera is detected or not. |

## Use the Eclipse Mosquitto debian repository

Please follow official [Readme.txt](https://repo.mosquitto.org/debian/README.txt) to use the latest mosquitto packages.
