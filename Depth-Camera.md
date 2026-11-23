# Depth Camera (Orbbec Gemini 2)

| | |
| --- | --- |
| USB ID | `2bc5:0670` |
| Color | 1280×720 @ 30 fps, MJPG (default profile) |
| Depth | 1280×800 @ 30 fps, `uint16` × depth scale = mm, 0 = no reading |
| IR | One IR stream, 1280×800 @ 30 fps, Y8. It shows the projector's dot pattern unless the laser is off |
| IMU | Accelerometer (m/s²) and gyro (rad/s), 200 Hz by default. Level and upright, the accelerometer reads about −9.8 on y |
| Link | **USB 3 required** (see [Troubleshooting](Troubleshooting)) |

Other profiles exist; `scripts/probe.py` in this repo lists every sensor and profile the camera offers.

## Setting up a machine

The Python SDK is [`pyorbbecsdk2`](https://pypi.org/project/pyorbbecsdk2/) on PyPI (2.1.3, which bundles Orbbec SDK 2.10.6). It has wheels for Python 3.8 to 3.14 on Linux (x86_64, aarch64), Windows and macOS. On macOS the Python 3.14 wheel needs macOS 26; for older macOS use Python 3.11 to 3.13.

```bash
uv add pyorbbecsdk2        # or: pip install pyorbbecsdk2
```

It also installs `opencv-python` (the GUI build), `numpy`, `av`, `pygame-ce` and `pynput`. `pynput` pulls in `evdev`, which on Linux compiles from source, so you need `gcc` and the kernel headers (`apt install gcc libc6-dev linux-libc-dev`). **Don't also install `opencv-python-headless`**: both packages write the same `cv2` module and break each other.

**Linux:** install Orbbec's udev rule once, so you don't need root to open the camera:

```bash
sudo sh "$(python -c 'import pyorbbecsdk, os; print(os.path.dirname(pyorbbecsdk.__file__))')/shared/install_udev_rules.sh"
```

**macOS:** the SDK has to run as **root** to claim the camera from macOS's own UVC driver: `sudo .venv/bin/python yourscript.py`. Without root, opening the device fails with `uvc_open failed … Return Code: -3`.

The SDK's own examples (beginner to advanced: alignment, point clouds, IMU, filters, recording) are installed with it, in `pyorbbecsdk/examples/`.

## Reading color and depth

This runs as is on a Gemini 2 (tested 2026-11-22):

```python
import numpy as np
import cv2
from pyorbbecsdk import (AlignFilter, Config, OBFormat, OBSensorType, OBStreamType,
                         Pipeline)

pipe = Pipeline()                       # first Orbbec device found
cfg = Config()
for sensor in (OBSensorType.COLOR_SENSOR, OBSensorType.DEPTH_SENSOR):
    profiles = pipe.get_stream_profile_list(sensor)
    cfg.enable_stream(profiles.get_default_video_stream_profile())
pipe.enable_frame_sync()
pipe.start(cfg)
try:
    frames = None
    for _ in range(50):                 # the first few framesets can be partial
        frames = pipe.wait_for_frames(1000)
        if frames and frames.get_color_frame() and frames.get_depth_frame():
            break
    color, depth = frames.get_color_frame(), frames.get_depth_frame()

    # color: the Gemini 2's default color profile is MJPG
    assert color.get_format() == OBFormat.MJPG
    bgr = cv2.imdecode(np.frombuffer(color.get_data(), np.uint8), cv2.IMREAD_COLOR)

    # depth: uint16 * depth scale = millimetres, 0 = no reading
    h, w = depth.get_height(), depth.get_width()
    depth_mm = np.frombuffer(depth.get_data(), np.uint16).reshape(h, w) * depth.get_depth_scale()

    # intrinsics of the active profiles
    K = pipe.get_camera_param().depth_intrinsic
    print("color", bgr.shape, "depth", depth_mm.shape, "centre", depth_mm[h // 2, w // 2], "mm",
          "fx", round(K.fx, 1))

    # depth re-projected into the color image (same size as the color frame)
    aligned = AlignFilter(align_to_stream=OBStreamType.COLOR_STREAM).process(frames)
    ad = aligned.as_frame_set().get_depth_frame()
    print("aligned depth", ad.get_width(), "x", ad.get_height())
finally:
    pipe.stop()
```

Only one process can open the camera at a time. If the [Explorer App](Explorer-App) is running, stop it first.

## Intrinsics, extrinsics and frames

`pipe.get_camera_param()` (after `start`) gives the calibration for the active profiles:

- `depth_intrinsic`, `rgb_intrinsic`: `fx, fy, cx, cy, width, height`.
- `depth_distortion`, `rgb_distortion`: `k1…k6, p1, p2`. On our unit the depth distortion is all zero.
- `transform`: depth → color, `rot` (3×3, row-major) and `transform` (mm). On our unit the color camera sits about 14 mm to the side of the depth camera.

The depth camera's frame is the OpenCV convention: **x right, y down, z forward, mm**, origin at the depth camera. A depth pixel `(u, v)` with depth `z` is the point `((u - cx)·z/fx, (v - cy)·z/fy, z)`.

## Point clouds

Either back-project depth yourself with the formula above, or use the SDK's filter. For a colored cloud, align depth to color first:

```python
from pyorbbecsdk import OBFormat, PointCloudFilter
pc = PointCloudFilter()
pc.set_create_point_format(OBFormat.RGB_POINT)       # OBFormat.POINT for xyz only
points = pc.process(aligned)                          # 'aligned' from the example above
data = np.frombuffer(points.as_points_frame().get_data(), np.float32).reshape(-1, 6)
data = data[data[:, 2] > 0]                           # drop pixels with no depth
xyz, rgb = data[:, :3], data[:, 3:].astype(np.uint8)  # mm; rgb 0-255
```

## IMU

The IMU runs in its own pipeline, with a callback:

```python
from pyorbbecsdk import Config, Pipeline

def on_imu(frames):
    a, g = frames.get_accel_frame(), frames.get_gyro_frame()
    if a: print("accel", a.get_x(), a.get_y(), a.get_z(), "m/s²", a.get_temperature(), "°C")
    if g: print("gyro ", g.get_x(), g.get_y(), g.get_z(), "rad/s")

imu = Pipeline(pipe.get_device())      # same device as the video pipeline
cfg = Config()
cfg.enable_accel_stream()
cfg.enable_gyro_stream()
imu.start(cfg, on_imu)
# ... later: imu.stop()
```

## Camera properties

Laser on/off, exposure, gain, white balance and dozens more are device properties:

```python
dev = pipe.get_device()
for i in range(dev.get_support_property_count()):
    p = dev.get_supported_property(i)
    print(int(p.id), p.name, p.type, p.permission)
dev.set_bool_property(p.id, False)    # e.g. for a *_BOOL property such as the laser
```

The Device tab of the [Explorer App](Explorer-App) lists them all with live controls, which is the easiest way to find the one you want.
