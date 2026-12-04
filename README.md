# Apple Broadcom firmware for the T2 overlay

`distfiles/apple-bcm-firmware-26.7.3.tar.zst` contains Apple Wi-Fi and Bluetooth firmware extracted from the Intel BaseSystem in the macOS Tahoe 26.7.3 full installer, build `25G342`. The image was reconstructed from `AssetData/payloadv2/basesystem_patches/x86_64BaseSystem.dmg` and verified against Apple's signed `AssetData/Restore/BaseSystem.chunklist`. Its SHA-256 is `a50b68cc5e3880a598dccc0dec09d2adc9ba00e2934acff85d8d380faf1b035b`.

The [Apple installer](https://swcdn.apple.com/content/downloads/02/21/142-54128-A_OWMUBNYT6S/xlorkwl2msc8dgn34ayr8dk2jm8xka68z3/InstallAssistant.pkg) supplies the firmware under `/usr/share/firmware`. The [pinned t2linux extractor](https://github.com/t2linux/wiki/blob/11fc0a8d8cfb61affd0cb9d1ac245c1b6c16d3cd/docs/tools/firmware.sh) converts the Mac filenames to Linux driver names. The distfile contains the resulting `brcm/` tree, including 68 Wi-Fi entries and 40 Bluetooth entries.

The overlay README documents how to put the archive in Portage's `DISTDIR` and select the Tahoe ebuild.

The bundle also includes `distfiles/apple-bcm-firmware-14.0-1-any.pkg.tar.zst` for boards outside the Tahoe set. Both archives match the overlay's Portage Manifest. Run `sha256sum -c SHA256SUMS` inside `distfiles/` to verify your copy.
