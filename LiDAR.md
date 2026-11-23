# LiDAR (Slamtec RPLiDAR C1)

| | |
| --- | --- |
| Model | RPLiDAR C1 (reports model `0x41`; ours: firmware 1.2, hardware 18) |
| Output | One horizontal 360° scan plane, 10 revolutions/s, about 500 samples per revolution |
| Range | 0.05 to about 12 m |
| Link | USB-serial (Silicon Labs CP2102N), **460800 baud**, 8N1 |

The LiDAR moves around: sometimes it is mounted on the [depth camera](Camera-and-LiDAR), often it is on a robot by itself. Nothing below assumes either.

## Finding the port

**Linux:** use the stable name, not `/dev/ttyUSB*` (the number changes on replug):

```bash
ls -l /dev/serial/by-id/ | grep CP2102N
# usb-Silicon_Labs_CP2102N_USB_to_UART_Bridge_Controller_<serial>-if00-port0 -> ../../ttyUSB1
```

The device is `root:dialout`, mode 660, so your user must be in `dialout` (`sudo usermod -aG dialout $USER`, then log in again).

**macOS:** it usually shows up as `/dev/cu.usbserial-*` (or `/dev/cu.SLAB_USBtoUART` with Silicon Labs' driver). Use the `cu.` device, not `tty.`.

**Windows:** a `COM` port (Device Manager → Ports). You may need Silicon Labs' CP210x driver.

## Reading scans from Python

The C1 speaks the standard RPLiDAR serial protocol. A request is `A5 <cmd>`; the unit answers with a 7-byte descriptor (`A5 5A …`) and then data. The commands you need:

| Command | Bytes | Reply |
| --- | --- | --- |
| Stop | `A5 25` | none (wait ~50 ms, flush input) |
| Get info | `A5 50` | 20 bytes: model, firmware minor/major, hardware, 16-byte serial |
| Get health | `A5 52` | 3 bytes: status (0 good, 1 warning, 2 error), error code |
| Scan | `A5 20` | a stream of 5-byte samples until Stop |

Each 5-byte sample:

- byte 0: bit 0 = start of a new revolution, bit 1 = its inverse, bits 2-7 = quality;
- bytes 1-2: bit 0 of byte 1 is always 1 (a check bit); angle = `((b1 >> 1) | (b2 << 7)) / 64` degrees;
- bytes 3-4: distance = `(b3 | b4 << 8) / 4` mm (0 = no reading).

If the two start bits are equal or the check bit is 0, you are out of step: drop one byte and read again.

Only `pyserial` is needed:

```python
import glob, os, time
import serial

port = os.environ.get("PORT") or glob.glob("/dev/serial/by-id/*CP2102N*")[0]
s = serial.Serial(port, 460800, timeout=2)
s.dtr = False
s.write(b"\xa5\x25"); time.sleep(0.05); s.reset_input_buffer()   # stop
s.write(b"\xa5\x20"); s.read(7)                                   # start scan, skip descriptor

revs, rev = [], []
while len(revs) < 3:                    # the first revolution is partial
    b = s.read(5)                       # the motor takes 2-3 s to spin up
    if len(b) < 5:
        continue
    start, inv = b[0] & 1, (b[0] >> 1) & 1
    if start == inv or not b[1] & 1:    # out of sync: slip a byte
        s.read(1)
        continue
    if start:                           # a new revolution begins
        revs.append(rev)
        rev = []
    angle = ((b[1] >> 1) | (b[2] << 7)) / 64.0     # degrees, clockwise from the unit's front
    dist = (b[3] | (b[4] << 8)) / 4.0              # mm, 0 = no reading
    rev.append((angle, dist, b[0] >> 2))           # quality
s.write(b"\xa5\x25"); s.close()

scan = [(a, d) for a, d, q in revs[-1] if d > 0]
print(len(revs[-1]), "samples,", len(scan), "valid; nearest", min(d for a, d in scan), "mm")
```

For continuous use, keep reading in a thread and swap in each completed revolution, as `src/_3d_camera/lidar.py` does. It also reconnects by itself when the LiDAR is unplugged and plugged back in. `lidar/rplidar_probe.py` prints the info, health and sample rate and saves a few revolutions to JSON.

Only one process can have the port open. Stop anything else using it first, including the [Explorer App](Explorer-App).

## Angles and orientation

The unit reports angles **clockwise, seen from above, with 0° at its front**. Turning a scan into x/y in the LiDAR's own frame:

```python
import math
x_right   = dist * math.sin(math.radians(angle))
y_forward = dist * math.cos(math.radians(angle))
```

**If the LiDAR is mounted upside down, the scan is mirrored**: clockwise becomes counter-clockwise, so negate `x_right`. Wherever it is mounted (robot or camera rig), check which way 0° points and whether it is flipped before trusting left and right: put something close on one side and see where it shows up. [Camera and LiDAR Together](Camera-and-LiDAR) has a general mount transform and an automatic way to find it against the depth camera.
