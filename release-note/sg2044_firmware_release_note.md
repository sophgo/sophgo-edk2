# SG2044 Firmware Release Notes

SG2044 platform firmware (UEFI/EDK2) release notes. A release bundles the
complete boot chain (ZSBL, OpenSBI, EDK2) with the board device trees and
overlays; the install image is `firmware.bin` / `firmware.img`.

Supported platforms: SD3-10, SD3-10-LB, SD3-12, SRA3-40, SRA3-40-LB,
SRA3-40-8 and SRM31.

Version strings use the form `<major>.<minor>.<patch>_<date>`. From 3.0.0
on, SG2042 and SG2044 are built from the shared `devel-sophgo` branch and
use the same BIOS version.

# 3.1.0_2026-12-03

## Changes

- BMC/IPMI: the BMC configuration page is enabled through
  `PcdBmcConfigSupported` instead of an implicit "server platform" test;
  the server gate is removed from the BMC and IPMI drivers, and each
  SG2044 board describes its device visibility explicitly in its DSDT.
- BIOS version unified at 3.1.0; the bundled ZSBL was updated.
- Internal: shared platform code moved out of SG2044Pkg (no functional
  change).

# 3.0.0_2026-11-03

## Changes

- SG2042 and SG2044 share the `devel-sophgo` branch and a common BIOS
  version.
- One build entry (`tools/envsetup.sh`) builds all ten SG2042/SG2044
  platforms.

# 2.1.1_2026-10-08

## Changes

- The SRM3-C0 platform was renamed to SRM31.
- PCIe option ROM allow list extended with new devices.
- SMBIOS Type 2 now reports the board name (PcdBoardName and
  PcdBoardVersion corrections).
- The release package includes the OpenBMC firmware upgrade tarball.
- Internal: the PCIe slot table library naming was made
  platform-independent; a release script was added.

# 2.1.0_2026-09-24

## Changes

- PCIe: link bring-up reworked. PERST# is asserted, the AxiRoute is
  programmed once per C2C before bring-up, and all links are waited for in
  parallel with a 1 s cap. A missing AxID-replacement bypass that could
  corrupt PCIe writes was fixed.
- Option ROM: allow-list policy added; AMD Radeon RX 580 allowed.
- Boot: freshly enumerated boot options are ordered ahead of inherited
  ones; F2 hotkey and boot ordering fixed after firmware size changes.
- The x64 emulator is now runtime-configurable.
- The SMBIOS BIOS version is read from the PCD instead of flash.
- SRM3-70 renamed to SRM3-C0.
- ZSBL 3.2.0: filesystem and boot-device framework work (FAT, SGPART, MTD
  block, auto-mount), console commands (speed, xmodem, ls, cat),
  semaphore/libc fixes, and a builtin-DTB rebuild fix.

# 2.0.0_2026-08-04

## Changes

- New platforms: SD3-10-LB, SRA3-40-LB, SRM3-70 (later renamed SRM31), and
  SD3-12 with its own ACPI and SMBIOS tables.
- PCIe: bring-up moved from FSBL to EDK2 and into PEI; PCIe segments now
  align with OS domain numbering; the 64-bit non-prefetchable BAR window
  was dropped; the config window matches the MCFG ECAM; SRA3-40-family
  slot numbers follow the switch PSNs.
- SMBIOS: wide corrections and additions across Types 0/1/2/3/4/7/9/16/
  17/19/39/41/44; Type 9 slot tables per board; Type 41 onboard devices;
  SRA3-40/-8 power supply; serial numbers read from the BMC FRU.
- BMC: host NVMe/NIC inventory reported; the BMC config report is
  deferred until platform SMBIOS is ready; SRA3-40-LB inventory support;
  SD3-12 IPMI transport moved from serial to SSIF.
- ACPI: FADT PM profile set to Desktop, MADT updated to ACPI 6.6, RHCT
  ISA extensions added, ACPI tables split per platform.
- Networking: a random locally-administered MAC replaces the conf.ini
  MAC; IniParserLib removed.
- iPXE: prebuilt Intel UNDI binaries for RISC-V.
- Flash: xt25q512f and GD25B512ME support.
- Debug menu with a serial port switch.
- FSBL: PCIe initialization moved to EDK2; RC BAR0/BAR1 removed.
- ZSBL 3.0.6: SD3-12 and SRM3-70 board configurations; dead conf.ini
  sections removed.
- OpenSBI: T-Head PMU quirk disabled.
- EDK2 and edk2-platforms baselines upgraded.

# 1.4.4_2026-02-13

## Changes

- Maximum supported CPU frequency updated.

# 1.4.3_2026-01-30

## Changes

- BMC interface information updated.

# 1.4.2_2026-01-29

## Changes

- Fixed the address translation calculation.

# 1.4.1_2026-01-27

## Changes

- Boot option processing optimized.
- Bundled Linux updated to 6.12.66 (fixes earlycon garbling with precise
  baudrates).
- FSBL binary updated (BSS segment layout fix).

# 1.4.0_2026-01-10

## Changes

- PCIe: slave mapping moved from FSBL to EDK2; 32-bit BAR layout adjusted;
  PCIe in CXP fixed; Sietium GPU support added.
- ACPI: PLIC/MSI dependency added; unimplemented low-power states removed;
  PCI BAR adjustments.
- APEI: EINJ support added; BERT/HEST fixed.
- TPM modules added for SG2044.
- Memory: memory size calculation fixed; a PEI phase was added between SEC
  and DXE (PEI core replaced).
- BMC network parameter setting updated; boot option cleanup fixes.
- ZSBL: DTBO selection through the `devicetree` command; real
  malloc/free; `mrq`/`mwq` commands; ROM boot fix; FAT32 OEM code page
  437; `imac` instead of `imafdc`.
- OpenSBI: T-Head C9xx JTLB erratum workaround.
- Bundled Linux updated to 6.12.64; DEVICE_PRIVATE, MEMORY_HOTPLUG,
  MEMORY_HOTREMOVE, ZONE_DEVICE and PCI_P2PDMA enabled.

# 1.3.0_2025-06-09

## Changes

- The SG2044 platform package supports ACPI only.
- SMBIOS tables follow the RISC-V BRS specification.
- BIOS menu password fixes.
- Fixed zeroing of memory allocated by EDK2.
- ZSBL: I2C3 node added for the RTC on the socket board.
- Bundled Linux updated to 6.12.32.

# 1.2.0_2025-05-16

## Changes

- Secure boot: RSA/SM2 signature verification in ZSBL; PK verification in
  EDK2 secure boot.
- DVFS and DDR auto-adaptive; CPU/CCN frequency adapts to chip corner and
  work mode; VDDR voltage set automatically.
- SoC mode, reserved memory, and FDT overlay support.
- IPMI over UART between BIOS and BMC; MCU firmware update; SMBIOS Type 0
  update.
- APEI support; runtime frequency modification; SPI NOR lock/unlock;
  xt25q512f support.
- SRA3-40 and SRA3-40-8 conf.ini; default DDR size changed from 64 GiB to
  128 GiB.
- Firmware is signed by default; EDK2 builds in release mode.
- Bundled Linux updated to 6.12.28; OpenSBI DVFS support and the boot-time
  timer warning fixed.

# 1.1.0_2025-01-21

## Changes

- ACPI boot enabled by default.
- BIOS menu: load defaults, power off, reset; firmware version and build
  date read from NOR flash; DDR size read from eFuse.
- ACPI: power button, 1G Ethernet, FPDT; DSDT refinements.
- eFuse library and application; 1G Ethernet driver DMA fixes (packet loss
  remains a known issue).
- ZSBL: FDT dump; dynamic PCIe node parsing from conf.ini.
- Bundled Linux rebased on 6.12.10; ACPI/SSWI/MSI support.

# 1.0.0_2025-01-09

## Changes

- Initial SG2044 firmware release for the EVB.
- ZSBL: platform/block/MTD/boot-device driver model, SPI NOR and SD boot,
  conf.ini support, eFuse memory information.
- OpenSBI: SG2044/BM1690 platform support.
- EDK2: SG2044Pkg with ACPI tables, SMBIOS from conf.ini, BIOS menu and
  firmware update application.
- Bundled Linux: initial 6.12 support for SG2044.
