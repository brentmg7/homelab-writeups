# ThinkPad T480: fingerprint reader won't enroll on Linux

**Status:** Resolved. The stock Linux fingerprint stack doesn't support this sensor. A community driver does.
**Platform:** ThinkPad T480, Omarchy (Arch-based Linux, kernel 7.3, Python 3.14)
**Time spent:** one session (Dec 2026), worked through with Claude Code

## TL;DR

The fingerprint reader worked under Windows but wouldn't enroll a finger on Linux. The hardware was fine: the sensor (`06cb:009a`) is on `libfprint`'s list of known unsupported devices, so `fprintd` had nothing to talk to. Replacing `fprintd` with `open-fprintd` and `python-validity` from the AUR fixed it. Fingerprint now works for `sudo` and the lock screen, including after sleep.

**Lesson:** "detected" and "supported" are different things. The sensor showed up over USB the whole time.

## Symptom

```
$ fprintd-list "$USER"
No devices available
```

The distro's fingerprint setup couldn't enroll a finger either.

## Investigation

### 1. Is the hardware there?

```
$ lsusb -d 06cb:
Bus 001 Device 004: ID 06cb:009a Synaptics, Inc. Metallica MIS Touch Fingerprint Reader
```

**Result:** the sensor is present and visible to the kernel. Not a dead or disconnected reader.

### 2. Does the driver support it?

`libfprint` ships a hardware list for USB power management. It has a section for each driver, then one for devices it knows about but can't drive:

```bash
grep -nE '^#|009A' /usr/lib/udev/hwdb.d/60-autosuspend-libfprint-2.hwdb
```

`06CBp009A` is under `# Known unsupported devices`.

**Result:** this is the cause. Retrying enrollment could never have worked.

The trap is that the ID *is* in the file, so a plain search for it looks like support. The section heading is what matters.

### 3. What are the options?

| Option | Verdict |
|---|---|
| Wait for native `libfprint` support | A merge request exists, but was reported unmerged in August 2026 |
| `libfprint-2-tod1-synaptics009a` (AUR) | Native driver, but very new with no votes. Too untested for something that handles logins |
| `python-validity` + `open-fprintd` (AUR) | Established community driver for this sensor. **Chosen** |

## Fix

### 1. Build before removing anything

I read the package recipes and install scripts, then built all three packages (`fprintd-clients-git`, `open-fprintd`, `python-validity`) before touching the installed `fprintd`.

The system Python has to come first in `PATH` for the build. A version manager (`mise`) was putting a newer Python ahead of it, which could have installed the modules where the system service wouldn't find them.

### 2. Swap the packages and fetch the sensor firmware

The new packages conflict with `fprintd`, so `pacman` removes it. Then:

```bash
sudo validity-sensors-firmware
```

This downloads Lenovo's Windows driver, checks it against a fixed SHA-512 hash and extracts the firmware file.

### 3. Recover from a self-inflicted problem

After the swap, the driver kept failing with:

```
usb.core.USBTimeoutError: [Errno 110] Operation timed out
```

The driver's documentation suggests a factory reset of the sensor for startup errors, and a leftover Windows pairing was a plausible cause. The log said otherwise. On its *first* start, the driver had connected to the sensor and begun calibrating. Installing the package had started the service automatically, and stopping it to fetch the firmware most likely interrupted that calibration and left the sensor stuck.

A USB reset was enough:

```bash
sudo systemctl stop python3-validity
sudo /usr/bin/python3 -c 'import usb.core; usb.core.find(idVendor=0x06cb, idProduct=0x009a).reset()'
sudo systemctl start python3-validity
```

This time the driver was left alone until it finished starting, and the reader appeared.

**Result:** no factory reset needed.

### 4. Enroll, verify, and only then change logins

```bash
fprintd-enroll -f right-index-finger
fprintd-verify        # want: verify-match
```

After a confirmed match, I backed up the existing PAM files and enabled fingerprint for `sudo`, admin prompts (polkit) and the lock screen. The password remains as a fallback.

## Test results

| Test | Result |
|---|---|
| `fprintd-verify` | Match |
| `sudo` | Works |
| Lock screen | Works |
| After suspend and resume | Works |
| Admin (polkit) prompts | Configured, not yet tested |

## Takeaways

- **Check support before retrying.** One look at the driver's device list explained the failure.
- **Read the first error, not the latest one.** The latest log showed only a timeout. The first run showed the sensor had been working.
- **Try the least destructive fix first.** A USB reset fixed what a factory reset would have been overkill for.
- **Let hardware finish initialising.** Restarting a service partway through calibration caused a new fault.
- **Change logins last.** PAM was only edited once a fingerprint had matched.

## Maintenance

- A system Python minor update (3.14 to 3.15, for example) will likely break the driver until it's rebuilt:

  ```bash
  PATH=/usr/bin:$PATH yay -S --rebuild open-fprintd python-validity
  ```

- Omarchy's built-in fingerprint setup shouldn't be run on this machine. It installs `fprintd`, which conflicts with this driver and can't use the sensor.

## References

- [python-validity](https://github.com/uunicorn/python-validity)
- [open-fprintd](https://github.com/uunicorn/open-fprintd)
- [Ubuntu Handbook: native Validity sensor support proposed for libfprint](https://ubuntuhandbook.org/index.php/2026/08/validity-fingerprint-sensors-libfprint/)
- [DEV: Enable the fingerprint reader on a T480s](https://dev.to/niklaszantner/enable-the-fingerprint-reader-on-a-t480s-3lm5)
