# Pixel 4a LTE · stock Android compared with Linux

**Google sunfish · 21 December 2026** · [Linux results by feature](FEATURES.md) · [Device guide](README.md)

Linux exposes manual front sensor gain. Google’s app records 4K video and slow motion. The tested Pixel’s GPU frequencies agree with its own vendor table, including the 700 MHz ceiling.

## Cameras

[30 stock functions and their Linux results](README.md#stock-camera-checklist) · [Hardware processing](README.md#hardware-processing)

[Google’s hardware specifications](https://support.google.com/pixelphone/answer/16043605?hl=en-AS) cover several models. The comparisons use the Pixel 4a LTE section. [Camera results](FEATURES.md#photography) identify which Linux app and kernel revisions ran each test.

| Function | Stock Android | Linux | Comparison |
| --- | --- | --- | --- |
| Gain control | [OCWorkbench’s launch review](https://en.ocworkbench.com/google-pixel-4a-review-the-mid-ranger-with-fantastic-night-shooting-capabilities/) reported no manual ISO control in the camera app. | Front manual gain timing worked on integ5g. Front exposure lock worked on review6 with v8p. | **Linux offers direct test controls.** A gain request is different from a calibrated ISO dial. This says nothing about third-party Android apps. |
| HDR+ | [Google documents HDR+ with dual exposure controls](https://blog.google/intl/en-in/products/hardware/new-pixel-india-2020/). | Both cameras merged four frames on review6. The front JPEG and DNG recorded −⅔ EV. In dark video, +1 EV and Auto reached the same exposure target. With torch lighting, −1 EV, Auto and +1 EV produced distinct brightness levels. | Linux now has separate brightness and shadow sliders. No matched image-quality test. |
| Rear still | 12.2 MP dual-pixel sensor. | JPEG and DNG bursts at the nominal 12 MP size. | Same resolution class. No matched dynamic-range or low-light result. |
| Front still | 8 MP. | 8 MP JPEG and DNG. An earlier run paired 3280 × 2464 RAW10 and processed output. | Nominal resolution reached. One ISO 615 DNG matched all six noise coefficients. |
| Focus | Dual-pixel phase detection. | On review6 the tapped area took effect, but focus failed in dim light. Both torch-lit board photos were blurry on v8p. v16 to v19 follow the stock method with phase and contrast. Room light gave sharp photos, dim light often ended at the near limit. | **Partial.** No matched stock time or tracking result. |
| Stabilization | Google lists optical and electronic stabilization. | Controller response only. The motion test could not establish effectiveness. | Stock has the confirmed feature. Neither jitter nor blur has been compared. |
| Rear recording | 4K30 and 1080p at 30, 60 and 120 fps. | On review6 with v10, short silent clips in all four modes with no missing frames. Sound was last recorded at 1080p30. | **Modes reached.** No matched picture quality, heat or long-recording test. |
| Front recording | 1080p30. | On review6, the app recorded 102 frames over 3.40 seconds. | **Mode reached** on that build. Endurance and A/V sync remain open. |
| Hardware color conversion | A software reference modeled the vendor path. | With a real 2016 × 1512 test frame, 99.9% of luma samples differed by at most one code value. In a separate very dark full-size frame, 4.7% differed by more than one. | **Reference comparison only.** Neither frame was a side-by-side Android photo. |
| Preview restart | No matched Android restart loop. | The rear camera timed out on restart on 7.2.8. A 7.4 RAM boot also retried a sensor read. | A Linux fault. The three timeouts in twelve boot records are a different test, not a preview failure rate. |

## SoC and board

| Function | Stock reference | Linux evidence | Comparison |
| --- | --- | --- | --- |
| FastRPC audio heap | [Google’s SDMMAGPIE source](https://android.googlesource.com/kernel/msm/+/c6d66c401d23a399a453b64824bb74945e4708d3/arch/arm64/boot/dts/qcom/sdmmagpie.dtsi#575) and a live LineageOS tree specify a reusable 12 MiB pool. [Android starts a separate audio listener](https://android.googlesource.com/device/google/sunfish/+/refs/tags/android-13.0.0_r84/init.hardware.rc#539). | On 21 Dec 2026 review6 had root and sensor listeners active without this pool. | Configuration differs. No measured audio loss attributed to it. |
| CPU limits | Vendor limits of 1804.8 and 2208 MHz for the two policies. | Both maxima reached under load on integ3. | **Matching maxima.** Thermal policy and sustained performance remain separate. |
| GPU | Seven operating points from 180 to 700 MHz for this hardware bin. | Linux exposed the same seven and recorded 994 transitions in an earlier session. | **Matching table.** A generic 750 MHz figure would misstate the gap on this handset. |
| UFS read | Earlier stock AndroBench reference of 502 MB/s. | A separate 4 GiB Linux read reached 481 MB/s on integ3. | **Inconclusive.** Different tools and workloads prevent a speed ranking. |
| Neural processor | The reference model ran on the LineageOS test system. | Linux booted the firmware and exchanged messages. | Linux inference remains open. The factory software was not measured. |
| Vibration | Factory board settings and earlier Linux settings used different drive levels. | DRV2624 registered and exposed rumble. | No side-by-side measurements of strength, sound or energy. |
| Charging | Google specifies 18 W fast charging. | An October record shows a 9 V contract. review6 reported charging. | Neither reading establishes sustained input power. |
| Cellular | Google lists nano-SIM and eSIM support. | LTE data, SMS and two-way earpiece calls worked in November. No eSIM result. | Physical SIM functionality reached an earlier build. Current registration remains unverified. |
| Sleep | No Android current trace under matched conditions. | Two timed wakes passed on the installed review6 kernel, one with active DSP work. Full system power collapse remains open. | Wake success alone cannot establish comparable battery life. |

The CPU, GPU and haptics comparisons use vendor configuration records and earlier Linux observations. The launch review describes one app version. These notes summarize development evidence with AI assistance.
