# Camera and LiDAR Together

When the LiDAR is mounted on the depth camera, its scan plane cuts through the camera's view. Putting both in one coordinate frame lets you draw LiDAR points on the color image, add the 360° scan to the camera's point cloud, or check one sensor against the other.

## The mount transform

Everything is expressed in the **depth camera's frame**: x right, y down, z forward, mm. The LiDAR's pose relative to the camera is five numbers, stored by the [Explorer App](Explorer-App) in `data/lidar_mount.json`:

| Field | Meaning |
| --- | --- |
| `flip` | `true` if the LiDAR is upside down (its scan is mirrored) |
| `yaw_deg` | Rotation about the vertical axis that lines LiDAR 0° up with the camera's forward direction |
| `height_mm` | How far the scan plane is **above** the camera's optical centre |
| `x_mm`, `z_mm` | Where the LiDAR's centre is, right and forward of the camera |

A LiDAR sample (`angle` degrees, `dist` mm) goes to the camera frame like this (`LidarMount.to_camera` in `src/_3d_camera/lidar.py`):

```python
a  = radians(angle)
lx = -dist*sin(a) if flip else dist*sin(a)      # right, in the LiDAR's frame
lz =  dist*cos(a)                               # forward
x  =  cos(yaw)*lx + sin(yaw)*lz + x_mm
z  = -sin(yaw)*lx + cos(yaw)*lz + z_mm
y  = -height_mm                                 # y is down, so "above" is negative
```

This assumes both sensors are level, so the scan plane is horizontal in the camera's frame. To draw a point on the color image, apply the depth→color extrinsic and the color intrinsics from `get_camera_param()` (see [Depth Camera](Depth-Camera)), then project with the pinhole model.

When we mounted them together (November 2026) the LiDAR sat upside down, centred about 80 mm above the camera, and auto-calibration found `yaw_deg` ≈ 357.6. Measure your own mount: these change every time it is rebuilt.

## Calibrating the mount automatically

`height_mm`, `x_mm` and `z_mm` are easiest to measure with a ruler. `flip` and `yaw_deg` are hard to measure and easy to compute: take the depth camera's points that lie within ±30 mm of the LiDAR's plane (`y ≈ -height_mm`), and search for the flip and yaw that put the LiDAR's samples on those surfaces.

`auto_calibrate()` in `src/_3d_camera/lidar.py` does this. It rasterizes the depth slice on a 1 cm grid, takes a distance transform, tries both flips and every yaw in 2° steps, then refines to 0.1°. Each candidate is scored by how close the LiDAR samples inside the camera's field of view land to a depth surface (1 = all of them on one). In the app it's the **Auto-align with depth camera** button on the LiDAR tab, or `POST /api/lidar/calibrate`.

To get a good result:

- Point the camera at walls, boxes or furniture that cross the LiDAR's height. Open floor and empty space give it nothing to match.
- Keep the scene still; a person walking through moves between the depth frame and the scan.
- A score of 0.6 or more is a good fit. Ours was 0.64 for upside down against 0.17 for upright, and the yaw repeated within 0.5° across runs.
- It does **not** fit `x_mm`/`z_mm` unless asked (`?fit_offset=1`), because most scenes barely constrain them; measure them instead.

The LiDAR tab of the app shows the scan (pink) over the depth slice (blue) from above, which makes a bad calibration obvious.
