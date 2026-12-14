# MacBook8,1 / 9,1 / 10,1 (12" Retina MacBook, Model A1534) — Linux Kernel & Hardware Reverse Engineering

Upstream-focused reverse engineering, decompiled ACPI (`DSDT`/`SSDT`), macOS Ventura (`13.7`) kext analysis, and Linux kernel fixes for the 12-inch Retina MacBook (`MacBook8,1`, `MacBook9,1`, and `MacBook10,1`).

See [`REVERSE_ENGINEERING.md`](REVERSE_ENGINEERING.md) for the complete register-level hardware map, GPIO/PCI tables, and verification proofs.

---

## Current Project Status

### 🟢 Working Out of the Box (Modern Kernels with `_OSI("Darwin")`)
Mainline Linux (`drivers/acpi/osi.c`, verified on `6.14.0-37` and `7.3.8`) automatically enables `_OSI("Darwin")` (`OSDW() == 1`) via DMI match on `Apple Inc.`, unlocking Apple's native ACPI power methods:
* **PCIe Native Power & Capability Control (`PCI0._OSC`):** Grants native OS control over PCIe PME, ASPM, hotplug, and LTR.
* **Wi-Fi (`Broadcom BCM4350`, `14e4:43a3`):** `RP09._PS3` / `_PS0` power-gating and PCI config programming work cleanly across `s2idle` suspend/resume without userspace PCI remove/rescan scripts.
* **Smart Battery (`SBS0` / `BAT0`), SMC (`applesmc`), & Ambient Light Sensor (`acpi_als`):** Bind and report telemetry natively.
* **Display & Backlight (`i915` + `APP0002` `PNLF`) & USB 3.0 (`xhci_pci`):** Full hardware acceleration and brightness control.

### 🔵 Upstream PRs / MRs Submitted (Pending Merge)
* **Keyboard & Trackpad (`APP000D` `applespi`):** Merge Request submitted to FreeDesktop `libinput` (`50-system-apple.quirks`) to match `applespi`'s `0x0000:0x0000` SPI keyboard device ID alongside `0x05AC`.
* **Thermal & Power Envelope (`thermald`):** Pull Request submitted to `intel/thermal_daemon` (`src/thd_engine.cpp`) to DMI-blacklist `MacBook8,1`, `MacBook9,1`, and `MacBook10,1` (preventing false generic throttling on systems with zero Intel DPTF devices).

### 🟡 Working via Local Patches / Configuration Workarounds
* **System Sleep (`s2idle`):** Firmware omits ACPI `_S3` (`_S0`, `_S4`, `_S5`, and `LPS0` only). `s2idle` works reliably once `mem_sleep_default=s2idle` is set and NVMe `D3cold` is disabled (`d3cold_allowed=0`).
* **Hibernate (`S5`):** Apple EFI cold-reboots on standard ACPI S4 platform sleep; works using `HibernateMode=shutdown` (ACPI S5 poweroff).
* **Internal Audio (`Cirrus Logic CS4208` + 4x `MAX98721` Amps):** Functional via out-of-tree HDA setup + PipeWire 4-channel crossover (`macbook12-audiodsp`), with macOS anti-thump GPIO/TDM delays (`75 ms` / `20 ms` / `12 ms`) identified.
* **FaceTimeHD Camera (`Broadcom 14e4:1570`):** Works via out-of-tree `patjak/facetimehd` (`0.7.0.1`) with `blacklist bdc_pci`.

### 🔴 Still Broken / Active Reverse-Engineering Targets
* **NVMe `D3cold` Wake Cascade (`Apple S3X`, `106b:2003`):** Cutting SSD power rails in `RP01._PS3` (`D3cold`) wedges the controller on wake (`I/O error` cascade), even with `NVME_QUIRK_FORCE_NO_SIMPLE_SUSPEND`. Disassembling macOS `IONVMeFamily.kext` (`ToggleControllerPower()`) to identify the missing post-`_PS0` re-initialization sequence.
* **Bluetooth (`BCM2E7C` UART `hci_uart_bcm`):** Fails to probe (`Unexpected number of ACPI GPIOs: 0`) because `DSDT.dsl` places power/reset GPIOs inside custom ACPI methods (`BLTH.BTPU`/`BTPD`) rather than `_CRS`.
* **Mainline Audio Upstream (`sound/pci/hda/patch_cirrus.c`) & TRRS Headset Mic Detection:** Converting `A1534` setup into declarative mainline HDA tables and enabling `Pin 0x18` `VREF_80` + `GPIO 4/5` (`CHDFET`/`USDFET`) for 4-pole TRRS headset mic/button sensing.
* **Keyboard Backlight Suspend (`applespi.c`) & FaceTimeHD Native PM:** Adding `LED_CORE_SUSPENDRESUME` to `spi::kbd_backlight` and replacing `fthd_pci_remove()` suspend workaround with native PM.
