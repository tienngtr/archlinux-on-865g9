# USB-C controller problems

Found in December 2026 while getting a JCALLY JM12 USB-C DAC (KTMicro KT02H20,
`31b2:0111`) to work. Linux was not at fault in either case.

## Ports

| Port | xHCI controller | USB buses |
|---|---|---|
| USB-C (one) | `0000:64:00.3` | 6 (USB 2), 7 (USB 3) |
| USB-C (other) | `0000:64:00.4` | 8 (USB 2), 9 (USB 3) |
| USB-A | `0000:63:00.4` | 3, 4 |

Both USB-C controllers sit behind PCIe bridge `0000:00:08.3` (IRQ 36 for its
PME wake signal). The USB-C power delivery controller is a TI TPS65994,
managed by the embedded controller (EC), not by Linux.

## Stuck USB-C controller

### Symptom

The JM12 plugged directly into either USB-C port, in either orientation, was
completely ignored: no kernel message at all, not even an enumeration error.
The same dongle worked through a USB-C dock and on Android phones. A Pixel
(rooted, `/sys/class/power_supply/usb/typec_mode`) saw it as a normal sink
(`Sink attached`, no audio accessory mode, 5 V supplied).

At the same time BIOS reported:

```
$ cat "/sys/class/firmware-attributes/hp-bioscfg/attributes/USB Type-C Controller(s) Firmware Version:/current_value"
TPS65994 : 0.0.0
```

The healthy value is `TPS65994 : 8.5.0`. `hp-bioscfg` may only read the value
when the module loads; reload it (`modprobe -r hp_bioscfg; modprobe
hp_bioscfg`) for a fresh reading.

### Fix

BIOS update U82 01.16.01 → 01.17.00 via `fwupdmgr`, followed by an EC reset:
shut down, unplug everything including the charger, hold the power button for
30 seconds. A normal reboot doesn't reset the EC. Afterwards the controller
reported `8.5.0` and the JM12 worked on both ports, both orientations.

It's unknown which of the two did it. Try the EC reset first next time.

The EC reset also resets the keyboard backlight setting (stored in the EC);
expect status LEDs and keyboard backlight to blink, a short fan spin, and a
longer POST on the next boot. BIOS settings are kept.

### Unknown

* The trigger. The JM12 had never been plugged in before, so the controller
  may have been stuck since the 01.16.01 flash (July 2026), or since any later
  event. Suspects: BIOS flash without EC reset afterwards, docking/undocking
  (especially while asleep or off), charging from a near-empty battery.
* Hypothesis: with its firmware not loaded, the TPS65994 still works with
  self-powered devices (the dock) but doesn't supply VBUS to bus-powered ones.

If it happens again, before the EC reset: note what happened recently, save
`sudo dmesg`, and check whether a USB-C charger or the dock still work on that
port. Report to HP with the firmware version reading.

## UCSI driver not bound

`ucsi_acpi` loads but never binds to ACPI device `USBC000:00`, so
`/sys/class/typec` is empty and Linux can't see USB-C port state. Manual bind
fails with `No such device` and no kernel message. BIOS option "USB Type-C
Connector System Software Interface (UCSI)" is enabled. Still the case on BIOS
01.17.00 with the controller healthy. Harmless for normal use: the EC handles
the ports.

### Cause

The firmware never reports a UCSI version. From the `UcsiAcpi` SSDT (copy
`/sys/firmware/acpi/tables/SSDT*` as root, decompile with `iasl -d` from
`acpica`):

* The mailbox is at `0x4A884000` (4 KiB, UCSI 1.x layout).
* `_DSM` function 2 (read), which Linux calls before reading the version, does
  nothing.
* VERSION is only written by `\_SB.UBTC.UETO`, which copies the EC's buffer
  (I/O ports `0x660`+) into the mailbox after the EC answers a command. The EC
  leaves the version bytes at 0, even after commands.

Kernel 7.3 treats version 0 as "no UCSI" and returns `-ENODEV` silently.

### Experiment: assume UCSI 1.2

The kernel already has a quirk for this on the Acer Nitro ANV15-41
(`ucsi_acer_ops` in `drivers/usb/typec/ucsi/ucsi_acpi.c`: assume 1.2 when the
version reads 0). The stock 7.3.6 driver with that quirk applied to this laptop
binds and registers both ports:

| UCSI port | ACPI | xHCI | USB buses |
|---|---|---|---|
| `port0` | `\_SB.UBTC.CR01` (left, upper) | `0000:64:00.3` | 6, 7 |
| `port1` | `\_SB.UBTC.CR02` | `0000:64:00.4` | 8, 9 |

Both report USB Type-C 2.0, USB PD 3.2 and alternate modes Thunderbolt
(`8087`), DisplayPort (`ff01`) and three HP modes (`03f0`).

Hot-plug test with the JM12 (non-PD) and the USB-C dock (PD, DisplayPort):

* Detaches, and the dock attaching, are reported within ~1 s; the dock's
  DisplayPort mode shows up.
* The JM12 attaching is reported ~7 s late. Probably normal: as power source
  the port keeps offering PD contracts for several seconds before treating the
  partner as non-PD.
* Events get lost when several changes happen within a few seconds across both
  ports. The port then shows the wrong partner until its next event.
* The `ucsi-source-psy-USBC000:00*` power supplies show nonsense: 3.2 or 6.4 V
  from the dock, offline while it charges the laptop.

Not reliable enough to keep. Suspend with the patched driver loaded was not
tested. Draft report for linux-usb: [UCSI_report_draft.md](UCSI_report_draft.md).

To repeat it without a reboot: download `ucsi_acpi.c` and `ucsi.h` for the
running kernel from the stable tree, add this laptop to the quirk table (see
the draft report), build out-of-tree against `linux-headers` (Makefile:
`obj-m := ucsi_acpi.o`), then as root `rmmod ucsi_acpi; insmod ./ucsi_acpi.ko`.
Revert with `rmmod ucsi_acpi; modprobe ucsi_acpi`, or reboot. The unsigned
module taints the kernel until reboot.

## Devices that wake the laptop immediately

The JM12 makes s2idle wake within ~2 seconds, on either USB-C port and also
behind the dock. With `pm_debug_messages` on the kernel command line:

```
PM: Triggering wakeup from IRQ 36
amd_pmc AMDI0007:00: Last suspend didn't reach deepest state
```

The device doesn't disconnect; its remote wakeup is disabled in Linux, but it
still wakes the USB-C controller. No firmware update exists for the JM12.
Disabling wakeup on `0000:64:00.3` and `0000:64:00.4` confirms the source, but
also stops USB devices on the dock from waking the laptop.

Fix: usbcore quirk `m` (`USB_QUIRK_DISCONNECT_SUSPEND`), which disconnects the
device before system suspend. See [README.md](README.md#usb-devices-that-wake-the-laptop-immediately).
