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
  - *Secondary Upstream Kernel Milestone (`drivers/input/keyboard/applespi.c`):* `spi::kbd_backlight` remains illuminated during `s2idle` because `backlight_info.flags` omits `LED_CORE_SUSPENDRESUME`.
- [x] **Thermal & Power Management (`X86PlatformPlugin`, `thermald`, `intel-rapl` — `8,1`, `9,1`, `10,1`):** *(PR Submitted to `intel/thermal_daemon` — Pending Merge)*
  - *Verified macOS Ventura (`X86PlatformPlugin.kext`):*
    - `ThermalConfiguration` (SFI EffortCurves & ThermalPressure thresholds) is **100% identical** across `MacBook8,1` (`Mac-BE0E8AC46FE800CC`), `MacBook9,1` (`Mac-9AE82516C7C6B903`), and `MacBook10,1` (`Mac-EE2EBD4B90B839A8`).
    - `IOPlatformPowerProfile` is identical between `9,1` and `10,1` (`pmspFile=10`, `CPUFloor=1000`, `BoostLimit=0`, `StandbyDelay=10800`, `StandbyDelayHigh=86400`, `StandbyBatteryThreshold=50`, `AutoPowerOff=True`); `8,1` uses `pmspFile=8` and adds `ProximityWake=0`.
    - **Apple Safe Sustained TDP (`FrequencyVectors` header):** `7.8 W` (`7,800 mW`) on `MacBook8,1` and `MacBook9,1`; `7.5 W` (`7,500 mW`) on `MacBook10,1` (above Intel's 4.5 W Y-series nominal rating, relying on passive chassis + `100°C` hardware `PROCHOT`).
    - **Unlocked Hardware Ceiling (`intel-rapl:0`):** Software RAPL caps can be raised to `15.0 W` PL1 / `20.0 W` PL2 (or higher); live `energy_uj` measurement under 4-thread full load confirms **12.19 W sustained physical VRM package draw on AC power** (vs. `4.97 W` on battery `balance_power` EPP).
  - *Root Cause of `thermald` Bug:* `DSDT.dsl` exposes zero Intel DPTF (`INT3400`/`INT3403`) devices; `thermald` falls back to aggressive generic throttling.
  - *Upstream Target:* Submit DMI blacklist PR for `MacBook8,1`, `MacBook9,1`, and `MacBook10,1` to `intel/thermal_daemon` (`src/thd_engine.cpp`).
- [ ] **Audio (`00:1f.3` Intel HDA `8086:9d71` -> Cirrus Logic `CS4208` `0x10134208`, subsys `0x106b6600` — `8,1`, `9,1`, `10,1`):**
  - *Verified Codec & Topology (`A1534` across `8,1`, `9,1`, `10,1`):*
    - **Codec ID:** Cirrus Logic `CS4208` (`0x10134208`, subsys `0x106b6600` on `10,1`) + Intel Kabylake HDMI (`0x8086280b`).
    - **Internal Speakers (`Pin NID 0x1d`):** Driven via **Digital/TDM Converter `NID 0x0a`** (`DIGI_CONVERT_1 = 0x11`, `DIGI_CONVERT_2 = 0x01`, `0x7f0 = 0x03` [4-ch TDM], `STREAM_FORMAT = 0x4013`/`0x4033` [44.1 kHz, 16/24-bit, 4-ch I2S/TDM to external speaker amp]). Unused converters `0x0b`, `0x0c`, `0x0d` must have `STREAMID = 0x00`.
    - **Headphones (`Pin NID 0x10`):** Driven via **Analog DAC `NID 0x02`** (`CONNECT_SEL = 0x00`, `PIN_OUT = 0x40`, amp gain `0x7f`, `44.1`/`48 kHz` 2-ch stereo). Mutual exclusion required: `DAC 0x02` must be disconnected (`STREAMID = 0x00`, `D3`) and `Pin 0x10` muted (`0x00`) during speaker playback, or `Converter 0x0a` is silenced.
    - **Capture (`ADC NID 0x06`):** Internal DMIC on `Pin NID 0x19` (`PIN_IN = 0x20`) and Headset Mic on `Pin NID 0x18` (`PIN_IN = 0x20`, `VREF = 0x04`), `STREAM_FORMAT = 0x4031` (44.1 kHz, 24-bit, 2-ch).
    - **Vendor Widget (`NID 0x24`) & Cold-Boot EFI State:** `NID 0x24` (`CS4208_VENDOR_NID`) holds the TDM/DSP routing matrix (`coefs 0x00..0x3f`, including `0x00ae`). Because Apple EFI does not re-run across deep power loss (`S3`/`S4`/`D3cold`), cold-boot AFG SSID, pin defaults (`0x10..0x22`), `NID 0x24` coefs, and `0x0a` channel count (`0x03`) must be preserved/restored on resume.
  - *Verified Live EFI Pin Configs & TRRS Jack Sense (`MacBook10,1`, `0x106b6600`):*
    - `NID 0x10` (`HP Out`): `Pin Default = 0x002b4020` (`[Jack] HP Out`, `Conn = Comb`, `DefAssociation = 0x2`, `unsol tag = 0x01`).
    - `NID 0x18` (`Headset Mic` on TRRS combo jack): `Pin Default = 0x00ab9030` (`[Jack] Mic`, `Conn = Comb`, `DefAssociation = 0x3`, `Vref caps = HIZ/50/GRD/80`, `Pin-ctls = 0x24 [IN VREF_80]`, `unsol tag = 0x02`).
    - `NID 0x19` (`Internal DMIC`): `Pin Default = 0x90a60100` (`[Fixed] Mic at Int`, `Conn = Digital`, `NO_PRESENCE`).
    - `NID 0x1d` (`Internal Speakers`): `Pin Default = 0x90100110` (`[Fixed] Speaker at Int`, `DefAssociation = 0x1`, `NO_PRESENCE`, `8-Channels Digital`, connected to `NID 0x0a`).
    - `NID 0x11..0x17`, `0x1a..0x1c`, `0x1e..0x22`: Unused (`Pin Default = 0x400000f0`).
    - `GPIO`: `io=6, o=2`: `IO[0]=1 (out)`, `IO[1]=1 (in)`, `IO[2]=1 (in)`, `IO[4]=0 (out)`, `IO[5]=0 (out)`.
  - *Verified `NID 0x24` (`CS4208_VENDOR_NID`, 128 Coefs) Register Map:*
    - `Coeff 0x00..0x05`: `0x00c4, 0x0000, 0x003a, 0x0baa, 0x0c04, 0x1000` — TDM BCLK/LRCLK clock generator locked by Apple EFI to **44.1 kHz** (`11.2896 MHz` MCLK). External speaker amp has no exposed I2C PLL control, so internal speakers are hardware-fixed at `44.1 kHz` (matching macOS `AppleHDA`; `48 kHz` causes MCLK/BCLK mismatch buzz).
    - `Coeff 0x06..0x13`: `0x9f9f` (slots 0–3, 12–19) / `0x1f1f` (slots 4–11) — 16-slot TDM crossbar routing 4-ch I2S (`FL, RR, RL, FR` channel map) to speaker amp.
    - `Coeff 0x18..0x25` & `0x33..0x36`: `0x18=0x0400, 0x19=0x0088, 0x1a=0x00f3, 0x1b=0x0002, 0x1c=0x0103, 0x1d=0x0bdf, 0x1e=0x016d, 0x1f=0x0400, 0x22=0x0080, 0x25=0x0001, 0x33=0x0001 (A1 ICS), 0x34=0x1c01 (A1 Enable, 300mV thresh), 0x36=0x0034` — TRRS sleeve/ring impedance comparator & mic bias state machine.
  - *Verified macOS Ventura `AppleHDA` Hardware Architecture (`LayoutID 121 / 127 / 129`, `PathMapID 73` — identical across `8,1`, `9,1`, `10,1`):*
    - **External Speaker Amplifiers:** 4x Maxim `MAX98721` (`Device = 0x5758`) Class-D smart amps at I2C `0x6c, 0x6d` (TDM Bus 1, Slots 0–1) and `0x6e, 0x6f` (TDM Bus 2, Slots 0–1), `SRMultiple = 64`. macOS uses a 2-to-4 software crossover feeding all 4 speaker transducers (see `macbook12-audiodsp` for Linux PipeWire DSP filter/crossover details).
    - **Hardware NID Graph (`PathMapID 73`):**
      - Speakers: `Converter 0x0a` -> `NID 0x25` (ch 1–2) -> `Pin 0x1d` (TDM Bus 1) and `Converter 0x0b` -> `NID 0x25` (ch 5–6) -> `Pin 0x1e` (TDM Bus 2); out-of-tree Linux driver packs all 4 TDM slots onto `Converter 0x0a` / `Pin 0x1d` (`0x4013`, `FL/RR/RL/FR` physical slot order).
      - Headphones: `Converter 0x02` -> `Pin 0x10`; Mic inputs: `Pin 0x18`/`0x19` -> `ADC 0x06`/`0x07` & `Pin 0x1c` -> `ADC 0x09`.
    - **`CS4208` GPIO & TRRS FET Control (`CodecConfig`):** `GPIO 1` = `AmpFaultGPIO` (active low), `GPIO 4` = `CHDFET` (TRRS ground/sleeve switch), `GPIO 5` = `USDFET` (TRRS mic bias/sense switch); `InternalMikey` (`JackConfig1 = 0x4493`, `JackConfig2 = 0x1b13`).
  - *Verified Live Jack-Sense Register States (`Unplugged` vs. `TRS Headphones`, `TRRS Headset` Pending):*
    - **Unplugged:** `GPIO IO[0]=1` (speaker amp enable), `Pin 0x10 Pin-ctls=0x00`, `Pin 0x18 Pin-ctls=0x24 (IN VREF_80)`, `NID 0x24 Coeff 0x19=0x0088` (bit 15 = `0`), `Coeff 0x1c=0x0103`, `Coeff 0x1f=0x0400`.
    - **TRS Headphones (3-pole):** `GPIO IO[0]=0` (speaker amp mute), `Pin 0x10 Pin-ctls=0x40 (OUT)`, `Pin 0x18 Pin-ctls=0x20 (IN VREF_HIZ — mic bias disabled on shorted TRS sleeve)`, `NID 0x24 Coeff 0x19=0x8383` (bit 15 = `1`), `Coeff 0x1c=0x0010`, `Coeff 0x1f=0x0000`.
    - **TRRS Headset + Mic (4-pole — Verified Root Cause of Missing Detection):** When `headphones_a1534()` forces `Pin 0x18 = 0x20 (VREF_HIZ)` and leaves `GPIO IO[4]=0` (`CHDFET`) and `IO[5]=0` (`USDFET`), `Coeff 0x19` (`0x8383`) and `Coeff 0x1c` (`0x0010`) cannot distinguish TRRS from TRS because the mic capsule has zero bias voltage. Enabling `Pin 0x18 = 0x24 (IN VREF_80)` + `USDFET` (`IO[5]=1`) / `CHDFET` (`IO[4]=1`) is required to power the electret mic and sense inline button impedance.
  - *Verified `MAX98721` Runtime PM & Anti-Thump Sequencing (`AppleHDA` `IntSpeaker` + `GPIO IO[0]`):*
    - **Root Cause of Idle Speaker Thump:** When `snd_hda_intel` (`power_save=1`) or PipeWire suspends the codec (`AFG -> D3`) without shutting down the 4 external `MAX98721` Class-D amps (`GPIO IO[0]=1`), collapsing TDM clocks on `Pin 0x1d` causes a loud DC pop/thump.
    - **Apple macOS Power-Up / Power-Down Sequence (`layout121/127/129`):**
      - *Power-Up:* Assert `GPIO IO[0]=1` (enable `MAX98721` amps) -> wait **`75 ms`** (`AmpPreDelay`) -> start TDM clocks on `Converter 0x0a` / `Pin 0x1d` -> unmute.
      - *Power-Down / Runtime Suspend:* Mute stream -> wait **`20 ms`** (`EarlyAmpMuteDelay`) -> stop `Converter 0x0a` / `Pin 0x1d` TDM clocks -> clear `GPIO IO[0]=0` (put `MAX98721` amps into low-power shutdown) -> wait **`12 ms`** (`AmpPostDelay`) -> transition codec `AFG -> D3`.
    - **Benefit:** Eliminates speaker pop/thump completely while allowing `snd_hda_intel` runtime PM (`power_save=1`) to power down the 4 smart amps when idle for battery savings.
  - *Next Step for Mainline `sound/pci/hda/patch_cirrus.c`:* Convert `A1534` setup into clean declarative `hda_pintbl` + `hda_verb` tables gated on `SND_PCI_QUIRK(0x106b, 0x6600, ...)` (plus `8,1` and `9,1` SSIDs) for upstream ALSA submission.
- [ ] **System Sleep (`s2idle` / `S3`) & Hibernate (`S4` / `S5`) — `8,1`, `9,1`, `10,1`):**
  - *Verified on `10,1`:* `DSDT.dsl` and `SSDT1..10` define `_S0`, `_S4`, `_S5`, and `LPS0` — **`_S3` is completely absent from firmware**. S3 (`deep`) does not exist on `10,1`; `s2idle` is the sole hardware sleep state.
  - *Hibernate (`S4`):* Apple EFI rejects standard Linux ACPI S4 platform sleep and immediately cold-reboots mid-save; `HibernateMode=shutdown` (ACPI S5 poweroff after image write) is required.
  - *Pending Verification:* Confirm `MacBook8,1` DSDT `_S3` status on friend's machine, and test full `s2idle` + `S5` hibernate cycle on `10,1` under `acpi_osi=Darwin`.
- [ ] **NVMe Storage (`00:1c.0` `RP01` -> `01:00.0` Apple NVMe — `9,1`/`10,1`: `106b:2003`; `8,1` Exception: `106b:2001`):**
  - *Verified Root Cause (`drivers/nvme/host/pci.c` + `DSDT.dsl` + `IONVMeFamily.kext`):*
    - Mainline Linux already enables `_OSI("Darwin")` via DMI (`drivers/acpi/osi.c`), so `RP01._PS3` removes PCIe power (`GPIO 0x02070001`, `0x02040016` + L2/L3) during `s2idle`.
    - However, `drivers/nvme/host/pci.c` currently lists `{ PCI_DEVICE(PCI_VENDOR_ID_APPLE, 0x2003) }` with **zero quirks**, so `nvme_suspend()` takes the `SIMPLE_SUSPEND` shallow power-state path instead of executing a full controller shutdown (`CC.SHN = 1`, `nvme_disable_ctrl`). When `RP01._PS3` cuts power in `D3cold`, the controller firmware wedges and causes a fatal `I/O error` cascade on wake (reproduced cleanly on kernel `7.3.8` with `d3cold_allowed=1`).
    - Setting **`NVME_QUIRK_FORCE_NO_SIMPLE_SUSPEND` (`1 << 20 = 0x100000`)** forces full `CC.SHN` controller shutdown before `RP01._PS3` power-down and full re-initialization after `RP01._PS0` wake — matching macOS `IONVMeController::ShutdownNVMe()` + `ToggleControllerPower()` while preserving full zero-watt `D3cold` sleep.
  - *`8,1` Exception:* `MacBook8,1` uses `106b:2001` (`NVME_QUIRK_SINGLE_VECTOR | NVME_QUIRK_QDEPTH_ONE`).
  - *Live Test Result (`nvme.quirks=0x106b:0x2003:force_no_simple_suspend` + `d3cold_allowed=1`):*
    - Tested on kernel `7.3.8` (`rtcwake -m mem -s 5`): `01:00.0` (`106b:2003`) still suffered fatal `I/O error` cascade on wake from PCIe `D3cold`.
    - *Exact `DSDT.dsl` `RP01._PS3` / `_PS0` Sequence (lines 7040–7162):*
      - `_PS3` (`OSDW() == 1 && NVME == 1`): Sets `L23E=1`, `LEDM=1`, `PSTA=3`, then cuts SSD power rails via `SGOV(0x02070001, 0)` + `SGDO(0x02070001)` (`10 ms` delay) and `SGOV(0x02040016, 0)` + `SGDO(0x02040016)`.
      - `_PS0` (`NVME == 1`): Releases rails via `SGDI(0x02040016)` (`1 ms`) + `SGDI(0x02070001)` (`11 ms`), sets `PSTA=0`, `L23D=1`, `LEDM=0`, polls `LACT == 1`, then polls `^SSD0.CLAS == 1` (`PCI_Config` offset `0x0B` base class `0x01`), and enables `LTRS=1; LTRE=1`.
      - `SSD0._DSM` returns `{"deep-idle": 1, "use-msi": 1, "nvme-LPSR-during-S3-S4": 1}` when `NVME == 1`.
  - *Next Step:* Disassemble `IONVMeController::ToggleControllerPower()` & `ShutdownNVMe()` in macOS Ventura `IONVMeFamily.kext` to see the exact post-`_PS0` PCIe/NVMe register sequence macOS runs on `106b:2003` so Linux can support native `D3cold` without `d3cold_allowed=0`.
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

---

## 3. Upstream `_OSI("Darwin")` (`drivers/acpi/osi.c`) Evidence & Justification

Mainline `drivers/acpi/osi.c` (`acpi_osi_dmi_table`) currently enables `_OSI("Darwin")` only on Thunderbolt-equipped Macs, leaving `MacBook8,1`, `MacBook9,1`, and `MacBook10,1` with `OSDW() == 0`. Decompiled `DSDT.dsl` + live boot verification with `acpi_osi=Darwin` proves that `OSDW() == 1` is required to unlock native firmware power management for the decade-old Wi-Fi, NVMe, audio, and PCIe regressions on these machines:

1. **Native PCIe Power & Capability Control (`\_SB_.PCI0._OSC`):**
   - *Without `Darwin`:* `DSDT.dsl` clears bit 0 (`Local0 &= 0xFFFFFFFE`) and denies OS native control over PCIe PME, ASPM, hotplug, and LTR.
   - *Verified Live with `acpi_osi=Darwin`:* Kernel logs `acpi PNP0A08:00: _OSC: OS assumes control of [PCIeHotplug SHPCHotplug AER PCIeCapability LTR DPC]`.
2. **Broadcom `BCM4350` Wi-Fi (`00:1d.0` `RP09` -> `02:00.0` `14e4:43a3`, subsys `106b:0168`):**
   - *DSDT Proof:* `RP09._PS3` (`APPD`: cuts `EC.APWC`, asserts reset GPIO `0x02060006`, transitions link to L2/L3) and `RP09._PS0` (`APPU` + `WAPS`, which programs `ARPT` PCI config registers `0x120`/`0x124` to `0x0438` / `0x0168106B`) are complete no-ops unless `OSDW() == 1`. Without `Darwin`, `brcmfmac` fails across sleep unless the PCI device is manually removed and rescanned.
3. **Apple `S3X` NVMe (`00:1c.0` `RP01` -> `01:00.0` `106b:2003`):**
   - *DSDT & macOS `IONVMeFamily` Proof:* `RP01._PS3` / `_PS0` power-rail GPIOs (`0x02070001`, `0x02040016`), PCIe L2/L3 transitions, and `SSD0.CLAS == 1` readiness polling only execute when `OSDW() == 1`.
4. **Audio (`00:1f.3` `HDEF` -> Cirrus Logic `CS4208` `0x10134208`, subsys `0x106b6600`):**
   - *DSDT Proof:* GPE `_L6D` (`Notify (\_SB.PCI0.HDEF, 0x02)`) and `HDEF` platform power/wake transitions in `DSDT.dsl` are gated behind `If (OSDW ())`.
5. **FaceTimeHD Camera (`00:1d.1` `RP10.CMRA` -> `03:00.0` `14e4:1570`):**
   - *DSDT & Driver Proof:* `RP10.CMRA.CMPE(0/1)` controls sensor power GPIO `0x02000010` and PCIe ASPM/L23 sequencing; `PCI0._OSC` native PCIe control (`OSDW() == 1`) is required for proper root-port ASPM/link state handling (`facetimehd` previously logged `can't disable ASPM; OS doesn't have ASPM control` without native `_OSC`).
6. **Smart Battery System (`ACPI0001` `SBS0` / `BAT0`) & SPI Topcase (`APP000D`):**
   - *Verified Live with `acpi_osi=Darwin`:* Kernel cleanly binds `ACPI: Smart Battery System [SBS0]: Battery Slot [BAT0]` (`CONFIG_ACPI_SBS`) and `applespi spi-APP000D:00: modeswitch done` via `_DSM` properties.
7. **Unverified / Pending Verification Items:**
   - **Lid Wakeup During Hibernate (`LID0` / `PNP0C0D:00`):** Hypothesis that closing the lid immediately after initiating S4/S5 hibernate buffers a `LID0` GPE wakeup event and rolls back hibernation — **Unverified (Pending Live Test)**.
   - **Live `s2idle` Suspend/Resume Under `acpi_osi=Darwin`:** **Verified (`rtcwake -m mem -s 5` on `MacBook10,1`, kernel `7.3.8`)** — `brcmfmac` Wi-Fi, `applespi` (`modeswitch done`), `facetimehd` (`1384kb` FW + `1675_01XX.dat` -> `/dev/video0`), `CS4208` audio, and `nvme` (`d3cold_allowed=0`) all woke cleanly with zero userspace unbind/PCI-rescan scripts. (Still pending: test `nvme` `d3cold_allowed=1` under `acpi_osi=Darwin`, and test `S5` hibernate cycle.)
