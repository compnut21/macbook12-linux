# MacBook10,1 (12" Retina MacBook 2017) Linux Kernel & Hardware Reverse Engineering

Upstream-focused reverse engineering, decompiled ACPI (`DSDT`/`SSDT`), and kernel quirks for the 12-inch Retina MacBook (`MacBook10,1`, and sibling `MacBook8,1` / `MacBook9,1` models).

## Key ACPI Findings (`DSDT.dsl`)
- **No ACPI S3 (`_S3` absent):** Firmware only exposes `_S0`, `_S4`, and `_S5`, plus `LPS0` (`s2idle` Modern Standby).
- **`_OSI("Darwin")` (`OSDW()`) gates native power management:**
  - `PCI0._OSC`: Denies native PCIe PME/ASPM/hotplug control unless `OSDW() == 1`.
  - `RP01` (`00:1c.0`, Apple S3X NVMe `106b:2003`): `_PS3` / `_PS0` power-gate GPIOs (`0x02070001`, `0x02040016`) and link L2/L3 transitions only execute when `OSDW() == 1`.
  - `RP09` (`00:1d.0`, Broadcom `BCM4350` `14e4:43a3`): `_PS3` (`APPD`) / `_PS0` (`APPU` + `WAPS` PCI config programming) only execute when `OSDW() == 1`.
  - `RP10.CMRA` (`00:1d.1`, Broadcom `FaceTimeHD` `14e4:1570`): Exposes `CMPE(0/1)` for GPIO `0x02000010` power gating and PCIe ASPM/L23 sequencing.
