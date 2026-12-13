# MacBook8,1 / 9,1 / 10,1 (12" Retina MacBook) — Tip-to-Toe Motherboard & Kernel Map

Verified against live sysfs/PCI dumps, decompiled `DSDT.dsl` + `SSDT1..10` firmware tables, and installed driver sources on **`MacBook10,1`** (2017, Boot ROM `529.140.2.0.0`).

> **Model Coverage Note (`8,1` vs `9,1` vs `10,1`):**
> - **`MacBook9,1` (2016, Skylake-Y) & `MacBook10,1` (2017, Kaby Lake-Y):** Share the same board architecture (`106b:2003` NVMe, `14e4:43a3` Wi-Fi, `14e4:1570` FaceTimeHD, `CS4208` audio, `APP000D` SPI topcase).
> - **`MacBook8,1` (2015, Broadwell-Y):** Shares the chassis, `14e4:43a3` Wi-Fi, `14e4:1570` camera, `CS4208` audio, and `APP000D` SPI topcase, with notable exceptions documented inline below (e.g., `106b:2001` NVMe controller).

---

## Tip-to-Toe Motherboard Milestone Checklist

### 1. Standard Intel PCH / SoC Silicon (No Apple Quirk Needed)
- [x] **CPU / Host Bridge:** `8086:590c` (`10,1` Kaby Lake-Y) / Skylake-Y (`9,1`) / Broadwell-Y (`8,1`), subsys `106b:0178` — `skl_uncore` (standard)
- [x] **Integrated Graphics:** `8086:591e` (`10,1` HD 615) / HD 515 (`9,1`) / HD 5300 (`8,1`) — `i915` + `PNLF` (`APP0002`) backlight
- [x] **USB 3.0 xHCI:** `8086:9d2f` (`9,1`/`10,1` Sunrise Point-LP) — `xhci_pci` (standard; `XHC1` wake disabled for `s2idle`)
- [x] **Serial IO I2C #0:** `8086:9d60` — `intel-lpss` (standard)
- [x] **CSME HECI #1:** `8086:9d3a` — `mei_me` (standard)
- [x] **LPC / PMC / SMBus:** `8086:9d4b` / `8086:9d21` / `8086:9d23` — `i801_smbus` (standard)

### 2. Apple-Specific Subsystems & Firmware Quirks
- [x] **Input (`00:1e.3` SPI #1 -> `APP000D` `applespi` Keyboard & Trackpad — `8,1`, `9,1`, `10,1`):**
  - *Verified Root Cause:* Mainline `applespi` (`BUS_SPI = 0x001c`) exposes the keyboard (`/dev/input/event5`) with `vendor=0x0000, product=0x0000` (trackpad: `0x06cb:0x0417`). Upstream `libinput` only matched `0x05AC`.
  - *Upstream Status:* Merge Request submitted to FreeDesktop `libinput` (`50-system-apple.quirks`).
- [ ] **System Sleep (`s2idle` / `S3`) & Hibernate (`S4` / `S5`) — `8,1`, `9,1`, `10,1`:**
  - *Verified on `10,1`:* `DSDT.dsl` and `SSDT1..10` define `_S0`, `_S4`, `_S5`, and `LPS0` — **`_S3` is completely absent from firmware**. S3 (`deep`) does not exist on `10,1`; `s2idle` is the sole hardware sleep state (`mem_sleep_default=s2idle`).
  - *Hibernate (`S4`):* Apple EFI rejects standard Linux ACPI S4 platform sleep and immediately cold-reboots mid-save; `HibernateMode=shutdown` (ACPI S5 poweroff after image write) is required.
  - *8,1 / 9,1 Exception Check (Pending Verification):* Confirm whether `MacBook8,1` (Broadwell) DSDT exposes `_S3` or is also `LPS0`/`s2idle`-only, and test full `s2idle` + `S5` hibernate cycle on `10,1` under `acpi_osi=Darwin`.
- [ ] **NVMe Storage (`00:1c.0` `RP01` -> `01:00.0` Apple NVMe — `9,1`/`10,1`: `106b:2003`; `8,1` Exception: `106b:2001`):**
  - *Verified DSDT (`10,1`):* `RP01._PS3` / `_PS0` power-rail GPIOs (`0x02070001`, `0x02040016`), L2/L3 link transitions, and `SSD0.CLAS == 1` polling only execute when `OSDW() == 1` (`_OSI("Darwin")`). Without `Darwin`, `D3cold` wedges `106b:2003` on wake unless `d3cold_allowed=0` (`pci_fixup_no_d3cold`).
  - *`8,1` Exception:* `MacBook8,1` uses `106b:2001` (already carries `NVME_QUIRK_SINGLE_VECTOR | NVME_QUIRK_QDEPTH_ONE` in `drivers/nvme/host/pci.c`).
  - *Next Verification:* Boot `10,1` with `acpi_osi=Darwin` + inspect Ventura `IONVMeFamily.kext`; submit `pci_fixup_no_d3cold` (`drivers/pci/quirks.c`) / `osi_darwin` (`drivers/acpi/osi.c`) upstream.
- [ ] **Wi-Fi (`00:1d.0` `RP09` -> `02:00.0` Broadcom BCM4350 `14e4:43a3`, subsys `106b:0168` — `8,1`, `9,1`, `10,1`):**
  - *Verified DSDT (`10,1`):* `RP09._PS3` (`APPD`: cuts `EC.APWC`, asserts reset GPIO `0x02060006`, enters L2/L3) and `_PS0` (`APPU` + `WAPS` PCI config `0x120`/`0x124` programming) only run when `OSDW() == 1`. Also logs missing `txcap_blob` / `clm_blob` (`err=-2`) in `brcmfmac`.
  - *Next Verification:* Test `brcmfmac` across `s2idle` under `acpi_osi=Darwin` and check Ventura `AirPortBrcmNIC` blobs.
- [ ] **FaceTimeHD Camera (`00:1d.1` `RP10` -> `03:00.0` Broadcom `14e4:1570` — `8,1`, `9,1`, `10,1`):**
  - *Verified Source & DSDT:* `patjak/facetimehd` (`0.7.0.1`) already evaluates `RP10.CMRA.CMPE(1)` (GPIO `0x02000010` + ASPM/L23), but stock `bdc_pci` conflicts (`blacklist bdc_pci` required) and `fthd_pci_suspend()` calls `fthd_pci_remove()` instead of native PM.
  - *Next Verification:* Compare `AppleCameraInterface.kext` power/suspend sequence in Ventura `.qcow2`.
- [ ] **Audio (`00:1f.3` Intel HDA `8086:9d71` -> Cirrus Logic `CS4208` `0x10134208`, subsys `0x106b6600` — `8,1`, `9,1`, `10,1`):**
  - *Verified Hardware:* Codec `CS4208` (`0x10134208`, subsystem `0x106b6600` on `10,1`) + Intel HDMI (`0x8086280b`). Currently driven out-of-tree via `macbook12-audio-driver` HDA verb replay.
  - *Upstream Target:* Mainline `sound/pci/hda/patch_cirrus.c` subsystem quirk for `0x106b6600` (and verify `8,1` / `9,1` subsystem IDs).
- [ ] **Bluetooth (`00:1e.0` `URT0` -> `BCM2E7C` UART `hci_uart_bcm` — `8,1`, `9,1`, `10,1`):**
  - *Verified Hardware & DSDT:* Kernel logs `Unexpected number of ACPI GPIOs: 0` because `DSDT.dsl` places Bluetooth power/reset in `BLTH.BTPU`/`BTPD`/`BTLP` (GPIO `0x02010002` + `EC.BTPC`) instead of `_CRS` GPIO resources.
  - *Next Verification:* Verify Bluetooth suspend/wake stability and `hci_bcm.c` ACPI/DMI quirk requirements.
- [ ] **USB-C Power Delivery & DisplayPort Alt-Mode (`00:15.2` `I2C2` -> `APPLE-I2C-HPM0` at `0x38` — `8,1`, `9,1`, `10,1`):**
  - *Verified DSDT:* Exposed via `APPLE-I2C-HPM0` (`i2cAddress=0x38`, `sclHz=400kHz`, `powerStrategy="BT"`).
  - *Next Verification:* Verify USB-C PD role swap, charging, and external DP alt-mode hotplug behavior.
- [ ] **SMC, Ambient Light Sensor & Passive Thermals (`APP0001`, `ACPI0008` `ALS0` — `8,1`, `9,1`, `10,1`):**
  - *Verified Hardware:* `applesmc` + `acpi_als` loaded; fanless passive chassis with 100°C firmware thermal ceiling (`thermald` must be masked to prevent premature throttling).
- [ ] **SSD Telemetry UART (`00:19.0` `URT2` -> `APPLE-UART-SSDC` — `9,1`, `10,1`):**
  - *Verified DSDT:* Apple SSD controller debug/telemetry UART (`1250000` baud).
