# Linux on the Google Pixel 4a

Native Linux with BengalOS and Phosh on the **Google Pixel 4a LTE** (`sunfish`, Qualcomm SM7150). The Pixel 4a 5G (`bramble`) is a different device.

**Development port · 20 December 2026.** The Pixel booted Linux 7.4-rc7 from RAM and returned to its usual 7.2.8 kernel on the next restart. There is no public installer yet.

## Hardware support

These are results from one development handset. December results span several default builds. Earlier results are from November and may depend on configuration outside the image. A hardware result does not imply upstream support or availability in a public image.

| Feature | Evidence | What worked and what remains |
| --- | --- | --- |
| Boot, Wi-Fi and Phosh | December | The phone restarted unattended and brought up Wi-Fi and the desktop. |
| Display and video | December | Backlight, display output, rotation, writeback and hardware video decoding were demonstrated. |
| Touch and graphics | November | Touch input at login and Adreno 618 acceleration with Mesa worked. |
| Storage and CPU | December | UFS storage and CPU idle states were exercised. |
| Audio | Partial | Both built-in microphones captured audio in December. Speaker and headphone output worked in November. Speech capture through a wired headset still needs a physical test. |
| Cameras | Experimental | Front 8 MP and rear 12 MP JPEG and DNG captures worked. Rear 1080p video recorded with audio. Restarting rear preview can trigger a camera bus timeout. Image quality and reliability remain under development. |
| LTE, calls and SMS | November | Mobile data, SMS and a two-way earpiece call worked on an earlier setup. Do not rely on this port for emergency calls. |
| Bluetooth and NFC | Partial | The Bluetooth controller powered up and NFC reader polling worked in November. Pairing and card emulation are unconfirmed here. |
| Charging and battery | Partial | Charging and battery percentage were reported in November. Current readings were unreliable and 9 V charging remains unverified. |
| Suspend | Partial | Earlier builds completed multi-hour suspend-to-idle tests. Deep sleep remains unconfirmed. |
| Sensors and GPS | Partial | Accelerometer, light, proximity and magnetometer readings worked in November. Satellite reception was observed, but a position fix remains unconfirmed. |
| Fingerprint | Unverified | Enrollment and identification with a real finger still need verification. |
| U-Boot | Tested on device | A development build of 2027.01-rc4 with a USB clock fix accepted console commands and transferred a 96 MiB disk image to RAM over Fastboot. |

## What the 7.4-rc7 trial covered

The phone booted `7.4.0-rc7-sm7150-sunfish-review4` with BengalOS 0.26.1210.2. SSH worked over USB and Wi-Fi, including after one 20-second suspend-to-idle test. Wi-Fi SSH took a second attempt after wake. The modem and both DSPs started. The rear camera driver retried its first sensor ID read and then attached. Older kernels also logged this retry. Camera capture and calls on this kernel still need testing.

U-Boot loaded the boot manager and kernel from a temporary EFI disk. The matching modules and two module loading rules were staged on the phone and removed or restored after the trial. Both Android boot slots and the default EFI entry matched their pre-test hashes after reboot.

## Installation and recovery

**No installable release is available here yet.** The development phone runs BengalOS with kernel `7.2.8-sm7150-sunfish-integ5h` and uses `integ5g` as a fallback. The kernel, module extensions and userspace must match. The links below cover only parts of that setup.

Before an installation guide can be published, the project needs a matching image and source manifest, checksums, firmware requirements, a verified partition layout and a tested rollback procedure. Keep a working boot entry and device-specific backups. Do not flash the raw U-Boot output or combine older distribution instructions with this development build.

## Source and upstream work

| Component | Available material |
| --- | --- |
| U-Boot | [Pixel 4a review candidate](https://github.com/miromraz/u-boot/tree/6998f4795a352eead79f8a4fb26a91be6e37363b) and [cross-build instructions](https://github.com/miromraz/mobile-linux/blob/main/verification/README.md#qualcomm) |
| Linux | [Earlier integration base](https://github.com/miromraz/linux/tree/56319b1e6c12cecd49de033852b0e0f15fccb1f3) and [six microphone changes](https://github.com/miromraz/linux/tree/9c553ca1bce34972a19b331c616c7393a3c0204b). This combination has not been built or booted. |
| Distribution | [Earlier Mobian port](https://github.com/miromraz/mobian-pixel4a-port) for historical context. The current BengalOS recipe and complete kernel series are still under publication review. |

The working boot chain starts with Google’s bootloader, then U-Boot and systemd-boot. The public U-Boot candidate linked above predates the USB clock fix. On this handset, starting an earlier build from Fastboot masked a USB console failure that appeared when the same build was installed.

## Credits and related ports

This port builds on work by the Linux, U-Boot, Qualcomm mainlining, BengalOS, Debian, Phosh and Mesa communities. Development includes AI-assisted integration. Individual source histories carry contributor attribution.

See [Mobile Linux](https://github.com/miromraz/mobile-linux) for related devices and shared development work.
