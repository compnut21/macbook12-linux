# MacBook8,1 / 9,1 / 10,1 (12" Retina MacBook) — Tip-to-Toe Motherboard & Kernel Map

Verified against live sysfs/PCI dumps, decompiled `DSDT.dsl` + `SSDT1..10` firmware tables, and macOS Ventura (`13.7`) kernel collections/kexts on **`MacBook10,1`** (2017, Boot ROM `529.140.2.0.0`).

> **Model Coverage Matrix (`8,1` vs `9,1` vs `10,1`):**
> - **`MacBook9,1` (2016, Skylake-Y) & `MacBook10,1` (2017, Kaby Lake-Y):** Share the same motherboard layout, `pmspFile=10` power policy, `106b:2003` NVMe, `14e4:43a3` Wi-Fi, `14e4:1570` FaceTimeHD, `CS4208` audio, and `APP000D` SPI topcase.
> - **`MacBook8,1` (2015, Broadwell-Y):** Shares the fanless chassis, identical `ThermalConfiguration` SFI curves, `14e4:43a3` Wi-Fi, `14e4:1570` camera, `CS4208` audio, and `APP000D` SPI topcase, with documented exceptions inline (`pmspFile=8`, `ProximityWake=0`, and `106b:2001` NVMe).

---

## Active Priority Milestones
1. **Thermal & Power Envelope (`thermald` upstream blacklist + `intel-rapl` PL1/PL2 profile)**
2. **Audio Codec (`CS4208` `0x10134208`, subsys `0x106b6600` -> mainline `sound/pci/hda/patch_cirrus.c`)**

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
- [x] **Thermal & Power Management (`X86PlatformPlugin`, `thermald`, `intel-rapl` — `8,1`, `9,1`, `10,1`):** *(PR Submitted to `intel/thermal_daemon` — Pending Merge)*
  - *Verified macOS Ventura (`X86PlatformPlugin.kext`):*
    - `ThermalConfiguration` (SFI EffortCurves & ThermalPressure thresholds) is **100% identical** across `MacBook8,1` (`Mac-BE0E8AC46FE800CC`), `MacBook9,1` (`Mac-9AE82516C7C6B903`), and `MacBook10,1` (`Mac-EE2EBD4B90B839A8`).
    - `IOPlatformPowerProfile` is identical between `9,1` and `10,1` (`pmspFile=10`, `CPUFloor=1000`, `BoostLimit=0`, `StandbyDelay=10800`, `StandbyDelayHigh=86400`, `StandbyBatteryThreshold=50`, `AutoPowerOff=True`); `8,1` uses `pmspFile=8` and adds `ProximityWake=0`.
    - **Apple Safe Sustained TDP (`FrequencyVectors` header):** `7.8 W` (`7,800 mW`) on `MacBook8,1` and `MacBook9,1`; `7.5 W` (`7,500 mW`) on `MacBook10,1` (above Intel's 4.5 W Y-series nominal rating, relying on passive chassis + `100°C` hardware `PROCHOT`).
    - **Unlocked Hardware Ceiling (`intel-rapl:0`):** Silicon accepts up to `15.0 W` PL1 (`constraint_0_power_limit_uw=15000000`) / `20.0 W` PL2 (`constraint_1_power_limit_uw=20000000`) before hitting `100°C` `PROCHOT`.
  - *Root Cause of `thermald` Bug:* `DSDT.dsl` exposes zero Intel DPTF (`INT3400`/`INT3403`) devices; `thermald` falls back to aggressive generic throttling.
  - *Upstream Target:* Submit DMI blacklist PR for `MacBook8,1`, `MacBook9,1`, and `MacBook10,1` to `intel/thermal_daemon` (`src/thd_engine.cpp`).
- [ ] **Audio (`00:1f.3` Intel HDA `8086:9d71` -> Cirrus Logic `CS4208` `0x10134208`, subsys `0x106b6600` — `8,1`, `9,1`, `10,1`):**
  - *Verified Hardware:* Codec `CS4208` (`0x10134208`, subsystem `0x106b6600` on `10,1`) + Intel HDMI (`0x8086280b`). Out-of-tree `macbook12-audio-driver` (`patch_cirrus_a1534_setup.h` + `patch_cirrus_a1534_pcm.h`) provides full A1534 verb/PCM support.
  - *Upstream Target:* Port A1534 `CS4208` (`0x106b6600` + `8,1`/`9,1` SSIDs) fixup cleanly into mainline `sound/pci/hda/patch_cirrus.c`.
- [ ] **System Sleep (`s2idle` / `S3`) & Hibernate (`S4` / `S5`) — `8,1`, `9,1`, `10,1`):**
  - *Verified on `10,1`:* `DSDT.dsl` and `SSDT1..10` define `_S0`, `_S4`, `_S5`, and `LPS0` — **`_S3` is completely absent from firmware**. S3 (`deep`) does not exist on `10,1`; `s2idle` is the sole hardware sleep state.
  - *Hibernate (`S4`):* Apple EFI rejects standard Linux ACPI S4 platform sleep and immediately cold-reboots mid-save; `HibernateMode=shutdown` (ACPI S5 poweroff after image write) is required.
  - *Pending Verification:* Confirm `MacBook8,1` DSDT `_S3` status on friend's machine, and test full `s2idle` + `S5` hibernate cycle on `10,1` under `acpi_osi=Darwin`.
- [ ] **NVMe Storage (`00:1c.0` `RP01` -> `01:00.0` Apple NVMe — `9,1`/`10,1`: `106b:2003`; `8,1` Exception: `106b:2001`):**
  - *Verified macOS Ventura (`IONVMeFamily.kext`) & DSDT (`10,1`):* `IONVMeController` binds to ACPI `SSD0` (`Found ACPI device`), runs `ShutdownNVMe()`, and calls `ToggleControllerPower()` which invokes `RP01._PS3` / `_PS0` (GPIOs `0x02070001`, `0x02040016` + L2/L3 + `SSD0.CLAS == 1` wait) — gated on `OSDW() == 1` (`_OSI("Darwin")`). Without `Darwin`, `D3cold` wedges `106b:2003` on wake unless `d3cold_allowed=0` (`pci_fixup_no_d3cold`).
  - *`8,1` Exception:* `MacBook8,1` uses `106b:2001` (`NVME_QUIRK_SINGLE_VECTOR | NVME_QUIRK_QDEPTH_ONE`).
  - *Pending Verification:* Test `acpi_osi=Darwin` on live boot; submit `pci_fixup_no_d3cold` (`drivers/pci/quirks.c`) / `osi_darwin` (`drivers/acpi/osi.c`) upstream.
- [ ] **Wi-Fi (`00:1d.0` `RP09` -> `02:00.0` Broadcom BCM4350 `14e4:43a3`, subsys `106b:0168` — `8,1`, `9,1`, `10,1`):**
  - *Verified DSDT (`10,1`):* `RP09._PS3` (`APPD`: cuts `EC.APWC`, asserts reset GPIO `0x02060006`, enters L2/L3) and `_PS0` (`APPU` + `WAPS` PCI config `0x120`/`0x124` programming) only run when `OSDW() == 1`. Also logs missing `txcap_blob` / `clm_blob` (`err=-2`) in `brcmfmac`.
  - *Pending Verification:* Test `brcmfmac` across `s2idle` under `acpi_osi=Darwin`.
- [ ] **FaceTimeHD Camera (`00:1d.1` `RP10` -> `03:00.0` Broadcom `14e4:1570` — `8,1`, `9,1`, `10,1`):**
  - *Verified Source & DSDT:* `patjak/facetimehd` (`0.7.0.1`) already evaluates `RP10.CMRA.CMPE(1)` (GPIO `0x02000010` + ASPM/L23), but stock `bdc_pci` conflicts (`blacklist bdc_pci` required) and `fthd_pci_suspend()` calls `fthd_pci_remove()` instead of native PM.
- [ ] **Bluetooth (`00:1e.0` `URT0` -> `BCM2E7C` UART `hci_uart_bcm` — `8,1`, `9,1`, `10,1`):**
  - *Verified Hardware & DSDT:* Kernel logs `Unexpected number of ACPI GPIOs: 0` because `DSDT.dsl` places Bluetooth power/reset in `BLTH.BTPU`/`BTPD`/`BTLP` (GPIO `0x02010002` + `EC.BTPC`) instead of `_CRS` GPIO resources.
- [ ] **USB-C Power Delivery & DisplayPort Alt-Mode (`00:15.2` `I2C2` -> `APPLE-I2C-HPM0` at `0x38` — `8,1`, `9,1`, `10,1`):**
  - *Verified DSDT:* Exposed via `APPLE-I2C-HPM0` (`i2cAddress=0x38`, `sclHz=400kHz`, `powerStrategy="BT"`).
- [ ] **SMC, Ambient Light Sensor & SSD UART (`APP0001`, `ACPI0008` `ALS0`, `APPLE-UART-SSDC` — `8,1`, `9,1`, `10,1`):**
  - *Verified Hardware:* `applesmc` + `acpi_als` loaded; `APPLE-UART-SSDC` (`00:19.0`) provides SSD telemetry UART (`1250000` baud).
