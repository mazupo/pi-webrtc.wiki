> [!IMPORTANT]
> **The documentation has moved into the repository.**
> It now lives under [`docs/`](https://github.com/TzuHuanTai/RaspberryPi-WebRTC/tree/main/docs),
> where it is versioned with the code — the docs you read on a release tag describe that
> release, not whatever `main` happens to be doing.
>
> This wiki is no longer updated.

# → [Documentation](https://github.com/TzuHuanTai/RaspberryPi-WebRTC/tree/main/docs)

| Page | Covers |
|---|---|
| [Configuration](https://github.com/TzuHuanTai/RaspberryPi-WebRTC/blob/main/docs/CONFIGURATION.md) | Every command-line flag, the YAML config file |
| [Camera and Encoding](https://github.com/TzuHuanTai/RaspberryPi-WebRTC/blob/main/docs/CAMERA_AND_ENCODING.md) | Libcamera, libargus, V4L2, hardware and software encoding |
| [Signaling](https://github.com/TzuHuanTai/RaspberryPi-WebRTC/blob/main/docs/SIGNALING.md) | MQTT, WHEP, WebSocket / SFU |
| [Recording](https://github.com/TzuHuanTai/RaspberryPi-WebRTC/blob/main/docs/RECORDING.md) | Files on disk, rotation, on-demand capture |
| [Architecture](https://github.com/TzuHuanTai/RaspberryPi-WebRTC/blob/main/docs/ARCHITECTURE.md) | How the pieces fit together |
| [Advanced Usage](https://github.com/TzuHuanTai/RaspberryPi-WebRTC/blob/main/docs/ADVANCED.md) | Linux service, nginx, Home Assistant, virtual cameras |
| [Building](https://github.com/TzuHuanTai/RaspberryPi-WebRTC/blob/main/docs/BUILD.md) | Building from source |

## Where each section went

If you followed a link to a specific section of this page:

| Was | Now |
|---|---|
| Architecture | [Architecture](https://github.com/TzuHuanTai/RaspberryPi-WebRTC/blob/main/docs/ARCHITECTURE.md) |
| Flags | [Configuration](https://github.com/TzuHuanTai/RaspberryPi-WebRTC/blob/main/docs/CONFIGURATION.md) |
| Camera Mode · V4L2 · Libcamera | [Camera Backends](https://github.com/TzuHuanTai/RaspberryPi-WebRTC/blob/main/docs/CAMERA_AND_ENCODING.md#camera-backends) |
| Encoding Mode · Hardware · Software | [Encoding](https://github.com/TzuHuanTai/RaspberryPi-WebRTC/blob/main/docs/CAMERA_AND_ENCODING.md#encoding) |
| Signaling · MQTT · WHEP · WebSocket | [Signaling](https://github.com/TzuHuanTai/RaspberryPi-WebRTC/blob/main/docs/SIGNALING.md) |
| Recording | [Recording](https://github.com/TzuHuanTai/RaspberryPi-WebRTC/blob/main/docs/RECORDING.md) |
| Make Timelapse Video from .jpg Files | [Making a Timelapse](https://github.com/TzuHuanTai/RaspberryPi-WebRTC/blob/main/docs/RECORDING.md#making-a-timelapse) |
| Useful Commands · Mosquitto repository | [Useful Commands](https://github.com/TzuHuanTai/RaspberryPi-WebRTC/blob/main/docs/ADVANCED.md#useful-commands) |

> [!NOTE]
> Some flags changed since this wiki was last accurate. In particular, `--record-mode` used to
> select `video` / `snapshot` / `both`; that meaning now belongs to `--record-type`, and
> `--record-mode` selects `background` / `on-demand` / `both`. See
> [Configuration](https://github.com/TzuHuanTai/RaspberryPi-WebRTC/blob/main/docs/CONFIGURATION.md#recording).
