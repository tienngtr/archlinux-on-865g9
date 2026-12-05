# Draft: UCSI report for linux-usb (not sent)

Background: [USB-C_notes.md](USB-C_notes.md#ucsi-driver-not-bound).

Before sending:

* Reboot first, so the kernel isn't tainted by test modules.
* Check that the problem is still there on the current mainline or stable
  kernel, and whether a later BIOS fixes it.
* Get the recipients from a kernel tree:
  `scripts/get_maintainer.pl -f drivers/usb/typec/ucsi/ucsi_acpi.c`. The list
  is `linux-usb@vger.kernel.org`.
* Send as plain text (`git send-email`, or a mail client in plain-text mode,
  no line wrapping inside the log lines).
* As written, this is a report with an RFC diff. To send it as a real patch,
  make it a `git format-patch` commit with a `Signed-off-by:` line (which
  certifies the Developer's Certificate of Origin). Replace `<name>` either way.

The email:

```text
Subject: [RFC] usb: typec: ucsi: acpi: HP EliteBook 865 G9 reports UCSI version 0

Hi,

On the HP EliteBook 865 G9 (AMD Ryzen 6000, board 8990, BIOS U82 01.17.00),
ucsi_acpi never binds to USBC000:00 (PNP0CA0). Probe returns -ENODEV without
any message, because the UCSI VERSION field in the mailbox reads 0. The BIOS
option "USB Type-C Connector System Software Interface (UCSI)" is enabled.
Kernel 7.3.6.

From the firmware's UcsiAcpi SSDT:

- The mailbox is at 0x4A884000 (4 KiB, UCSI 1.x layout: VERSION, CCI,
  CONTROL, MESSAGE_IN at 16, MESSAGE_OUT at 32).
- _DSM function 2 (read) does nothing.
- VERSION is only written by \_SB.UBTC.UETO, which copies the EC's buffer at
  I/O port 0x660 into the mailbox when the EC answers a command (EC query
  _Q27). The EC leaves the version bytes at 0, also after commands complete.

The same situation exists for the Acer Nitro ANV15-41 (ucsi_acer_ops). Using
ucsi_acer_ops for this laptop (patch below), the driver binds and registers
both connectors with the expected capabilities (Type-C 2.0, PD 3.2, alternate
modes 8087, ff01 and three 03f0 modes). Partners and DisplayPort alternate mode
of a PD dock are reported correctly.

However, the result isn't fully reliable, so I'm not sure the quirk is
appropriate:

1. Connector changes are lost when several happen within a few seconds across
   both connectors (e.g. move a device from one port to the other and the dock
   the other way round). The connector then keeps showing a stale partner
   until its next event. Single plug/unplug events work.
2. A non-PD partner (bus-powered USB-C audio adapter, laptop as source) is
   reported about 7 s after it enumerates on USB; I assume that is the PD
   source capabilities timeout and expected.
3. The ucsi-source-psy power supplies show implausible values for the PD dock
   (3.2 V or 6.4 V, offline while the dock charges the laptop), and the
   partner's source capabilities in /sys/class/usb_power_delivery are garbled
   (6400 mV / 160 mA, 0 mV / 70 mA).

Suspend/resume with the driver bound was not tested.

Is this worth a quirk, given 1 and 3, or is it better to leave the device
unbound on this machine? I can test patches.

DMI:
  sys_vendor:     HP
  product_name:   HP EliteBook 865 16 inch G9 Notebook PC
  product_family: 103C_5336AN HP EliteBook
  board_name:     8990
  bios_version:   U82 Ver. 01.17.00
USB-C PD controller (from BIOS): TPS65994 8.5.0

--- a/drivers/usb/typec/ucsi/ucsi_acpi.c
+++ b/drivers/usb/typec/ucsi/ucsi_acpi.c
@@ -198,6 +198,13 @@
 	},
 	{
 		.matches = {
+			DMI_MATCH(DMI_SYS_VENDOR, "HP"),
+			DMI_MATCH(DMI_PRODUCT_NAME, "HP EliteBook 865 16 inch G9 Notebook PC"),
+		},
+		.driver_data = (void *)&ucsi_acer_ops,
+	},
+	{
+		.matches = {
 			DMI_MATCH(DMI_SYS_VENDOR, "LG Electronics"),
 			DMI_MATCH(DMI_PRODUCT_FAMILY, "LG gram PC"),
 			DMI_MATCH(DMI_PRODUCT_NAME, "90Q"),

Thanks,
<name>
```
