# 3D Camera + LiDAR

Tools and notes for two sensors that are often used together:

- an **Orbbec Gemini 2** stereo depth camera (color, depth, IR, IMU), and
- a **Slamtec RPLiDAR C1** 2D laser scanner (one 360° scan plane, 10 revolutions a second).

The pages are written for someone who has one or both plugged into their own computer or robot. The sensors don't live on a fixed machine: the camera and LiDAR are sometimes mounted together on a rig, and the LiDAR is often on a robot on its own.

| Page | What it covers |
| --- | --- |
| [Depth Camera](Depth-Camera) | Setting up a machine for the Gemini 2, reading color/depth/IR/IMU from Python, alignment, point clouds |
| [LiDAR](LiDAR) | Finding the RPLiDAR's serial port, reading scans from Python, its angle conventions |
| [Camera and LiDAR Together](Camera-and-LiDAR) | Putting LiDAR points into the camera's frame, the mount transform, auto-calibration |
| [Explorer App](Explorer-App) | The web app in this repo: running it, its HTTP API, deploying it to another machine in Docker |
| [Troubleshooting](Troubleshooting) | Problems we've hit and what fixed them |

Everything in the code and on these pages uses **millimetres** and the depth camera's frame (x right, y down, z forward) unless it says otherwise.

## Quick start

```bash
git clone https://github.com/Busboombot/3d-camera.git
cd 3d-camera
uv sync
uv run 3d-camera --open          # Linux; on macOS: sudo .venv/bin/3d-camera --open
```

It finds the camera and the LiDAR by itself; either one can be missing. No hardware at all? `uv run 3d-camera --fake --open` runs a synthetic room with a fake camera and LiDAR.
