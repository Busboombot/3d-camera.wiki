# Troubleshooting

## Depth camera

**`uvc_open failed … Return Code: -3` (macOS).** The SDK isn't running as root. Run it with `sudo`.

**`Failed to get string descriptor … Input/Output Error`, then no device found.** The camera is on a USB 2 link. It needs USB 3: in our case it had ended up behind a chain of USB 2 hubs. Plug it into a USB 3 port directly, with a USB 3 cable (many USB-C cables are USB 2 only). Check the speed: Linux `cat /sys/bus/usb/devices/*/speed` (5000 or more for the camera), macOS `ioreg -p IOUSB -l -w0 | grep -A30 Orbbec | grep "Device Speed"` (3 or more).

**No device found on Linux, but `lsusb` shows `2bc5:0670`.** The udev rule isn't installed, or another process has the camera. See [Depth Camera](Depth-Camera#setting-up-a-machine).

**`ImportError: libxcb.so.1` (or `libGL`) in a container or minimal Linux.** `pyorbbecsdk2` brings the GUI `opencv-python`. Install `libxcb1 libgl1 libglib2.0-0`.

**`cv2` broken after installing or removing `opencv-python-headless`.** Both packages own the same `cv2` files. Don't install the headless one next to `pyorbbecsdk2`; if you already did, remove it and reinstall: `uv sync --reinstall-package opencv-python`.

**`evdev` fails to build.** It comes with `pynput` (a dependency of `pyorbbecsdk2`) and compiles on Linux: `apt install gcc libc6-dev linux-libc-dev`.

**`Update data size … > data buffer size` warnings at startup.** Harmless; they stop after the first frames.

**Empty right-IR view.** The Gemini 2 has one IR stream (`IR_SENSOR`), not a left/right pair.

## LiDAR

**No data, or `no scan data for 10 s`.** The motor takes 2-3 s to spin up after the scan command; wait. If it never spins, try another USB cable or port (power), and compare with the reader in [LiDAR](LiDAR), which sets `dtr = False` before talking to the unit.

**Port busy / permission denied.** Another process has it (check `fuser /dev/ttyUSB*` or `lsof`), or your user isn't in `dialout`.

**Left and right are swapped.** The LiDAR is upside down; mirror the scan (`flip`). See [LiDAR](LiDAR#angles-and-orientation).

**The scan doesn't line up with the camera.** Re-run auto-align after any change to the mount, with walls or objects in view at the LiDAR's height. See [Camera and LiDAR Together](Camera-and-LiDAR).

## Remote hosts

**`pkill -f` over SSH kills your own session.** The pattern also matches the `bash -c` command line SSH runs. Use a pattern that can't match itself, such as `pkill -f "[l]idar_view.py"`.
