# MacBook10,1 (2017 12" Retina MacBook) — Verified Hardware & Kernel Findings

Every entry below is verified against live sysfs/PCI dumps, decompiled `DSDT.dsl` firmware tables, and installed driver sources on `MacBook10,1` (Boot ROM `529.140.2.0.0`). Unverified items are explicitly marked **Pending Verification**.

---

## 1. Confirmed Upstream Targets (Definitive Root Causes)

### A. Input: `applespi` Keyboard Vendor ID (`libinput`)
- **Proven Fact:** The mainline `applespi` driver (`BUS_SPI = 0x001c`) exposes the internal keyboard (`/dev/input/event5`) with `vendor=0x0000, product=0x0000`, whereas the touchpad (`/dev/input/event6`) reports `vendor=0x06cb, product=0x0417`.
- **Root Cause:** Upstream `quirks/50-system-apple.quirks` restricted `[Apple Internal Keyboard (SPI)]` to `MatchVendor=0x05AC`, causing `AttrKeyboardIntegration=internal` to fail on mainline `applespi` and breaking disable-while-typing.
- **Status:** **MR Submitted** to FreeDesktop `libinput` (`[Apple Internal Keyboard (SPI) applespi driver]` matching `MatchBus=spi` + `MatchVendor=0x0000`).

### B. Sleep Architecture: No Hardware/Firmware ACPI S3 (`_S3` Absent)
- **Proven Fact:** Decompiled `DSDT.dsl` defines `_S0`, `_S4`, and `_S5`, plus `Method (LPS0) { Return (One) }`. **`_S3` does not exist in firmware.**
- **Conclusion:** S3 (`deep`) suspend is impossible on this hardware/firmware; macOS exclusively uses `s2idle` (`LPS0` Modern Standby). `mem_sleep_default=s2idle` (or upstream DMI quirk) is the only valid sleep mode.
- **Hibernate (`S4`):** Apple EFI rejects standard ACPI S4 platform transitions and reboots mid-save; `HibernateMode=shutdown` (ACPI S5 poweroff after image write) is required for reliable hibernation.

### C. Apple S3X NVMe Controller (`0000:01:00.0`, PCI ID `106b:2003` rev `12`)
- **Proven Fact (DSDT):** Root port `RP01` (`0x001C0000`) gates `_PS3` and `_PS0` power-rail sequencing (GPIOs `0x02070001` and `0x02040016` + PCIe L2/L3 link transitions + waiting for `SSD0.CLAS == 1`) behind `If (OSDW ())` (`_OSI("Darwin")`).
- **Proven Fact (Linux):** Without `acpi_osi=Darwin`, Linux cuts PCIe power (`D3cold`) without running `RP01._PS3`, wedging `106b:2003` on resume unless `d3cold_allowed=0` (`pci_fixup_no_d3cold` in `drivers/pci/quirks.c`) and `nvme_core.default_ps_max_latency_us=0` are set.
- **Action Plan:**
  1. **Pending Verification:** Test `acpi_osi=Darwin` on live boot to confirm whether `RP01._PS3`/`_PS0` natively powers down and restores `106b:2003` across `s2idle` without `d3cold_allowed=0`.
  2. **Definitive Fallback / Mainline Kernel Quirk:** If `106b:2003` still fails D3cold under `acpi_osi=Darwin`, submit `DECLARE_PCI_FIXUP_FINAL(PCI_VENDOR_ID_APPLE, 0x2003, pci_fixup_no_d3cold);` to `drivers/pci/quirks.c` (and `NVME_QUIRK_NO_APST` if required).

### D. Broadcom BCM4350 Wi-Fi (`0000:02:00.0`, PCI ID `14e4:43a3` rev `05`)
- **Proven Fact (DSDT):** Root port `RP09` (`0x001D0000`) gates `_PS3` (`APPD`: cuts `EC.APWC`, asserts reset GPIO `0x02060006`, enters L2/L3) and `_PS0` (`APPU` + `WAPS`, which reprograms `ARPT` PCI config registers `0x120`/`0x124` to `0x0438` / `0x0168106B`) behind `If (OSDW ())`.
- **Root Cause:** Without `_OSI("Darwin")`, `RP09._PS3` and `_PS0` are complete no-ops, leaving `BCM4350` uninitialized across `s2idle` unless `brcmfmac` is unloaded/reloaded.
- **Pending Verification:** Verify `brcmfmac` suspend/resume behavior under `acpi_osi=Darwin`.

### E. PCI Express Native Control (`PCI0._OSC`) & `_OSI("Darwin")`
- **Proven Fact (DSDT line 2496):** `\_SB_.PCI0._OSC` checks `If ((One == OSDW ()))` before granting OS native control (`NHPG`, `NPME`); otherwise it clears bit 0 (`Local0 &= 0xFFFFFFFE`) and denies native PCIe PME/ASPM/hotplug control.
- **Note on Side Effects of `acpi_osi=Darwin`:**
  - Disables `PNP0C0A` (`BAT0`) and enables `ACPI0001` (`SMB0` / `SBS0` Smart Battery via `CONFIG_ACPI_SBS`).
  - Returns empty `_CRS` on `SPI1` / `SPIT` (`APP000D`), relying on mainline `applespi`'s `_DSM` property fallback (`spiSclkPeriod`, `resetA2RUsec`, etc.).

### F. Audio Codec: Cirrus Logic `CS4208` (`0x10134208`, Subsystem `0x106b6600`)
- **Proven Fact:** `/proc/asound/card*/codec#*` identifies `Codec: Cirrus Logic CS4208`, `Vendor Id: 0x10134208`, `Subsystem Id: 0x106b6600` (paired with Intel Kabylake HDMI `0x8086280b`).
- **Upstream Target:** Mainline `sound/pci/hda/patch_cirrus.c` (translating the QEMU/macOS Ventura PCI verb trace from `macbook12-audio-driver` into a native `CS4208` subsystem fixup for `0x106b6600`).

### G. FaceTimeHD Camera (`0000:03:00.0`, PCI ID `14e4:1570`)
- **Proven Fact (DSDT & Driver Source):** `RP10.CMRA` exposes `CMPE(0/1)` (controlling GPIO `0x02000010`, PCIe ASPM, and L2/L3 state). Verified in `/usr/src/facetimehd-0.7.0.1/fthd_isp.c` that `patjak/facetimehd` **already invokes `CMPE(1)`** during `isp_enable_sensor()`.
- **System Requirement:** Stock `bdc_pci` conflicts with `14e4:1570` and must be blacklisted (`blacklist bdc_pci`).
- **Remaining Gap:** `fthd_pci_suspend()` currently tears down the entire PCI device (`fthd_pci_remove()`) and refuses suspend (`-EBUSY`) if a V4L2 handle is open, and `patjak/facetimehd` remains out-of-tree pending `v4l2-compliance` / `vb2` cleanup for `drivers/media/pci/`.

---

## 2. Local / Non-Upstreamable Tweaks (Community Installer Scope)
- **Thermal Management (`thermald`):** `MacBook10,1` is fanless (passive cooling only, firmware thermal ceiling 100°C). Default `thermald` profiles throttle aggressively below firmware limits and should be masked on `MacBook8,1` / `9,1` / `10,1`.
