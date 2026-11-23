# Explorer App

`3d-camera` is a small web app (FastAPI + three.js) for looking at everything the two sensors produce, and an HTTP API for other programs and agents. Run it on the machine the sensors are plugged into; either sensor can be missing.

## Running it

```bash
uv sync
uv run 3d-camera --open                   # Linux
sudo .venv/bin/3d-camera --open           # macOS (the camera SDK needs root)
```

Then open `http://127.0.0.1:8000/`. To reach it from other machines add `--host 0.0.0.0`.

| Option | |
| --- | --- |
| `--fake` | Synthetic room with a fake camera and a fake LiDAR (mounted upside down at a yaw of 37°), for UI work with no hardware |
| `--no-ir` | Don't stream IR (less USB bandwidth and CPU) |
| `--color 1280x720@30`, `--depth 640x400@30` | Pick stream profiles |
| `--lidar PORT` | LiDAR serial port (default: auto-detect a CP210x / `ttyUSB` device) |
| `--no-lidar` | Run without a LiDAR |
| `--captures DIR`, `--data DIR` | Where snapshots and the LiDAR mount calibration are saved (`captures/`, `data/`) |
| `--port`, `--host` | Where to listen (default `127.0.0.1:8000`) |

## Tabs

- **Streams:** color, depth (adjustable range and colormap), depth aligned over color, IR, and *LiDAR on color* (the scan projected into the color image). Hover to read distance; click to enlarge.
- **3D Point Cloud:** live colored point cloud with the LiDAR ring at its height; orbit, color by RGB / distance / height, download a PLY.
- **LiDAR:** 360° top-down plot of the scan over the depth camera's slice at the LiDAR's height, the mount controls, and **Auto-align** (see [Camera and LiDAR Together](Camera-and-LiDAR)).
- **IMU:** accelerometer and gyro charts, tilt from gravity, temperatures.
- **Device:** device info, active profiles, intrinsics, and every camera property with live controls.
- **Snapshot** (top right): color, 16-bit depth (mm), IR and overlay PNGs, `pointcloud.ply`, `lidar.json` and `lidar.ply` into `captures/<timestamp>/`.

Link straight to a tab with `#cloud`, `#lidar`, `#imu` or `#device`.

## HTTP API

No authentication. All coordinates are mm in the depth camera's frame (x right, y down, z forward).

| Endpoint | Returns |
| --- | --- |
| `GET /api/status` | Running/error, frame rates, LiDAR status and mount |
| `GET /api/info` | Device info, stream profiles, intrinsics, distortion, depth→color extrinsic, temperatures |
| `GET /api/frame/<view>.jpg` | Latest JPEG. Views: `color`, `depth`, `overlay`, `ir_left` (the IR stream), `lidar`. `?after=<X-Frame-Key>` waits for a newer frame |
| `GET /stream/<view>` | The same views as MJPEG |
| `GET /api/depth_at?view=depth&u=0.5&v=0.5` | Depth (mm) at normalized coordinates; `view=color` for color-image coordinates |
| `GET /api/pointcloud?max_points=150000` | Binary: `uint32 N`, `N×3 float32` xyz, `N×3 uint8` rgb |
| `GET /api/pointcloud.ply` | Full point cloud as PLY |
| `GET /api/lidar` | Latest revolution: `points` `[x, z]` in the camera frame, `polar` `[angle_deg, dist_mm]` from the unit, `quality`, `status`. `?slice=1` adds the depth points at the LiDAR's height |
| `GET`/`POST /api/lidar/mount` | Read or set `flip`, `yaw_deg`, `height_mm`, `x_mm`, `z_mm` |
| `POST /api/lidar/calibrate` | Auto-align (`?apply=0` to only report, `?fit_offset=1` to also fit x/z) |
| `GET /api/imu?since=<seq>` | Accelerometer and gyro samples `[t, x, y, z]` newer than `seq` |
| `GET`/`POST /api/properties` | Camera properties; POST `{"id": <id>, "value": <v>}` |
| `POST /api/snapshot` | Save a snapshot; returns the file list |

```python
import struct, numpy as np, requests
B = "http://127.0.0.1:8000"

buf = requests.get(f"{B}/api/pointcloud", params={"max_points": 200_000}).content
n = struct.unpack_from("<I", buf)[0]
xyz = np.frombuffer(buf, np.float32, n * 3, 4).reshape(n, 3)
rgb = np.frombuffer(buf, np.uint8, n * 3, 4 + 12 * n).reshape(n, 3)

scan = requests.get(f"{B}/api/lidar").json()
h = scan["status"]["mount"]["height_mm"]
lidar_xyz = np.array([[x, -h, z] for x, z in scan["points"]])
```

## Running it on another machine in Docker

The repo has a `Dockerfile` and `compose.yaml`, and `scripts/deploy.sh` builds and starts the container on a remote Linux host over SSH. The machine you run it from doesn't need Docker: the working tree is streamed into `docker build` on the host, and nothing is copied to the host's disk.

```bash
DEPLOY_HOST=myhost scripts/deploy.sh          # build + (re)start; app on http://myhost:8000/
DEPLOY_HOST=myhost scripts/deploy.sh logs     # follow the logs
DEPLOY_HOST=myhost scripts/deploy.sh down     # stop and remove
```

The host needs Docker with Compose and SSH access as a user in the `docker` group. The container reaches the hardware through bind mounts, so replugging a sensor doesn't need a restart: `/dev/bus/usb` for the camera, and the host's `/dev` read-only at `/hostdev` for the LiDAR (found at `/hostdev/serial/by-id/…`). Device cgroup rules allow USB (major 189) and `ttyUSB` (major 188). Snapshots and the LiDAR calibration live in the `3d-camera_captures` and `3d-camera_data` volumes; copy a snapshot out with `docker cp 3d-camera:/captures/<timestamp> .`

While the container runs it owns both sensors. `docker stop 3d-camera` frees them; `docker start 3d-camera` brings it back.
