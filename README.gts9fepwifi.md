# SM-X610 (`gts9fepwifi`) kernel notes

This tree contains Samsung's Android 15 s5e8835 kernel source for firmware
`X610XXS8CYG1`, plus local fixes used to boot LineageOS 24 on SM-X610.

## Working build

Use the Samsung release's Clang `r450784d` (Clang 14.0.6),
`PLATFORM_VERSION=13`, `TARGET_SOC=s5e8835`, `LLVM=1`, and
`DTC_FLAGS=-@`. The Lineage device tree selects
`s5e8835-gts9fepwifixx-bringup_defconfig` and packages the DTB in a Samsung
DT table using `device/samsung/gts9fepwifi/configs/kernel/dts/s5e8835.cfg`.
The corrected `s5e8835.dts` produces an FDT byte-identical to the stock
SM-X610 FDT.

The kernel, 284 vendor ramdisk modules, and two `vendor_dlkm` modules must be
built and flashed as a matching set. The tested Lineage outputs are
`boot.img`, `vendor_boot.img`, and a `vendor_dlkm` image repacked from the
source-built modules. The device tree and module packaging script live outside
this kernel repository.

Lineage's default Clang `r596125` (Clang 22.0.2) builds after a few source
compatibility fixes but the resulting image set did not boot on the tested
tablet. Keep `r450784d` for the known-working build until that regression is
isolated.

The bring-up defconfig disables several Samsung protection features and is
for development. The original Samsung defconfig remains available for
comparison.
