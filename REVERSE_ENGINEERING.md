# MacBook8,1 / 9,1 / 10,1 (12" Retina MacBook, Model A1534) — Motherboard & Kernel Reverse-Engineering Map

> **Agent & Contributor Epistemic Legend (Strict Enforcement):**
> Every technical claim in this document is tagged by evidence provenance. Fresh AI agents and human contributors must **not** add or promote a claim to `VERIFIED` without raw `DSDT`/`SSDT` bytecode, extracted macOS Ventura (`13.7`) kext/plist proof, or clean-room live register dumps on `MacBook10,1` (`Boot ROM 529.140.2.0.0`, `OSDW() == 1`).
> - 🟢 **`[VERIFIED]`** — Immutable ground truth proven from extracted macOS kexts/plists, raw ACPI bytecode, or isolated hardware register reads immune to driver/config skew.
> - 🟡 **`[LIKELY]`** — Supported by live Linux behavior or cross-model deduction (`8,1`/`9,1`), but sensitive to kernel version, boot parameters, or driver state.
> - 🔴 **`[UNVERIFIED]`** — Hypothesis or preliminary observation requiring clean-room reproduction or disassembly proof before relying on it.
> - ⚪ **`[SPEC]` / `[NEXT]`** — Standard baseline silicon specs or concrete next investigative actions.

> **Model Coverage Matrix (`MacBook8,1` vs `MacBook9,1` vs `MacBook10,1`):**
> - 🟢 **`[VERIFIED]` `MacBook9,1` (2016, Skylake-Y) & `MacBook10,1` (2017, Kaby Lake-Y):** Share motherboard layout, `pmspFile=10` power policy, `106b:2003` NVMe, `14e4:43a3` Wi-Fi, `14e4:1570` FaceTimeHD, `CS4208` audio, and `APP000D` SPI topcase.
> - 🟢 **`[VERIFIED]` `MacBook8,1` (2015, Broadwell-Y):** Shares fanless chassis, identical `ThermalConfiguration` SFI curves, `14e4:43a3` Wi-Fi, `14e4:1570` camera, `CS4208` audio, and `APP000D` SPI topcase; documented exceptions: `pmspFile=8`, `ProximityWake=0`, and `106b:2001` NVMe.

---

## Active Priority Milestones
1. **Thermal & Power Envelope (`thermald` upstream blacklist + `intel-rapl` PL1/PL2 profile)** *(PR Submitted to `intel/thermal_daemon`)*
2. **Audio Codec (`CS4208` `0x10134208`, subsys `0x106b6600` -> mainline `sound/pci/hda/patch_cirrus.c`)**
3. **NVMe `D3cold` / `s2idle` Wake (`01:00.0` `106b:2003` post-`_PS0` re-initialization)**

---

## 1. Baseline Firmware Prerequisite: `_OSI("Darwin")` (`OSDW() == 1`)

> [!IMPORTANT]
> **Agent Prerequisite Check:** Before debugging any ACPI, PCIe, Wi-Fi, NVMe, audio, or battery power regression on Linux, verify `OSDW() == 1` (`dmesg | grep "Added _OSI(Darwin)"`). Without `Darwin`, `DSDT.dsl` silently skips Apple power-rail and PCIe capability methods.

- 🟢 **`[VERIFIED]` Firmware Gate (`DSDT.dsl`):** Decompiled `DSDT.dsl` gates native PCIe `_OSC`, `RP09` Wi-Fi power, `RP01` NVMe power, `HDEF` `_L6D`, and `SBS0` battery methods behind `If (OSDW ())` (evaluates `_OSI("Darwin")`).
- 🟢 **`[VERIFIED]` Mainline Kernel Behavior (`drivers/acpi/osi.c`):** Mainline Linux automatically enables `_OSI("Darwin")` via DMI match on `Apple Inc.` (`ACPI: DMI detected to setup _OSI("Darwin"): Apple hardware` -> `ACPI: Added _OSI(Darwin)`), verified live without kernel cmdline overrides on kernels `6.14.0-37` and `7.3.8`.
- ⚪ **`[NEXT]` Installer Baseline Audit:** Verify live Fedora Ultramarine 45 installer ISO behavior to confirm no bootloader/kernel override suppresses `_OSI("Darwin")`.

### Subsystems Resolved Automatically When `OSDW() == 1` Is Active
- 🟢 **`[VERIFIED]` Native PCIe Power & Capability Control (`\_SB_.PCI0._OSC`):** Grants OS native control (`_OSC: OS assumes control of [PCIeHotplug SHPCHotplug AER PCIeCapability LTR DPC]`) instead of masking bit 0 (`Local0 &= 0xFFFFFFFE`). Required for root-port ASPM/L23 handling across `RP01`, `RP09`, and `RP10`.
- 🟢 **`[VERIFIED]` Broadcom `BCM4350` Wi-Fi (`00:1d.0` `RP09` -> `02:00.0` `14e4:43a3`, subsys `106b:0168` — `8,1`, `9,1`, `10,1`):** Unlocks `RP09._PS3` (`APPD`: cuts `EC.APWC`, asserts reset GPIO `0x02060006`, enters L2/L3) and `RP09._PS0` (`APPU` + `WAPS` PCI config `0x120`/`0x124` programming to `0x0438` / `0x0168106B`), resolving `brcmfmac` `s2idle` suspend/resume without PCI remove/rescan scripts.
  - 🟡 **`[LIKELY]` Minor Firmware Note:** `brcmfmac` still logs missing optional `txcap_blob` / `clm_blob` (`err=-2`) on `10,1`.
- 🟢 **`[VERIFIED]` Smart Battery System (`ACPI0001` `SBS0` / `BAT0`):** Cleanly binds `ACPI: Smart Battery System [SBS0]: Battery Slot [BAT0]` (`CONFIG_ACPI_SBS`).
- 🟢 **`[VERIFIED]` SPI Topcase ACPI `_DSM` (`APP000D`):** Evaluates Apple `_DSM` properties cleanly (`applespi spi-APP000D:00: modeswitch done`).
- 🟢 **`[VERIFIED]` HDA Platform Wake GPE (`00:1f.3` `HDEF`):** Enables GPE `_L6D` (`Notify (\_SB.PCI0.HDEF, 0x02)`) and `HDEF` platform power transitions.

---

## 2. Standard Intel PCH / SoC Silicon (No Apple Quirk Needed)
- ⚪ **`[SPEC]` CPU / Host Bridge:** `8086:590c` (`10,1` Kaby Lake-Y) / Skylake-Y (`9,1`) / Broadwell-Y (`8,1`), subsys `106b:0178` — `skl_uncore`
- ⚪ **`[SPEC]` Integrated Graphics:** `8086:591e` (`10,1` HD 615) / HD 515 (`9,1`) / HD 5300 (`8,1`) — `i915` + `PNLF` (`APP0002`) backlight
- ⚪ **`[SPEC]` USB 3.0 xHCI:** `8086:9d2f` (`9,1`/`10,1` Sunrise Point-LP) — `xhci_pci` (`XHC1` wake disabled for `s2idle`)
- ⚪ **`[SPEC]` Serial IO I2C #0 / CSME HECI #1 / LPC / PMC / SMBus:** `8086:9d60` (`intel-lpss`), `8086:9d3a` (`mei_me`), `8086:9d4b` / `8086:9d21` / `8086:9d23` (`i801_smbus`)
- ⚪ **`[SPEC]` SMC, ALS & SSD Telemetry UART:** `APP0001` (`applesmc`), `ACPI0008` `ALS0` (`acpi_als`), `APPLE-UART-SSDC` (`00:19.0`, `1250000` baud)

---

## 3. Open & Upstream-Targeted Kernel / Driver Quirks

### 3.1 Input: SPI Topcase Keyboard & Trackpad (`00:1e.3` SPI #1 -> `APP000D` `applespi` — `8,1`, `9,1`, `10,1`)
- 🟢 **`[VERIFIED]` Root Cause:** Mainline `applespi` (`BUS_SPI = 0x001c`) exposes the keyboard (`/dev/input/event5`) with `vendor=0x0000, product=0x0000` (trackpad: `0x06cb:0x0417`). Upstream `libinput` only matched `0x05AC`.
- 🟢 **`[VERIFIED]` Upstream Status:** Merge Request submitted to FreeDesktop `libinput` (`50-system-apple.quirks`).
- 🟢 **`[VERIFIED]` Secondary Kernel Quirk (`drivers/input/keyboard/applespi.c`):** `spi::kbd_backlight` remains illuminated during `s2idle` because `backlight_info.flags` omits `LED_CORE_SUSPENDRESUME`.

### 3.2 Thermal & Power Management (`X86PlatformPlugin`, `thermald`, `intel-rapl` — `8,1`, `9,1`, `10,1`)
- 🟢 **`[VERIFIED]` Upstream Status:** PR submitted to `intel/thermal_daemon` (`src/thd_engine.cpp` DMI blacklist for `MacBook8,1`, `MacBook9,1`, `MacBook10,1` — pending merge).
- 🟢 **`[VERIFIED]` macOS Ventura `X86PlatformPlugin.kext` Policy:**
  - `ThermalConfiguration` (SFI EffortCurves & ThermalPressure thresholds) is **100% identical** across `MacBook8,1` (`Mac-BE0E8AC46FE800CC`), `MacBook9,1` (`Mac-9AE82516C7C6B903`), and `MacBook10,1` (`Mac-EE2EBD4B90B839A8`).
  - `IOPlatformPowerProfile` is identical between `9,1` and `10,1` (`pmspFile=10`, `CPUFloor=1000`, `BoostLimit=0`, `StandbyDelay=10800`, `StandbyDelayHigh=86400`, `StandbyBatteryThreshold=50`, `AutoPowerOff=True`); `8,1` uses `pmspFile=8` and adds `ProximityWake=0`.
  - **Apple Safe Sustained TDP (`FrequencyVectors` header):** `7.8 W` (`7,800 mW`) on `MacBook8,1` and `MacBook9,1`; `7.5 W` (`7,500 mW`) on `MacBook10,1` (above Intel's 4.5 W Y-series nominal rating, relying on passive chassis + `100°C` hardware `PROCHOT`).
- 🟢 **`[VERIFIED]` `thermald` Root Cause (`DSDT.dsl`):** `DSDT.dsl` exposes zero Intel DPTF (`INT3400`/`INT3403`) devices; `thermald` falls back to aggressive generic throttling.
- 🟡 **`[LIKELY]` Unlocked Hardware Ceiling (`intel-rapl:0`):** Raising software RAPL caps to `15.0 W` PL1 / `20.0 W` PL2 under 4-thread full load produced **12.19 W sustained physical VRM package draw on AC power** (vs. `4.97 W` on battery `balance_power` EPP) in live `energy_uj` testing.

### 3.3 Audio Codec (`00:1f.3` Intel HDA `8086:9d71` -> Cirrus Logic `CS4208` `0x10134208`, subsys `0x106b6600` — `8,1`, `9,1`, `10,1`)
- 🟢 **`[VERIFIED]` Codec & Hardware Topology (`A1534` across `8,1`, `9,1`, `10,1`):**
  - **Codec ID:** Cirrus Logic `CS4208` (`0x10134208`, subsys `0x106b6600` on `10,1`) + Intel Kabylake HDMI (`0x8086280b`).
  - **Internal Speakers (`Pin NID 0x1d`):** Driven via **Digital/TDM Converter `NID 0x0a`** (`DIGI_CONVERT_1 = 0x11`, `DIGI_CONVERT_2 = 0x01`, `0x7f0 = 0x03` [4-ch TDM], `STREAM_FORMAT = 0x4013`/`0x4033` [44.1 kHz, 16/24-bit, 4-ch I2S/TDM]). Unused converters `0x0b`, `0x0c`, `0x0d` must have `STREAMID = 0x00`.
  - **Headphones (`Pin NID 0x10`):** Driven via **Analog DAC `NID 0x02`** (`CONNECT_SEL = 0x00`, `PIN_OUT = 0x40`, amp gain `0x7f`, `44.1`/`48 kHz` 2-ch stereo). Mutual exclusion required: `DAC 0x02` must be disconnected (`STREAMID = 0x00`, `D3`) and `Pin 0x10` muted (`0x00`) during speaker playback, or `Converter 0x0a` is silenced.
  - **Capture (`ADC NID 0x06`):** Internal DMIC on `Pin NID 0x19` (`PIN_IN = 0x20`) and Headset Mic on `Pin NID 0x18` (`PIN_IN = 0x20`, `VREF = 0x04`), `STREAM_FORMAT = 0x4031` (44.1 kHz, 24-bit, 2-ch).
  - **Vendor Widget (`NID 0x24`) & Cold-Boot EFI State:** `NID 0x24` (`CS4208_VENDOR_NID`) holds the TDM/DSP routing matrix (`coefs 0x00..0x3f`, including `0x00ae`). Because Apple EFI does not re-run across deep power loss (`S3`/`S4`/`D3cold`), cold-boot AFG SSID, pin defaults (`0x10..0x22`), `NID 0x24` coefs, and `0x0a` channel count (`0x03`) must be preserved/restored on resume.
- 🟢 **`[VERIFIED]` Live EFI Pin Configs & GPIOs (`MacBook10,1`, `0x106b6600`):**
  - `NID 0x10` (`HP Out`): `Pin Default = 0x002b4020` (`[Jack] HP Out`, `Conn = Comb`, `DefAssociation = 0x2`, `unsol tag = 0x01`).
  - `NID 0x18` (`Headset Mic` on TRRS combo jack): `Pin Default = 0x00ab9030` (`[Jack] Mic`, `Conn = Comb`, `DefAssociation = 0x3`, `Vref caps = HIZ/50/GRD/80`, `Pin-ctls = 0x24 [IN VREF_80]`, `unsol tag = 0x02`).
  - `NID 0x19` (`Internal DMIC`): `Pin Default = 0x90a60100` (`[Fixed] Mic at Int`, `Conn = Digital`, `NO_PRESENCE`).
  - `NID 0x1d` (`Internal Speakers`): `Pin Default = 0x90100110` (`[Fixed] Speaker at Int`, `DefAssociation = 0x1`, `NO_PRESENCE`, `8-Channels Digital`, connected to `NID 0x0a`).
  - `NID 0x11..0x17`, `0x1a..0x1c`, `0x1e..0x22`: Unused (`Pin Default = 0x400000f0`).
  - `GPIO`: `io=6, o=2`: `IO[0]=1 (out)`, `IO[1]=1 (in)`, `IO[2]=1 (in)`, `IO[4]=0 (out)`, `IO[5]=0 (out)`.
- 🟢 **`[VERIFIED]` `NID 0x24` (`CS4208_VENDOR_NID`, 128 Coefs) Register Map:**
  - `Coeff 0x00..0x05`: `0x00c4, 0x0000, 0x003a, 0x0baa, 0x0c04, 0x1000` — TDM BCLK/LRCLK clock generator locked by Apple EFI to **44.1 kHz** (`11.2896 MHz` MCLK). External speaker amp has no exposed I2C PLL control, so internal speakers are hardware-fixed at `44.1 kHz` (`48 kHz` causes MCLK/BCLK mismatch buzz).
  - `Coeff 0x06..0x13`: `0x9f9f` (slots 0–3, 12–19) / `0x1f1f` (slots 4–11) — 16-slot TDM crossbar routing 4-ch I2S (`FL, RR, RL, FR` channel map) to speaker amp.
  - `Coeff 0x18..0x25` & `0x33..0x36`: `0x18=0x0400, 0x19=0x0088, 0x1a=0x00f3, 0x1b=0x0002, 0x1c=0x0103, 0x1d=0x0bdf, 0x1e=0x016d, 0x1f=0x0400, 0x22=0x0080, 0x25=0x0001, 0x33=0x0001 (A1 ICS), 0x34=0x1c01 (A1 Enable, 300mV thresh), 0x36=0x0034` — TRRS sleeve/ring impedance comparator & mic bias state machine.
- 🟢 **`[VERIFIED]` macOS Ventura `AppleHDA` Architecture (`LayoutID 121 / 127 / 129`, `PathMapID 73` — `8,1`, `9,1`, `10,1`):**
  - **External Speaker Amplifiers:** 4x Maxim `MAX98721` (`Device = 0x5758`) Class-D smart amps at I2C `0x6c, 0x6d` (TDM Bus 1, Slots 0–1) and `0x6e, 0x6f` (TDM Bus 2, Slots 0–1), `SRMultiple = 64`. macOS uses a 2-to-4 software crossover feeding all 4 speaker transducers (see `macbook12-audiodsp`).
  - **Hardware NID Graph (`PathMapID 73`):** Speakers: `Converter 0x0a` -> `NID 0x25` (ch 1–2) -> `Pin 0x1d` (TDM Bus 1) and `Converter 0x0b` -> `NID 0x25` (ch 5–6) -> `Pin 0x1e` (TDM Bus 2); out-of-tree Linux driver packs all 4 TDM slots onto `Converter 0x0a` / `Pin 0x1d` (`0x4013`, `FL/RR/RL/FR` physical slot order). Headphones: `Converter 0x02` -> `Pin 0x10`; Mic inputs: `Pin 0x18`/`0x19` -> `ADC 0x06`/`0x07` & `Pin 0x1c` -> `ADC 0x09`.
  - **`CS4208` GPIO & TRRS FET Control (`CodecConfig`):** `GPIO 1` = `AmpFaultGPIO` (active low), `GPIO 4` = `CHDFET` (TRRS ground/sleeve switch), `GPIO 5` = `USDFET` (TRRS mic bias/sense switch); `InternalMikey` (`JackConfig1 = 0x4493`, `JackConfig2 = 0x1b13`).
  - **`MAX98721` Power-Up / Power-Down Anti-Thump Sequencing (`layout121/127/129`):**
    - *Power-Up:* Assert `GPIO IO[0]=1` -> wait **`75 ms`** (`AmpPreDelay`) -> start TDM clocks on `Converter 0x0a` / `Pin 0x1d` -> unmute.
    - *Power-Down / Runtime Suspend:* Mute stream -> wait **`20 ms`** (`EarlyAmpMuteDelay`) -> stop `Converter 0x0a` / `Pin 0x1d` TDM clocks -> clear `GPIO IO[0]=0` -> wait **`12 ms`** (`AmpPostDelay`) -> transition codec `AFG -> D3`.
- 🟢 **`[VERIFIED]` Live Jack-Sense Register States (`Unplugged` vs. `TRS Headphones`):**
  - **Unplugged:** `GPIO IO[0]=1`, `Pin 0x10 Pin-ctls=0x00`, `Pin 0x18 Pin-ctls=0x24 (IN VREF_80)`, `NID 0x24 Coeff 0x19=0x0088` (bit 15 = `0`), `Coeff 0x1c=0x0103`, `Coeff 0x1f=0x0400`.
  - **TRS Headphones (3-pole):** `GPIO IO[0]=0`, `Pin 0x10 Pin-ctls=0x40 (OUT)`, `Pin 0x18 Pin-ctls=0x20 (IN VREF_HIZ)`, `NID 0x24 Coeff 0x19=0x8383` (bit 15 = `1`), `Coeff 0x1c=0x0010`, `Coeff 0x1f=0x0000`.
- 🟡 **`[LIKELY]` TRRS Headset + Mic (4-pole) Detection Root Cause:** When `headphones_a1534()` forces `Pin 0x18 = 0x20 (VREF_HIZ)` and leaves `GPIO IO[4]=0` (`CHDFET`) and `IO[5]=0` (`USDFET`), `Coeff 0x19` (`0x8383`) and `Coeff 0x1c` (`0x0010`) cannot distinguish TRRS from TRS because the mic capsule lacks bias voltage (`Pin 0x18 = 0x24` + `USDFET` `IO[5]=1` / `CHDFET` `IO[4]=1`).
- ⚪ **`[NEXT]` Mainline ALSA Submission (`sound/pci/hda/patch_cirrus.c`):** Convert `A1534` setup into declarative `hda_pintbl` + `hda_verb` tables gated on `SND_PCI_QUIRK(0x106b, 0x6600, ...)` (plus `8,1` and `9,1` SSIDs).

### 3.4 System Sleep (`s2idle` / `S3`) & Hibernate (`S4` / `S5` — `8,1`, `9,1`, `10,1`)
- 🟢 **`[VERIFIED]` Firmware Sleep States (`DSDT.dsl` + `SSDT1..10` on `10,1`):** Firmware defines `_S0`, `_S4`, `_S5`, and `LPS0` — **`_S3` is completely absent**. S3 (`deep`) does not exist in hardware on `10,1`; `s2idle` is the sole hardware sleep state.
- 🟡 **`[LIKELY]` Live `s2idle` Baseline (`rtcwake -m mem -s 5` on `MacBook10,1`, kernel `7.3.8`, `OSDW() == 1`):** `brcmfmac` Wi-Fi, `applespi` (`modeswitch done`), `facetimehd` (`1384kb` FW + `1675_01XX.dat` -> `/dev/video0`), `CS4208` audio, and `nvme` (`d3cold_allowed=0`) woke cleanly without userspace unbind/PCI-rescan scripts.
- 🟡 **`[LIKELY]` Hibernate (`S4` -> `S5`):** Apple EFI rejects standard Linux ACPI S4 platform sleep and cold-reboots mid-save; `HibernateMode=shutdown` (ACPI S5 poweroff after image write) is required.
- 🔴 **`[UNVERIFIED]` Pending Sleep/Hibernate Checks:**
  - Confirm whether `MacBook8,1` `DSDT` also omits `_S3`.
  - Verify whether closing the lid immediately after initiating S4/S5 hibernate buffers a `LID0` (`PNP0C0D:00`) GPE wakeup event and rolls back hibernation.

### 3.5 NVMe Storage (`00:1c.0` `RP01` -> `01:00.0` Apple NVMe — `9,1`/`10,1`: `106b:2003`; `8,1`: `106b:2001`)
- 🟢 **`[VERIFIED]` Exact `DSDT.dsl` `RP01._PS3` / `_PS0` Sequence (lines 7040–7162):**
  - `_PS3` (`OSDW() == 1 && NVME == 1`): Sets `L23E=1`, `LEDM=1`, `PSTA=3`, then cuts SSD power rails via `SGOV(0x02070001, 0)` + `SGDO(0x02070001)` (`10 ms` delay) and `SGOV(0x02040016, 0)` + `SGDO(0x02040016)`.
  - `_PS0` (`NVME == 1`): Releases rails via `SGDI(0x02040016)` (`1 ms`) + `SGDI(0x02070001)` (`11 ms`), sets `PSTA=0`, `L23D=1`, `LEDM=0`, polls `LACT == 1`, polls `^SSD0.CLAS == 1` (`PCI_Config` offset `0x0B` base class `0x01`), and enables `LTRS=1; LTRE=1`.
  - `SSD0._DSM` returns `{"deep-idle": 1, "use-msi": 1, "nvme-LPSR-during-S3-S4": 1}` when `NVME == 1`.
- 🟢 **`[VERIFIED]` Ruled-Out Fix (`NVME_QUIRK_FORCE_NO_SIMPLE_SUSPEND` Alone):** `drivers/nvme/host/pci.c` lists `{ PCI_DEVICE(PCI_VENDOR_ID_APPLE, 0x2003) }` with zero quirks. Live testing on kernel `7.3.8` with `nvme.quirks=0x106b:0x2003:force_no_simple_suspend` + `d3cold_allowed=1` (`rtcwake -m mem -s 5`) still suffered fatal `I/O error` cascades on wake from PCIe `D3cold` (`d3cold_allowed=0` avoids the crash by preventing `RP01._PS3` rail cut).
- ⚪ **`[SPEC]` `MacBook8,1` Exception:** Uses `106b:2001` (`NVME_QUIRK_SINGLE_VECTOR | NVME_QUIRK_QDEPTH_ONE`).
- ⚪ **`[NEXT]` Disassemble macOS Ventura `IONVMeFamily.kext`:** Inspect `IONVMeController::ToggleControllerPower()` & `ShutdownNVMe()` to extract the exact post-`_PS0` PCIe/NVMe register sequence macOS runs on `106b:2003` for native `D3cold` wake support.

### 3.6 FaceTimeHD Camera (`00:1d.1` `RP10` -> `03:00.0` Broadcom `14e4:1570` — `8,1`, `9,1`, `10,1`)
- 🟢 **`[VERIFIED]` Driver & DSDT Behavior:** `patjak/facetimehd` (`0.7.0.1`) evaluates `RP10.CMRA.CMPE(1)` (GPIO `0x02000010` + ASPM/L23, which works natively with `PCI0._OSC` when `OSDW() == 1`). Stock `bdc_pci` conflicts (`blacklist bdc_pci` required), and `fthd_pci_suspend()` calls `fthd_pci_remove()` instead of native PM.

### 3.7 Bluetooth (`00:1e.0` `URT0` -> `BCM2E7C` UART `hci_uart_bcm` — `8,1`, `9,1`, `10,1`)
- 🟢 **`[VERIFIED]` DSDT vs. Kernel Mismatch:** Kernel logs `Unexpected number of ACPI GPIOs: 0` because `DSDT.dsl` places Bluetooth power/reset in `BLTH.BTPU`/`BTPD`/`BTLP` (GPIO `0x02010002` + `EC.BTPC`) instead of `_CRS` GPIO resources.

### 3.8 USB-C Power Delivery & DisplayPort Alt-Mode (`00:15.2` `I2C2` -> `APPLE-I2C-HPM0` at `0x38` — `8,1`, `9,1`, `10,1`)
- 🟢 **`[VERIFIED]` DSDT Interface:** Exposed via `APPLE-I2C-HPM0` (`i2cAddress=0x38`, `sclHz=400kHz`, `powerStrategy="BT"`).

---

## 4. Document Governance & AI Agent Maintenance Rules (Mandatory)

> [!CAUTION]
> **Notice to All Human Contributors and AI Agents:** This file is the canonical technical reference for the `MacBook8,1` / `9,1` / `10,1` (`A1534`) Linux reverse-engineering effort. Any edits or additions **must** obey the rules below to prevent spec drift, hallucinated claims, or wasted debugging cycles.

1. **Zero Unverified Promotions:** Never mark a claim `🟢 [VERIFIED]` unless it is backed by raw `DSDT`/`SSDT` bytecode, extracted macOS Ventura (`13.7`) kext disassembly/plists, or clean-room live hardware register/sysfs reads on `MacBook10,1` (with `OSDW() == 1` verified). Live Linux behavior sensitive to kernel version, boot parameters, or driver state must be tagged `🟡 [LIKELY]`; hypotheses and unconfirmed observations must be tagged `🔴 [UNVERIFIED]`.
2. **Preserve Schema & Epistemic Tags:** Every new bullet or subsystem entry must start with one of the four standard tags (`🟢 [VERIFIED]`, `🟡 [LIKELY]`, `🔴 [UNVERIFIED]`, `⚪ [SPEC]` / `⚪ [NEXT]`) and keep its subsystem section self-contained (`PCI/ACPI Path`, `Root Cause`, `Verification Source`, `Next Action`) so contextless agents can parse individual sections accurately.
3. **Never Silently Delete Ruled-Out Paths:** When an experiment or kernel quirk proves insufficient (e.g., `NVME_QUIRK_FORCE_NO_SIMPLE_SUSPEND` alone for `D3cold`), record it explicitly as ruled out rather than removing it so future agents do not repeat the same dead end.
