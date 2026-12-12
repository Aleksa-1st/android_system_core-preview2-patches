# SM-T560 Preview 2 changes for system/core

This repository supplies the Preview 2 source patch for the Wi-Fi Samsung Galaxy Tab E SM-T560, running LineageOS 19.1 on Android 12L. Handle recovery reboot on a device without /misc.

Apply preview2.patch at system/core on upstream commit 1dd6bab94356caa929a505fe5059954536b21a0a. The patch reconstructs Git tree b811698299b22b537f7dcaaa851e0ee221844bd4. The manifest pins the original upstream checkout and the helper validates the patch digest and reconstructed tree before applying it. [Upstream repository](https://github.com/LineageOS/android_system_core) · [Pinned manifest](https://github.com/NikeDudeeGAMER/android_manifest_gtelwifi_preview2).

AOSP, LineageOS and the Preview 2 port contributors retain attribution. ORIGIN.json records the upstream revision and the published Preview 2 source series that supplied these updates. Upstream commits and file-level notices remain available in the pinned source. The Apache 2.0 license and relevant upstream notice files accompany the patch. File-specific terms continue to apply to the corresponding source.

The patch is intended for the published Preview 2 source baseline. A fresh Android build and hardware qualification remain pending. [Preview 2 release and source archive](https://github.com/NikeDudeeGAMER/lineage-19.1-gtelwifi/releases/tag/preview-2).
