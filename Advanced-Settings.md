# Outline
- [Using the Legacy V4L2 Driver](https://github.com/TzuHuanTai/RaspberryPi_WebRTC/wiki/Advanced-Settings#using-the-legacy-v4l2-driver)
- [Run as Linux Service](https://github.com/TzuHuanTai/RaspberryPi_WebRTC/wiki/Advanced-Settings#run-as-linux-service)
- [Recording](https://github.com/TzuHuanTai/RaspberryPi_WebRTC/wiki/Advanced-Settings#recording)
- [Two-way communication](https://github.com/TzuHuanTai/RaspberryPi_WebRTC/wiki/Advanced-Settings#two-way-communication)

# Using the Legacy V4L2 Driver

* For Libcamera users (e.g., Camera Module 3), skip this step and add `--use_libcamera` to your command.
* For V4L2 users, modify `/boot/firmware/config.txt` to enable the legacy driver:
    ```ini
    # camera_auto_detect=1  # Default setting
    camera_auto_detect=0    # Read camera by v4l2
    start_x=1               # Enable hardware-accelerated
    gpu_mem=128             # Adjust based on resolution; use 256MB for 1080p and higher.
    ```

> [!TIP]
> **How do I know if I should choose V4L2 or Libcamera for my camera?**<br/>
> V4L2 is typically used with older cameras that don’t require specific drivers. Libcamera supports newer official Raspberry Pi Camera Modules, like Camera Module 3. If you are unsure, start with **Libcamera**.

Here is a example command for V4L2 camera:
```bash
./pi_webrtc --device=/dev/video0 --v4l2_format=h264 --fps=30 --width=1280 --height=960 --hw_accel --no_audio --mqtt_host=your.mqtt.cloud --mqtt_port=8883 --mqtt_username=hakunamatata --mqtt_password=Wonderful --uid=your-custom-uid
```

> [!CAUTION]
> When setting 1920x1080 with the legacy V4L2 driver, the hardware decoder firmware may adjust it to 1920x1088, while the ISP/encoder remains at 1920x1080 on the 6.6.31 kernel. This may cause memory out-of-range issues. Setting 1920x1088 resolves this issue.

# Run as Linux Service

## 1. Run `pulseaudio` as system-wide daemon [[ref]](https://www.freedesktop.org/wiki/Software/PulseAudio/Documentation/User/SystemWide/):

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
* Add root to the pulse group
    ```bash
    sudo adduser root pulse-access
    ```
* Enable and start the Service
    ```bash
    sudo systemctl daemon-reload
    sudo systemctl enable pulseaudio.service
    sudo systemctl start pulseaudio.service
    ```

## 2. In order to run `pi_webrtc` and ensure it starts automatically on reboot:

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
    ExecStart=/path/to/pi_webrtc --use_libcamera --fps=30 --width=1280 --height=960 --hw_accel --mqtt_host=example.s1.eu.hivemq.cloud --mqtt_port=8883 --mqtt_username=hakunamatata --mqtt_password=wonderful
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

* Find out where is your usb drive path, it might be `/dev/sda1`:
    ```
    sudo fdisk -l
    ```
* To mount the `/dev/sda1` USB disk at `/mnt/ext_disk` automatically when detected [[ref]](https://wiki.gentoo.org/wiki/AutoFS):
    ```bash
    sudo apt-get install autofs
    echo '/- /etc/auto.usb --timeout=5' | sudo tee -a /etc/auto.master > /dev/null
    echo '/mnt/ext_disk -fstype=auto,nofail,nodev,nosuid,noatime,umask=000 :/dev/sda1' | sudo tee -a /etc/auto.usb > /dev/null
    sudo systemctl restart autofs
    ```
* Add `--record_path` followed by the path to the disk, as shown in the command below.
    ```bash
    /path/to/pi_webrtc ... --record_path=/mnt/ext_disk/video
    ```

# Two-way communication

a microphone and speaker need to be added to the Pi. It's easier to plug in a USB mic/speaker. If you want to use GPIO, please follow the link below.

## Microphone

Please see this [link](https://learn.adafruit.com/adafruit-i2s-mems-microphone-breakout/raspberry-pi-wiring-test) for instructions on wiring and testing your Pi.

## Speaker

You can use the [link](https://learn.adafruit.com/adafruit-max98357-i2s-class-d-mono-amp/raspberry-pi-wiring) for instructions on setting up a speaker on your Pi.
