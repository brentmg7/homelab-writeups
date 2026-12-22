# ThinkPad T480: "External battery won't discharge"

**Status:** Resolved. Not a fault. The firmware drains the internal battery first.
**Platform:** ThinkPad T480, BIOS 1.56 / EC 1.22, Arch-based Linux (kernel 7.3)
**Time spent:** about a week of on-and-off testing (Dec 2026)

## TL;DR

On AC unplug, the T480 discharged only the small internal battery (BAT0). The large external battery (BAT1) sat at 98% and reported `Not charging`. That looked like a dead or rejected battery. After ruling out Linux, firmware and configuration, a full drain test showed the real behaviour: the embedded controller (EC) drains BAT0 down to its 5% Power Bridge reserve, then switches to BAT1 without any interruption. Every earlier test stopped before BAT0 got that low, so BAT1 never got its turn.

**Lesson:** a test that never reaches the switch-over point can't tell you whether the switch-over works.

## Hardware

| | BAT0 (internal) | BAT1 (external) |
|---|---|---|
| Part | 01AV420 (LGC), Li-poly | 01AV427 (Sony), Li-ion |
| Design capacity | 23.94 Wh | 71.04 Wh |
| Full-charge capacity | 23.49 Wh (98%) | 58.75 Wh (83%) |
| Cycle count | 11 | 3 |

## Symptom

Unplugged from AC, battery status looked like this:

```
BAT0  Discharging   ~85%   ~9.5 W
BAT1  Not charging   98%    0 W
```

It stayed that way for as long as I watched. I remembered BAT1 discharging at some point in the past, so this looked like a regression.

## Investigation

### 1. Rule out the OS

Is something on the Linux side holding BAT1 back?

```bash
# Per-battery state, power draw and thresholds
for b in /sys/class/power_supply/BAT*; do
  echo "$(basename $b): $(cat $b/status) $(cat $b/capacity)% \
start=$(cat $b/charge_control_start_threshold) end=$(cat $b/charge_control_end_threshold)"
done
upower -i /org/freedesktop/UPower/devices/battery_BAT1
```

- No TLP or other power manager installed.
- Charge thresholds at the defaults (0–100%) on both batteries.
- No udev rules, tmpfiles entries or services writing to battery sysfs attributes.
- The status-bar battery widget only *reads* sysfs/UPower. A recent change that made both batteries show up wasn't the cause.

Trying to force BAT1 to discharge through sysfs (`charge_behaviour` → `force-discharge`) returned an **I/O error from the EC**. At the time that looked like evidence of a bad battery. In hindsight, the EC was refusing an order that conflicted with its own drain logic.

**Result:** the OS is clean. Whatever is deciding, it's the EC.

### 2. Reset the EC

Removed the external battery, then **BIOS → Config → Power → Disable built-in battery** (this cuts the internal battery until AC is reconnected, which resets the EC). Waited a minute, reinserted BAT1, connected AC.

**Result:** no change.

### 3. Firmware

```bash
fwupdmgr get-devices
fwupdmgr get-updates
```

LVFS confirmed BIOS 1.56 and EC 1.22 were already the latest.

**Result:** no firmware update to try.

### 4. Try to boot on BAT1 alone

Used the same "Disable built-in battery" option, then booted with AC unplugged. The laptop booted, which seemed to prove BAT1 could power it. But a minute later BAT0 was discharging again at ~15 W and BAT1 was still at 0 W. The internal battery had been re-enabled, so the boot proved nothing. A repeat gave the same result.

**Result (wrong at the time):** concluded that the EC refuses to run from BAT1, so the battery must be faulty or rejected as non-genuine. Next steps on the list: disconnect the internal battery physically, or buy a genuine replacement.

### 5. The test that answered it: drain BAT0 completely

Before spending money, I left the laptop on battery long enough to empty BAT0:

```
BAT0  Not charging   5%    1.31 Wh   0 W
BAT1  Discharging   ~98%   57.3 / 58.75 Wh   7.4 W
```

At 5%, the EC switched to BAT1 without a hiccup. **BAT1 was fine all along.**

## Root cause

The T480's EC picks which battery to discharge, and the OS can't override it. On this unit it drains the internal battery first and keeps 5% in reserve. That reserve is Lenovo's *Power Bridge*: it keeps the machine running while you hot-swap the external battery. Only then does it move to the external battery.

Older ThinkPads (T470 and earlier) are generally described as draining the external battery first. For the T480, forum reports say the EC instead drains whichever battery has fewer charge cycles first, to spread wear evenly. I couldn't find Lenovo documentation confirming that rule.

**Open question:** my readings don't match the fewer-cycles rule. BAT0 has *more* cycles (11 vs. 3) but drained first. It *does* match a capacity-health rule: BAT0 is at 98% health vs. 83% for BAT1. It could also be a different rule altogether. If you have a T480 and know the real logic, I'd like to hear it.

## Takeaways

- **Run the test past the point that matters.** Every early test stopped while BAT0 still had charge, so none of them could show the hand-off.
- **Check whether the system re-enabled what you disabled.** "It booted with the internal battery disabled" only meant something if the internal battery was still off a minute later. It wasn't.
- **An error isn't automatically a fault.** The EC's I/O error on force-discharge was a refusal, not a sign of broken hardware.
- **Rule out the cheap explanations first,** in order: OS config, EC reset, firmware, *then* hardware. That order saved buying a battery I didn't need.

## Practical numbers

Usable capacity is about 22 Wh (BAT0 down to 5%) plus 58.75 Wh (BAT1), roughly 81 Wh in total:

| Load | Runtime (estimate) |
|---|---|
| ~7.4 W light use | ~11 h |
| ~9.5 W moderate | ~8.5 h |
| ~15 W heavier | ~5.5 h |

To hot-swap the external battery, do it when BAT1 runs low. BAT0 will already be at its 5% reserve (~1.3 Wh), enough for a few minutes. Suspending first is the safest option.

*Not yet verified: whether BAT1 delivers its full reported 58.75 Wh over a complete discharge.*

## References

- [Arch Linux forums: T480 discharge-order discussion](https://bbs.archlinux.org/viewtopic.php?id=285739)
- [ThinkWiki: Power Bridge](https://thinkwiki.org/wiki/Power_Bridge)
- [Manjaro forum: T480 only using one battery of two](https://forum.manjaro.org/t/thinkpad-t480-only-using-one-battery-of-two/100182)
