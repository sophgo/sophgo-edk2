# SG2042 Firmware Release Notes

SG2042 platform firmware (UEFI/EDK2) release notes. A release bundles the
complete boot chain (ZSBL, OpenSBI, EDK2) with the board device trees and
overlays; the install image is `firmware.bin` / `firmware.img`.

Supported platforms: SG2042-EVB, MilkV-Pioneer and SRA1-20.

Version strings use the form `<major>.<minor>.<patch>_<date>`. From 3.0.0
on, SG2042 and SG2044 are built from the shared `devel-sophgo` branch and
use the same BIOS version.

# 3.1.0_2026-12-03

## Changes

- BMC/IPMI: the BMC configuration page is enabled through
  `PcdBmcConfigSupported` instead of an implicit "server platform" test;
  the legacy IsServerPlatform machinery was removed.
- SG2042 board DSC files define `ACPI_ENABLE`, keeping ACPI builds
  consistent across the board variants.
- BIOS version unified at 3.1.0; the bundled ZSBL was updated.
- Internal: shared platform code moved out of SG2044Pkg (no functional
  change).

# 3.0.0_2026-11-03

## Changes

- SG2042 and SG2044 share the `devel-sophgo` branch and a common BIOS
  version.
- One build entry (`tools/envsetup.sh`) builds all ten SG2042/SG2044
  platforms.

# 1.5.1_2026-10-15

## Changes

- Fixed an incorrect PCIe DMA range.

# 1.5.0_2026-10-12

## Changes

- The x64 emulator is always built and gated at runtime.
- DebugConfigDxe setup switches added; SPCR is gated on the debug serial
  switch, which defaults to disabled.
- The bundled ZSBL was updated.
- Internal: emulator DriverEntry gated on `PcdMauEmulationEnabled`.

# 1.4.3_2026-06-17

## Changes

- Fixed the PCIe controller used in MCFG.
- Ethernet removed from DSDT.
- Bundled OpenSBI/fip fixes: the virtual timer could never expire; PCIe
  max payload set to 128; virtual timer update frequency slowed down;
  PCIe QoS reset from highest to normal.

# 1.4.2_2026-04-24

## Changes

- Setup hotkey changed from ESCAPE to F2.

# 1.4.1_2026-04-08

## Changes

- Fixed the BIOS version shown in UiApp.

# 1.4.0_2026-04-07

## Changes

- ZSBL 3.0.3: socket ID added to the device tree; ROM boot fix; scheduler
  time-slice fix; SMP count defined per platform.
- OpenSBI: cold-boot wait simplified; compile fix without debug.
- PCIe: removed the Sv39 workaround; fixed MMC/SD and Ethernet IO
  coherency; PCIe segments of the second socket start at 4; bus count is
  255; SRA1 second-socket segments added; `_CCA` set to 1.
- Boot option processing optimized.
- fip.bin: RISC-V CPUs and PCIe are IO coherent now; PCIe write reorder
  disabled on single-chip systems.

# 1.3.0_2025-12-10

## Changes

- ACPI support for the SG2042 platforms; runtime services supported.
- ZSBL passes its DTB to OpenSBI and EDK2.
- OpenSBI virtual global timer driver added.
- Bundled Linux updated to 6.6.119; ACPI enabled by default.

# 1.2.0_2025-06-09

## Changes

- ZSBL: secure boot (RSA/SM2), FDT overlay, DTB passed to OpenSBI and
  EDK2, INI parser and SPI clock (12.5 MHz) fixes, memory test command.
- Bundled Linux: PGD pre-allocation for the vmalloc area, HZ=1000
  defconfig, on-chip Ethernet disabled, PCIe controller 1 MSI-X support.
- Bootloader: PXE boot; Fedora/openEuler image build script fixes.

# 1.1.0_2024-12-25

## Changes

- Initial SG2042 EDK2 firmware release.
- ZSBL framework refactor: device model, boot devices, SD/FAT32 support,
  stack protection.
- Bundled Linux 6.1.31: IPMI and RAID card drivers in the defconfig, cache
  information, PCIe MSI-X, spifmc transfer fix for transfers above 64 KiB.
- Bootloader: PXE boot and image build script fixes.
