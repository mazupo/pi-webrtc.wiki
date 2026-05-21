# Outline
- [Broadcasting a Live Stream to 1,000+ Viewers via SFU](#broadcasting-a-live-stream-to-1000-viewers-via-sfu)
- [Using the V4L2 Driver](#using-the-legacy-v4l2-driver)
- [Running as a Linux Service](#running-as-a-linux-service)
- [Recording](#recording)
- [Two-way Audio Communication](#two-way-audio-communication)
- [Two-way DataChannel Messaging](#two-way-datachannel-messaging)
- [Stream AI or Any Custom Feed to a Virtual Camera](#stream-ai-or-any-custom-feed-to-a-virtual-camera)
- [WHEP with Nginx proxy](#whep-with-nginx-proxy)
- [Using the WebRTC Camera in Home Assistant](#using-the-webrtc-camera-in-home-assistant)

# Broadcasting a Live Stream to 1,000+ Viewers via SFU

![SFU Cloud Service](https://github.com/user-attachments/assets/e41bcd7b-7c84-4837-88c2-820b20c094d4)

Use a WebSocket connection to the SFU server to let your Raspberry Pi broadcast a video stream to up to **1,000+ concurrent viewers**, with better scalability.

### Free Testing Servers

| Host                      | API Key           |
| ------------------------- | ----------------- |
| `free1-api.picamera.live` | `APIz3LVTsM2bmNi` |
| `free2-api.picamera.live` | `APImt9NH3jmLvVW` |
| `free3-api.picamera.live` | `APIYaoxAY73uY46` |

⚠️ Each testing server supports up to 100 concurrent connections, with a monthly limit of 5,000 minutes and 50 GB total data transfer shared by all users.
For a dedicated environment, contact: `tzu.huan.tai@gmail.com`.

### 1. Run on Raspberry Pi

```bash
/path/to/pi-webrtc --camera=libcamera:0 \
    --fps=30 \
    --width=1920 \
    --height=1080 \
    --uid=your-display-name \
    --use-websocket \
    --use-tls \
    --ws-host=free1-api.picamera.live \
    --ws-key=APIz3LVTsM2bmNi \
    --ws-room=the-room-name
```

> `--uid`: unique user ID for the publisher (e.g. "camera123")    
> `--ws-room`: shared room name for publisher/viewers

### 2. View the Stream, anyone can join the room via:

- [`picamera.js`](https://github.com/TzuHuanTai/picamera.js?tab=readme-ov-file#watch-videos-via-the-sfu-server)
- Web demo: [https://app.picamera.live/room](https://app.picamera.live/room)

# Using the V4L2 Driver

1. Modify `/boot/firmware/config.txt`:
    ```ini
    # camera_auto_detect=1  # Default setting
    camera_auto_detect=0    # Turn off default libcamera
    start_x=1               # Includes additional codecs
    gpu_mem=128             # Adjust based on resolution (256MB for 1080p). The option is not valid for bookworm.
    ```

> [!TIP]
> **Not sure whether to use V4L2 or Libcamera?**<br/>
> V4L2 is typically used with older or generic USB cameras that don’t require special drivers. Most USB cameras will be detected as V4L2 devices by default. In contrast, Camera Module v3 only works with Libcamera. If you're unsure, start with Libcamera.

2. Run command with `--camera=v4l2:0` for V4L2 camera at `/dev/video0`, 
    e.g. 
    ```bash
    ./pi-webrtc --camera=v4l2:0 \
        --uid=your-custom-uid \
        --v4l2-format=mjpeg \
        --fps=30 \
        --width=1280 \
        --height=960 \
        --hw-accel \
        --no-audio \
        --use-mqtt \
        --mqtt-host=your.mqtt.cloud \
        --mqtt-port=8883 \
        --mqtt-username=hakunamatata \
        --mqtt-password=Wonderful
    ```

> [!CAUTION]
> When setting 1920x1080 with the legacy V4L2 driver, the hardware decoder firmware may adjust it to 1920x1088, while the ISP/encoder remains at 1920x1080 on the 6.6.31 kernel. This may cause memory out-of-range issues. Setting 1920x1088 resolves this issue.

# Running as a Linux Service

## 1. Run `pulseaudio` as system-wide daemon [[ref]](https://www.freedesktop.org/wiki/Software/PulseAudio/Documentation/User/SystemWide/):

* Install `pulseaudio`
    ```bash
    sudo apt install pulseaudio
    ```
* Create a service file `/etc/systemd/system/pulseaudio.service`
    ```bash
    sudo nano /etc/systemd/system/pulseaudio.service
    ```
* Copy the following content:
    ```ini
    [Unit]
    Description= Pulseaudio Daemon
    After=rtkit-daemon.service systemd-udevd.service dbus.service

    [Service]
    Type=simple
    ExecStart=/usr/bin/pulseaudio --system --disallow-exit --disallow-module-loading
    Restart=always
    RestartSec=10

    [Install]
    WantedBy=multi-user.target
    ```
* Run the command to add a `autospawn = no` in the client config
    ```bash
    echo 'autospawn = no' | sudo tee -a /etc/pulse/client.conf > /dev/null
    ```
* Add root to the pulse group, enable the service and reboot
    ```bash
    sudo adduser root pulse-access
    sudo systemctl enable pulseaudio.service
    sudo reboot
    ```

## 2. In order to run `pi-webrtc` and ensure it starts automatically on reboot:

* Create a service file `/etc/systemd/system/pi-webrtc.service`
    ```bash
    sudo nano /etc/systemd/system/pi-webrtc.service
    ```
* Modify `WorkingDirectory` and `ExecStart` to your settings:
    ```ini
    [Unit]
    Description= The p2p camera via webrtc.
    After=network-online.target pulseaudio.service

    [Service]
    Type=simple
    WorkingDirectory=/path/to
    ExecStart=/path/to/pi-webrtc --camera=libcamera:0 --fps=30 --width=1280 --height=960 --uid=your-uid --hw-accel --use-mqtt --mqtt-host=example.s1.eu.hivemq.cloud --mqtt-port=8883 --mqtt-username=hakunamatata --mqtt-password=wonderful
    Restart=always
    RestartSec=10

    [Install]
    WantedBy=multi-user.target
    ```
* Enable and start the Service
    ```bash
    sudo systemctl daemon-reload
    sudo systemctl enable pi-webrtc.service
    sudo systemctl start pi-webrtc.service
    ```

# Recording

## Using a USB Drive for Recording

1. Identify your USB drive path (e.g., `/dev/sda1`):
    ```bash
    sudo fdisk -l
    ```

2. Automatically mount the USB drive to `/mnt/ext_disk` using `autofs`:  
   [Reference: Gentoo Wiki](https://wiki.gentoo.org/wiki/AutoFS)
    ```bash
    sudo apt-get install autofs
    echo '/- /etc/auto.usb --timeout=5' | sudo tee -a /etc/auto.master > /dev/null
    echo '/mnt/ext_disk -fstype=auto,nofail,nodev,nosuid,noatime,async,umask=000 :/dev/sda1' | sudo tee -a /etc/auto.usb > /dev/null
    sudo systemctl restart autofs
    ```

3. Run the application with `--record-path` pointing to the mounted directory:
    ```bash
    /path/to/pi-webrtc ... --record-path=/mnt/ext_disk/video
    ```

---

## Using Virtual Disk File for Recording (No USB Required)

If you don't have a USB drive, you can allocate a portion of disk space as a virtual drive using a disk image file:

1. Create a 16GB image file (you can adjust the size if needed):
    ```bash
    dd if=/dev/zero of=/home/pi/16gb.img bs=1M count=16384
    ```

2. Format the image file as ext4:
    ```bash
    mkfs.ext4 /home/pi/16gb.img
    ```

3. Mount the image file to a local folder:
    ```bash
    mkdir -p /home/pi/limited_folder
    sudo mount -o loop /home/pi/16gb.img /home/pi/limited_folder
    ```

4. Set write permissions:
    ```bash
    sudo chmod 777 /home/pi/limited_folder
    ```

5. Run the application with `--record-path` pointing to the mounted folder:
    ```bash
    /path/to/pi-webrtc ... --record-path=/home/pi/limited_folder/
    ```

6. **(Optional)** Auto-mount the image at boot by editing `/etc/fstab`:
    ```bash
    sudo nano /etc/fstab
    ```

    Add the following line at the end of the file:
    ```
    /home/pi/16gb.img  /home/pi/limited_folder  ext4  loop,noatime  0  2
    ```

> [!CAUTION]
> Be careful when editing `/etc/fstab`. A mistake could prevent your system from booting properly. Always test the mount manually first.

# Two-way Audio Communication

Please run [`pulseaudio`](#1-run-pulseaudio-as-system-wide-daemon-ref) in background and remove the `--no-audio` flag.

a microphone and speaker need to be added to the Pi. It's easier to plug in a USB mic/speaker. If you want to use GPIO, please follow the link below.

## Microphone

Please see this [link](https://learn.adafruit.com/adafruit-i2s-mems-microphone-breakout/raspberry-pi-wiring-test) for instructions on wiring and testing your Pi.

## Speaker

You can use the [link](https://learn.adafruit.com/adafruit-max98357-i2s-class-d-mono-amp/raspberry-pi-wiring) for instructions on setting up a speaker on your Pi.

# Two-way DataChannel Messaging

This architecture supports for AI event notifications, sensor inputs, or remote control commands between browser and Raspberry Pi. It works with both `--use-mqtt` and `--use-websocket`, and you can configure the `--ipc-channel` mode as either `lossy` or `reliable`.

> [!NOTE]
> When using `--use-websocket` to connect through the SFU server, messages will be broadcast to all participants in the same room.
> ![image](https://github.com/user-attachments/assets/cf88cd29-3717-4178-9e6b-f2f3ce9a0270)

- Start `pi-webrtc` with the `--enable-ipc` flag to enable IPC relay over the DataChannel:
    ```bash
    /path/to/pi-webrtc --camera=libcamera:0 --fps=30 ... --enable-ipc
    ```

- Run the [unix_socket_client.py](https://github.com/TzuHuanTai/RaspberryPi-WebRTC/blob/main/examples/unix_socket_client.py) example on Pi to:
    ```bash
    python ./examples/unix_socket_client.py
    ```
    - Logs all messages sent/received via `pi-webrtc`.
    - The script continuously sends "**ping from client**" messages through the Unix socket.

- On the client side, picamera.js handles messaging via:
    - `onMessage()` – receive messages from the Pi
    - `sendMessage()` – send messages to the Pi

    See: [Send message for IPC via DataChannel](https://www.npmjs.com/package/picamera.js#send-message-for-ipc-via-datachannel), or try it on [picamera-web](http://app.picamera.live/)

# Stream AI or Any Custom Feed to a Virtual Camera

Sometimes we need to enhance images, run AI recognition, or apply preprocessing before streaming the video to the client. In such cases, virtual cameras are extremely useful.

The idea is to read the raw video stream from /dev/video0 (or another input), process the frames, and output the result to a [V4L2 loopback](https://github.com/umlaeute/v4l2loopback) device such as `/dev/videoX`.

1. Install required packages
    ```bash
    sudo apt install v4l2loopback-dkms libopencv-dev python3-opencv python3-picamera2 ffmpeg
    ```

2. Create a virtual v4l2 device on `/dev/video8`
    ```bash
    sudo modprobe v4l2loopback devices=1 video_nr=8 card_label=ProcessedCam max_buffers=4 exclusive_caps=1
    ```

3. Create python virtual env,
    ```bash
    python -m venv --system-site-packages ~/venv
    ```

4. Actveate env and install required packages
    ```bash
    source ~/venv/bin/activate
    pip install --upgrade pip
    pip install wheel 
    pip install rpi-libcamera picamera2 opencv-python
    ```

5. Run the virtual camera

    Use Libcamera to output a YUV420 (I420) format stream to the virtual device.
See the [virtual_cam.py](https://github.com/TzuHuanTai/RaspberryPi-WebRTC/blob/main/examples/virtual_cam.py) example, which creates `/dev/video16`.

    ```bash
    python virtual_cam.py --width 1280 --height 720 --camera-id 0 --virtual-device /dev/video8
    ```

- Run `pi-webrtc`

    Read from the virtual device `/dev/video16` with the correct format:

    ```bash
    /path/to/pi-webrtc --camera=v4l2:8 --fps=30 --width=1280 --height=720 --v4l2-format=i420 ...
    ```

> [!TIP]
> **Need to stream the same camera source to multiple clients with different pi-webrtc instances?**<br>
> You can create multiple virtual cameras from the same processed source and stream each one independently. See the [yolo_cam.py](https://github.com/TzuHuanTai/RaspberryPi-WebRTC/blob/main/examples/yolo_cam.py) example to output multiple V4L2 loopback devices.

# WHEP with Nginx proxy

Browsers require WebRTC connections to be built only when the website is served over `https`, so `pi-webrtc` also needs to be served over `https`. Below is an `nginx.conf` example using **DDNS** and **Let's Encrypt**, assuming your `pi-webrtc` is running with the `--http-port=8080` flag and the hostname is `example.ddns.net`.

⚠️ Don't forget to set up port forwarding to map public port 443 to your Raspberry Pi.

- Example `nginx.config`:
    ```nginx
    http {
        gzip on;
        sendfile on;
        tcp_nopush on;
        types_hash_max_size 2048;

        include /etc/nginx/mime.types;
        default_type application/octet-stream;
        ssl_protocols TLSv1 TLSv1.1 TLSv1.2 TLSv1.3;

        access_log /var/log/nginx/access.log;

        server {
            listen *:443 ssl;
            listen [::]:443 ssl;
            server_name example.ddns.net;

            ssl_certificate /etc/letsencrypt/live/example.ddns.net/fullchain.pem;
            ssl_certificate_key /etc/letsencrypt/live/example.ddns.net/privkey.pem;

            location / {
                proxy_pass http://127.0.0.1:8080;
                proxy_http_version 1.1;
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header X-Forwarded-Proto $scheme;
            }
        }
    }
    ```

- Run program
    ```bash
    /path/to/pi-webrtc --camera=libcamera:0 \
        --uid=home-pi-5 \
        --fps=30 \
        --width=2560 \
        --height=1440 \
        --use-whep \
        --http-port=8080 \
        --no-audio
    ```

- Play the stream via your `https://example.ddns.net/` url in [demo](https://webrtc.player.eyevinn.technology/) whep player

    ![image](https://github.com/user-attachments/assets/c7052cdb-87fe-4117-8b98-7a970005f98b)
# Using the WebRTC Camera in Home Assistant

This guide will walk you through setting up `WebRTC Camera` in Home Assistant and streaming live video using `pi-webrtc` on a Raspberry Pi.

### 1. Prepare the Environment

- Follow the official guide to install Home Assistant: [Home Assistant Installation Guide](https://www.home-assistant.io/installation/)

### 2. Install HACS (Home Assistant Community Store)

- HACS allows you to install community-developed integrations like WebRTC Camera.

- Follow the official HACS installation guide: [How to Install HACS](https://www.home-assistant.io/blog/2024/08/21/hacs-the-best-way-to-share-community-made-projects/#how-to-install)

  ![Screenshot 2025-02-03 043025](https://github.com/user-attachments/assets/d28abff7-53d0-43d3-b225-7305c54a800e)

### 3. Install WebRTC Camera via HACS

- Go to `Home Assistant` → `HACS` → `Integrations` → Search for `WebRTC Camera`.

- Restart Home Assistant after installation.

  ![Screenshot 2025-02-03 043256](https://github.com/user-attachments/assets/17994718-f222-42e7-a0a7-531992bcbb34)

### 4. Integrate WebRTC Camera in Home Assistant

- Go to `Settings` → `Devices & Services` → click `Add Integration`.

  ![Screenshot 2025-02-03 045243](https://github.com/user-attachments/assets/d8ba49e6-7de3-4144-88f7-3f066f4ed393)

### 5. Run `pi-webrtc` on Raspberry Pi

- Use HTTP signaling `pi-webrtc` and execute the following command to start streaming video:
    ```bash
    /path/to/pi-webrtc --camera=libcamera:0 \
        --uid=home-pi-4b \
        --fps=30 \
        --width=1280 \
        --height=720 \
        --use-whep \
        --http-port=8080
    ```
- The output URL will be exposed on port `8080`, e.g., `http://192.168.4.35:8080`.

### 6. Display WebRTC Video in Home Assistant Dashboard

- Go to `Dashboard` → Click `Edit Dashboard` → `Add Card`  → Select `WebRTC Camera`

  ![Screenshot 2025-02-03 043403](https://github.com/user-attachments/assets/5bc68138-d5a2-481e-a187-0d845aeca463)

- Enter the URL in the configuration and save:

  ```yaml
  type: custom:webrtc-camera
  url: webrtc:http://192.168.4.35:8080
  ```

  ![Screenshot 2025-02-03 043600](https://github.com/user-attachments/assets/87d61efc-7107-41a0-bcb9-12378a904021)