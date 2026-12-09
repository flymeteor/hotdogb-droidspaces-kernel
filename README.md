# hotdogb Droidspaces kernel (GitHub Actions build)

Builds a OnePlus 7T (hotdogb, sm8150, kernel 4.14) kernel from the exact
LineageOS source commit used by the target ROM
(`0b4eb02f8ce6e1718f4b0bc258d8c3013b31038e`), starting from the ROM's own
extracted kernel config (`configs/stock.config`, from /proc/config.gz) and
enabling the Droidspaces-required options listed in `configs/droidspaces.config`.

Run via Actions tab -> "Build hotdogb Droidspaces kernel" -> Run workflow.
Download the `hotdogb-droidspaces-kernel` artifact: AnyKernel3 zip (flash via
recovery) plus raw Image.gz-dtb. Keep the original boot image backup before
flashing anything; if the new kernel is Magisk-patched in the original boot
ramdisk, AnyKernel preserves it (systemless repack).
