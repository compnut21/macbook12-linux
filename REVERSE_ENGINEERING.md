# MacBook10,1 (2017 12" Retina MacBook) — Tip-to-Toe Motherboard & Kernel Map

Every entry below is verified against live sysfs/PCI dumps, decompiled `DSDT.dsl` firmware tables, and installed driver sources on `MacBook10,1` (Boot ROM `529.140.2.0.0`).

---

## Tip-to-Toe Motherboard Milestone Checklist

### Standard Intel Kaby Lake-Y / Sunrise Point-LP Silicon (No Apple Quirk Needed)
- [x] `00:00.0` Host Bridge (`8086:590c`, subsys `106b:0178`) — `skl_uncore` (standard)
- [x] `00:02.0` Intel HD Graphics 615 (`8086:591e`, subsys `106b:0178`) — `i915` (standard; `PNLF` / `APP0002` backlight)
- [x] `00:14.0` Sunrise Point-LP xHCI USB 3.0 (`8086:9d2f`) — `xhci_pci` (standard; `XHC1` wake disabled for `s2idle`)
- [x] `00:15.0` Serial IO I2C #0 (`8086:9d60`) — `intel-lpss` (standard)
- [x] `00:16.0` CSME HECI #1 (`8086:9d3a`) — `mei_me` (standard)
- [x] `00:1f.0` / `00:1f.2` / `00:1f.4` LPC (`8086:9d4b`), PMC (`8086:9d21`), SMBus (`8086:9d23`) — `i801_smbus` (standard)

### Apple-Specific Subsystems & Firmware Quirks
- [x] **`00:1e.3` SPI #1 -> `APP000D` (`applespi` Keyboard & Trackpad):**
  - *Verified Root Cause:* Keyboard reports `BUS_SPI` (`0x001c`) with `vendor=0x0000, product=0x0000` (trackpad reports `0x06cb:0x0417`). Upstream `libinput` only matched `0x05AC`.
  - *Upstream Status:* Merge Request submitted to FreeDesktop `libinput` (`50-system-apple.quirks`).
- [x] **System Sleep (`S3` vs `s2idle`) & Hibernate (`S4` vs `S5`):**
  - *Verified Root Cause:* `DSDT.dsl` contains `_S0`, `_S4`, `_S5`, and `LPS0` — **no `_S3` exists in firmware**. Apple EFI rejects Linux ACPI S4 platform transitions and immediately reboots unless `HibernateMode=shutdown` (ACPI S5) is used.
  - *Definitive Fix:* `mem_sleep_default=s2idle` + `HibernateMode=shutdown` (candidates for `systemd` / kernel DMI quirks).
- [ ] **`00:1c.0` (`RP01`) -> `01:00.0` Apple S3X NVMe (`106b:2003` rev `12`):**
  - *Verified DSDT:* `RP01._PS3` / `_PS0` power-rail GPIOs (`0x02070001`, `0x02040016`) and link L2/L3 transitions only run when `OSDW() == 1` (`_OSI("Darwin")`).
  - *Next Verification:* Test `acpi_osi=Darwin` on live boot + cross-check macOS Ventura `IONVMeFamily.kext`; submit `pci_fixup_no_d3cold` (`drivers/pci/quirks.c`) / `osi_darwin` (`drivers/acpi/osi.c`) upstream.
- [ ] **`00:1d.0` (`RP09`) -> `02:00.0` Broadcom BCM4350 Wi-Fi (`14e4:43a3`, subsys `106b:0168`):**
  - *Verified DSDT:* `RP09._PS3` (`APPD`) / `_PS0` (`APPU` + `WAPS` PCI config `0x120`/`0x124` programming) only execute when `OSDW() == 1`. Also check missing `txcap_blob` / `clm_blob` in `brcmfmac` vs macOS Ventura `AirPortBrcmNIC`.
  - *Next Verification:* Test `acpi_osi=Darwin` suspend/resume with `brcmfmac`.
- [ ] **`00:1d.1` (`RP10`) -> `03:00.0` Broadcom FaceTimeHD Camera (`14e4:1570`):**
  - *Verified Source & DSDT:* `patjak/facetimehd` (`0.7.0.1`) already calls `RP10.CMRA.CMPE(1)` (GPIO `0x02000010` + ASPM/L23), but stock `bdc_pci` conflicts (`blacklist bdc_pci` required) and `fthd_pci_suspend()` tears down the device (`fthd_pci_remove`) instead of native PM.
  - *Next Verification:* Compare `AppleCameraInterface.kext` power/suspend flow in Ventura `.qcow2`.
- [ ] **`00:1f.3` Intel HD Audio (`8086:9d71`) -> Cirrus Logic `CS4208` (`0x10134208`, subsys `0x106b6600`):**
  - *Verified Hardware:* Codec `CS4208` (`0x10134208`, subsystem `0x106b6600`) + Intel Kabylake HDMI (`0x8086280b`). Currently driven out-of-tree via `macbook12-audio-driver` HDA verb replay.
  - *Upstream Target:* Mainline `sound/pci/hda/patch_cirrus.c` subsystem quirk for `0x106b6600`.
- [ ] **`00:1e.0` (`URT0`) -> `BCM2E7C` Broadcom Bluetooth UART (`hci_uart_bcm`):**
  - *Verified Hardware & DSDT:* Kernel logs `Unexpected number of ACPI GPIOs: 0` because `DSDT.dsl` puts Bluetooth power/reset in `BLTH.BTPU`/`BTPD`/`BTLP` (GPIO `0x02010002` + `EC.BTPC`) rather than `_CRS` GPIO resources.
  - *Next Verification:* Check Bluetooth suspend/wake stability and whether `hci_bcm.c` needs an ACPI/DMI quirk for `BCM2E7C`.
- [ ] **`00:15.2` (`I2C2`) -> `APPLE-I2C-HPM0` (USB-C PD / DisplayPort Alt-Mode Controller at `0x38`):**
  - *Verified DSDT:* Exposed via `APPLE-I2C-HPM0` (`_DSM` properties: `i2cAddress=0x38`, `sclHz=400kHz`, `powerStrategy="BT"`).
  - *Next Verification:* Check `apple_hpm` / Type-C PD / external display hotplug behavior.
- [ ] **`APP0001` (AppleSMC) & `ACPI0008` (`ALS0` Ambient Light Sensor):**
  - *Verified Hardware:* `applesmc` + `acpi_als` loaded; fanless passive chassis with 100°C firmware thermal limit (`thermald` must be masked to prevent premature throttling).
- [ ] **`00:19.0` (`URT2`) -> `APPLE-UART-SSDC`:**
  - *Verified DSDT:* Apple SSD controller telemetry/debug UART (`1250000` baud).
