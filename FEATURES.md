# Pixel 4a LTE · Linux feature status

**Google sunfish · SM7150 · BengalOS 0.26.1210.2**

[Device guide](README.md) · [Stock comparison](STOCK.md) · [Camera tests](#photography) · [SoC tests](#compute-and-security)

On 21 December 2026 the Pixel booted **`7.4.0-sm7150-sunfish-review6`** as its default. The fallback is `7.2.8-sm7150-sunfish-integ5h`. The Pixel 4a 5G (bramble) is a different device.

**5h** and **5g** below refer to the December kernel builds integ5h and integ5g. **review6** is the installed 7.4 kernel. Camera build **v8q** replaced v8p on 21 December. **v10** replaced it on 22 December with new sensor, camera and image processor drivers, followed the same day by v11 and v12b. v14 to **v19** came on 23 December; v19 is installed now. The earlier RAM trial used a different module set. November tests used earlier configurations, including separate voice and sensor software.

[How to read the results](#stage-definitions) · **Working** means the operation passed on the installed setup.

[Boot and storage](#boot-and-storage) · [Display and input](#display-and-input) · [Photography](#photography) · [Video](#video) · [Sound and voice](#sound-and-voice) · [Networks and location](#networks-and-location) · [Sensors and sleep](#sensors-and-sleep) · [Compute and security](#compute-and-security) · [Buses and clocks](#buses-and-clocks)

## Boot and storage

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Boot to Phosh | ![Working] | review6 | The normal systemd-boot entry reached BengalOS with Phosh running and Wi-Fi connected. |
| Unattended access | ![Worked earlier] | integ5h | On 20 December Wi-Fi connected 26.5 seconds after Linux started. SSH worked over Wi-Fi and USB without unlocking the phone. |
| BengalOS image | ![Partial] | integ5h | The fallback uses release 0.26.1210.2 with a 779-module extension. Some accelerator firmware was staged separately. |
| U-Boot USB console | ![Working] | 20 Dec | The installed development build accepted commands after a USB clock fix. An earlier RAM launch had hidden the failure. |
| Fastboot transfer | ![Trial only] | review6 | A 96 MiB EFI disk reached RAM in 4.169 seconds. Both disk and boot manager checks passed. Eight loaded drivers matched the trial package. |
| Linux 7.4 boot | ![Working] | review6 | The normal systemd-boot entry started BengalOS after a one-shot trial. The bootloader and both Android boot slots stayed unchanged. |
| Return from RAM trial | ![Worked earlier] | integ5h | After a second normal boot all 12 slot, EFI and configuration hashes matched. Only the 5h extension remained active. |
| Failed boot retry | ![Offline only] | QEMU | The retry menu is installed. A failed automatic image was exercised in QEMU only. A stalled processor or USB transfer can still block recovery. |
| Internal UFS | ![Worked earlier] | integ3 | Storage exercised on 13 December. No sustained transfer rate claimed for 5h. |
| SD host controller | ![Unverified] | — | No independent SDHCI transfer result. The controller inventory does not imply a removable card slot. |
| Board EEPROM | ![Unverified] | — | A board memory device appears in earlier descriptions. No Linux consumer or verified field map recorded. |

## Display and input

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Internal display | ![Worked earlier] | December | Earlier tests demonstrated output at 60 Hz. The review6 boot reported an enabled link without a visual check. |
| Brightness | ![Worked earlier] | Earlier | Brightness control responded. No calibrated luminance measurement. |
| Display processing | ![Worked earlier] | integ2 | The display pipeline worked on 12 December. Early memory faults are tracked separately below. |
| DSI link | ![Partial] | October / review6 | DSI was enabled on the installed build. A display-off hang occurred in October. Repeated blank and wake cycles remain open. |
| Display timing | ![Fault] | review6 | The display driver failed to find the encoder during vertical blanking and also logged a scanout lookup failure. The link stayed enabled. The first error also occurred on 7.2.8. |
| Writeback | ![Worked earlier] | integ2 | Display output could be written back to memory. This does not establish an external display path. |
| Rotation | ![Worked earlier] | integ2 | The rotator passed on the December default after earlier one-off kernel experiments. |
| Adreno 618 | ![Worked earlier] | November | Mesa FD618 exposed OpenGL ES 3.2 and GPU scaling from 180 to 700 MHz. |
| ST touch panel | ![Worked earlier] | November | FTS5 input accepted a PIN at the greeter. The test recorded 740 interrupts. |
| Synaptics touch | ![Other variant] | Prototype only | Some prototype board descriptions include Synaptics. This handset uses ST hardware. |
| Power key | ![Worked earlier] | Earlier | Wake behavior was observed. Long press and wake in the trial remain open. |
| Volume keys | ![Unverified] | — | Input paths exist. Separate up and down events and desktop volume changes remain unverified here. |
| Haptics | ![Detected] | November | DRV2624 registered a rumble input device. Pulse strength and waveform fidelity remain open. |
| Indicator LEDs | ![Unverified] | — | PWM channels alone do not establish that visible RGB indicators are fitted. |
| FPC fingerprint software | ![Partial] | November | The trusted application reloaded. Hardware identification with a finger remains unverified. |
| Fingerprint unlock | ![Unverified] | — | No real-finger enrollment, match or lock-screen unlock has been demonstrated. |

## Photography

### Photo controls

The 19 December tests used 7.2.8. The 21 December tests used review6 with updated camera and video drivers. The original 7.4 RAM trial only covered startup and wake.

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Rear burst · IMX363 | ![Working] | review6 · v8q | Two four-frame bursts each produced a 4032 × 3024 JPEG and a base-frame DNG. The earlier v8p app test also returned to preview. |
| Front burst · IMX355 | ![Working] | review6 · v8p | Two attempts missed the exposure result on v8o. After the timing fix the app saved a 3280 × 2464 JPEG and DNG and returned to preview. |
| Raw and processed pair | ![Working] | review6 · v8p | All four RAW frames per sensor matched their processed frames by sequence. The largest completion gap was 1.162 ms. |
| Camera switching | ![Working] | review6 · v10 | The app switched from rear to front and back and resumed preview after each capture. |
| Front PNG | ![Worked earlier] | integ5g · v8i | The app switched sensors and saved an 8 MP front PNG. |
| Self-timer and guides | ![Working] | review6 · v8p | The three-second timer ran with the grid visible on each camera. |
| Exposure lock | ![Working] | review6 · v8p | After the timing fix, the front JPEG and DNG both recorded −⅔ EV at ISO 615 and 30 ms. |
| Rear video exposure with torch | ![Working] | review6 · v8p | With the lens facing the desk in a 209-frame 1080p clip, mean brightness fell from 159 on Auto to 104 at −1 EV and rose to 217 at +1 EV. Both changes exceeded the four-level threshold. |
| Video exposure in dim light | ![Partial] | review6 · v8p | The bright-scene check failed in a dark scene. +1 EV and Auto reached the same exposure target. The front still test measured a different operation. |
| White balance | ![Partial] | integ5c trial | 312 of 320 grid comparisons were within 0.01%. The later host check matched all 320. A host result cannot establish live color fidelity. |
| Local tone processing | ![Partial] | review6 · v8o | Local tone processing ran on a 4032 × 3024 rear JPEG. No matched scene establishes shadow detail or highlight retention. |
| Front noise model | ![Partial] | review6 · v8p trial | All six DNG noise coefficients matched the corrected profile at ISO 615 before the v8p reboot. Other sensitivities remain ungraded. |
| Zero shutter lag | ![Working] | review6 · v19 | The running viewfinder keeps raw frames. A photo merges frames from before the press, and the next one was possible after 0.4 seconds. Lying still only, no moving subject yet. |
| Four-frame raw merge | ![Working] | review6 · v8p | Both cameras merged four frames and saved an original exposure as DNG. [HDR processing](README.md#how-a-photo-is-made) |
| Night Sight | ![Partial] | review6 · v19 | Both cameras merged 15 frames. The rear photo was saved after 17 seconds and the preview was back after 7. A 251-second tripod run on v10 also saved a 12 MP photo. The rebuilt mode has not been outside yet. |

### Focus and stabilization

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Automatic hybrid focus | ![Partial] | review6 · v19 | Contrast and phase focus follow the stock method, with the gyroscope since v18. All rear photos in room light were sharp. In dim light, about 60 ms at gain 40, most ordinary photos ended at the near limit. Moving subjects remain untested. |
| Tap focus | ![Partial] | review6 · v19 | A hands-on test of v10 focused where the picture was tapped. Since v17 the measured spot is right in every video and photo mode. A plain surface in dim light still fails. |
| Video focus | ![Partial] | review6 · v16 to v18 | Under the LED the lens reached the sharpest point in 10 of 10 starts at 1080p60 and 8 of 10 at 1080p30. In dim light 1080p60 and 4K30 ended at or close to the near limit. Subject tracking remains unverified. |
| Optical stabilization | ![Partial] | 11 Dec | The controller responded. The test motion was outside the relevant frequency band. No trustworthy blur reduction measurement. |
| Electronic stabilization | ![Unverified] | review6 · v19 | A gyroscope-based stabilizer is installed and stays off without a calibration of this phone. There is no stabilized and unstabilized video pair from the same motion test. |
| Face detector reports | ![Partial] | review6 · v10 | The hardware detector returned 60 empty reports on v8f. The app now finds faces in software and passes them to exposure and focus. No real face tested on the phone. |

### Processing and recording

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Hardware color conversion | ![Trial only] | integ4 trial | The V4L2 converter passed 57 of 57 compliance checks and processed 100 frames at 2016 × 1512. The comparison used a software reference, not a paired Android photograph. |
| Hardware postprocessing | ![Working] | review6 | The IPE processed preview and recording streams on both sensors. Earlier v8e tests returned 40 of 40 frames per sensor. |
| Bayer processor | ![Offline only] | 19 Dec | Development work exists off device. No sensor-to-BPS image was dispatched on the tested path. |
| Temporal filtering | ![Offline only] | 19 Dec | The reduced-frame helper has host tests. No complete multi-pass sequence with verified frame history and buffer lifetimes on the phone. |
| Front 1080p30 | ![Working] | review6 · v8o | The front clip decoded with 102 frames over 3.40 seconds. No front microphone result. |
| Rear 1080p30 | ![Working] | review6 · v8o | A 5.20-second clip with tap focus and reset contained 156 frames. |
| Rear video and mic | ![Working] | review6 · v8o | Both tracks decoded. The 1080p clip contained 95 H.264 frames and 148 AAC packets. Long-term sync remains unmeasured. |
| High frame rate and 4K | ![Working] | review6 · v10 | Rear clips decoded with no missing frames: 1080p60 with 272, 4K30 with 138, and 1080p120 saved as 451 slow-motion frames. About five seconds each, silent, in the dark. Bitrate with real motion, heat and long recordings remain untested.
| Time lapse | ![Working] | review6 · v10 | A 12-second recording became an accelerated 1080p clip. Long runs are untested. |
| Motion Photo and Top Shot | ![Working] | review6 · v10 | The JPEG carried a 2.2-second H.264 clip. The app offered five other moments and saved the chosen one. |
| Portrait blur | ![Partial] | review6 · v10 | The installed tool blurred the background of a public 12 MP test portrait in 1.7 seconds. No live photo of a person. |
| Zoom to 12 MP | ![Partial] | review6 · v10 | A 2× burst saved at 4032 × 3024. Detail against a plain crop is unmeasured on the phone |
| Startup and restart | ![Fault] | integ5h / review6 | The control bus timed out on a rear preview restart. A separate register read retried on review6. Three of twelve recorded boots had a similar timeout. |

### Capture pipeline

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Rear image correction | ![Partial] | integ5g / 5h | Automatic white balance and local tone processing ran. No comparison across a controlled set of lighting conditions. |
| Front image correction | ![Partial] | integ5h | The corrected front profile matched all six noise coefficients in the ISO 615 DNG. Other sensitivities remain open. |
| LED lighting | ![Working] | review6 · v8p and v8q | The torch lit a video on v8p and 12 MP stills on both builds. It switched off after each capture. Flash photos on v14 use the same steady light, as Google’s camera does with HDR+. |
| Camera control bus | ![Fault] | integ5h / review6 | A rear sensor read timed out and retried during the review6 RAM trial. Similar timeouts occurred on three of twelve recorded boots, including integ5h. |
| Camera serial link | ![Working] | review6 | Both sensors streamed over CSI-2. The earlier preview restart fault involved the control bus. |
| Stream routing | ![Worked earlier] | November | A hardware pixel path delivered NV12 in eight consecutive starts in November. This exercised one route. |
| Hardware processing | ![Partial] | November | Basic white balance and gamma controls worked on the earlier pixel path. Complete image quality parity remains open. |
| Image coprocessor | ![Partial] | December | December hardware processing depended on separately staged firmware. Clean-image startup remains open. |
| JPEG encode | ![Working] | review6 · v8p | The hardware encoder produced a 4032 × 3024 rear JPEG and a 3280 × 2464 front JPEG. |
| JPEG round trip | ![Worked earlier] | integ4 | 12 MP hardware encode and decode reached at least 48.9 dB PSNR on the test input. |
| Motion estimation | ![Unverified] | — | No independent motion-vector quality measurement for camera frames. |
| Camera bandwidth | ![Unverified] | — | No sustained bandwidth or contention measurement during concurrent capture and video. |
| Camera command engine | ![Unverified] | — | No independent command completion and recovery result. |
| Camera buffer mapping | ![Partial] | integ5h | Paired raw and processed buffers reached the app. Long-running mapping and release behavior remains open. |

## Video

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Venus encoding | ![Working] | review6 · v8o | Four 1080p clips decoded. An older stop error remains unresolved. |
| Hardware decoding | ![Worked earlier] | integ2 | An earlier December build passed a hardware decode check. Earlier fixed-resolution tests used clips up to 1080p. |
| VP9 resizing | ![Fault] | December trial | All 62 mid-stream resize vectors failed in the development test. Fixed-size clips do not cover this case. |
| CVP downscaling | ![Fault] | 5–6 Dec trial | Early December jobs hung the handset and required manual power-button recovery. The later Venus recording tests exercised a different operation. No later successful CVP job is recorded. |

## Sound and voice

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Speaker | ![Worked earlier] | November | Speaker-to-microphone loopback worked. Speakerphone calling remains a separate test. |
| Headphone playback | ![Worked earlier] | November | The wired output played audio. This did not test the headset microphone. |
| Earpiece | ![Worked earlier] | November | A live call carried speech in both directions with the earlier voice profile. |
| Built-in microphones | ![Worked earlier] | integ5g | Both inputs captured sound on separate left and right channels on 19 December. The later integ5h video recording did not test channel isolation. |
| Wired headset | ![Partial] | integ5h | Headphone output worked in November. 5h restored ADC data, but crosstalk can produce a signal without speech. A four-pole headset recording is still needed. |
| Hey Tux | ![Worked earlier] | integ5g | Wake detection passed on 19 December. The service was disabled at boot. Always-on operation remains open. |
| WCD9375 | ![Partial] | integ5h | Headset input reached the converter on 5h. Automatic switching and intelligible headset speech remain open. |
| SoundWire | ![Worked earlier] | integ5h | The revised transmit port assignment restored headset ADC transport. |
| Digital microphone link | ![Unverified] | — | No isolated SLIMbus transfer result. Built-in microphone capture alone does not identify this bus. |
| Low-power audio | ![Partial] | November | Audio operated through the DSP. A previous long sleep required a pin-control change. Normal low-power operation remains open. |
| DSP audio services | ![Worked earlier] | November | Audio services came up after a startup ordering fix. Media capture and the voice path used different configurations. |
| Audio timebase | ![Unverified] | — | No independent timestamp drift or cross-device synchronization result. |
| USB audio | ![Unverified] | — | Headset enumeration, duplex audio and DSP offload remain unverified. |

## Networks and location

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Modem startup | ![Working] | review6 | The modem processor started alongside both DSPs. The 20 December comparison found no SIM on either kernel. |
| Current SIM registration | ![Blocked] | review6 | ModemManager reported a missing SIM on 21 December. Calls, SMS and data still need a SIM test. |
| LTE data | ![Worked earlier] | November | A mobile data connection worked on the earlier setup. No 7.4 SIM test. |
| Voice calls | ![Worked earlier] | 7 Nov | Two-way earpiece call on 7 November. Speaker and headset routes remain open. Do not rely on emergency calling. |
| SMS | ![Worked earlier] | November | Messaging worked on the earlier setup. No trial result for delivery after sleep. |
| eSIM | ![Unverified] | — | Profile provisioning, selection and network registration remain unverified. |
| Packet acceleration | ![Unverified] | — | LTE connectivity alone cannot establish which transfers used hardware offload. |
| Modem shared data | ![Partial] | review6 | The board record was available before trial modem startup. Long-term persistence across updates remains open. |
| GPS location | ![Partial] | November | The receiver saw signals at 30–36 dB-Hz. A position fix remains unconfirmed. |
| Wi-Fi | ![Working] | review6 | Wi-Fi connected on the installed kernel. The 26.5-second startup measurement was on integ5h. |
| Bluetooth controller | ![Detected] | November | The Bluetooth controller powered up and appeared in Linux. |
| Bluetooth pairing | ![Unverified] | — | Pairing, headset music, hands-free audio and reconnection have no confirmed integ5h result. |
| NFC reader | ![Partial] | November | ST54J reader polling worked. Card emulation remains unverified. |
| Card emulation | ![Unverified] | — | Reader polling alone cannot verify card emulation. |
| NFC secure element | ![Unverified] | — | No separate secure-element transaction demonstrated. |
| USB networking | ![Working] | review6 | SSH over USB returned after the installed kernel woke from suspend. |
| USB host | ![Unverified] | — | OTG power, keyboard events and sustained mass-storage transfers remain unverified. |
| USB-C roles | ![Unverified] | — | Both orientations and repeated data and power role changes need physical checks. |
| DisplayPort | ![Unverified] | — | The earlier board configuration disabled display output. No external video signal demonstrated. |

## Sensors and sleep

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Sensor service startup | ![Fault] | integ5h | IIO Sensor Proxy failed during namespace setup on the first return from review6. The next boot recovered. An older GeoClue startup had a similar failure. |
| Accelerometer | ![Worked earlier] | November | Readings reached the sensor proxy through the DSP. |
| Gyroscope | ![Unverified] | — | No verified desktop angular rate stream on 5h. Lens telemetry is separate. |
| Magnetometer | ![Worked earlier] | November | LIS2MDL raw field readings were plausible. Fused heading remains unverified. |
| Ambient light | ![Worked earlier] | November | TCS3701 lux readings reached userspace. Automatic brightness response remains open. |
| Proximity | ![Partial] | November | The far state was observed. Physical near transitions during a call remain open. |
| Barometer | ![Unverified] | — | BMP380 appears in the sensor inventory. No verified pressure reading. |
| USB charging | ![Partial] | review6 | The installed build reported charging at 97%. The charge rate was not measured. |
| 9 V charging | ![Unverified] | October / integ5h | An older setup negotiated 9 V. Sustained charging current at that voltage has no confirmed integ5h result. |
| Fuel gauge | ![Partial] | November | Capacity readings worked in November. Current could read zero while charging. |
| Rail power monitor | ![Unverified] | — | No separate measurements for processor, accelerator and display rails. |
| Battery protection | ![Fault] | October | October checks found false overvoltage reports. Current limiting and thermal protection on integ5h remain unverified. |
| PMIC analog inputs | ![Worked earlier] | integ3 | Eight channels appeared. The sweep read die and battery thermistor temperatures. Alarm thresholds were outside this test. |
| Suspend-to-idle | ![Working] | review6 | Two timed sleeps on the default kernel completed with no failed resumes. The second lasted 20.974 seconds with a live FastRPC session. |
| Long idle periods | ![Worked earlier] | November | Earlier builds completed five-hour and eleven-hour shallow sleep tests. The long run used a pin-control change. |
| Deep sleep | ![Unverified] | — | Earlier five- and eleven-hour shallow sleeps completed without proving full SoC power collapse. |
| RTC wake alarm | ![Working] | review6 | A 20-second alarm woke the installed system. Long-term drift remains unmeasured. |
| Watchdog | ![Unverified] | — | The temporary boot’s 15-second panic setting does not establish watchdog recovery from a hard hang. |

## Compute and security

### Compute and memory measurements

The 13 December integ3 runs below tested the earlier 7.2.8 default. The corrected checks selected the appropriate pin controller, clock source and RTC offset. Initial checks of the wrong interfaces did not test the underlying hardware.

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Efficiency CPUs | ![Worked earlier] | integ3 | The first policy used eight frequencies in the test. It reached 1804.8 MHz busy and 768 MHz in the idle sample. |
| Performance CPUs | ![Worked earlier] | integ3 | The second policy used thirteen frequencies. It reached 2208 MHz busy and 300 MHz in the idle sample. |
| Thermal response | ![Worked earlier] | integ3 | The sweep found 28 thermal zones, including 12 CPU zones. CPU cooling reached state 2 and readings fell after load. This does not cover all thermal limits. |
| GPU speed bin | ![Worked earlier] | November | The unit’s seven GPU points were 180, 267, 355, 430, 565, 650 and 700 MHz. The vendor table agrees. A 750 MHz ceiling would refer to a different configuration. |
| GPU DVFS | ![Worked earlier] | November | The earlier camera2 kernel recorded 994 transitions in 44 minutes, including 273 directly from 180 to 700 MHz. The GPU subsequently reported runtime suspend. |
| UFS link | ![Worked earlier] | integ3 | One lane at high-speed rate B moved from gear 1 idle to gear 3 under load. A separate 4 GiB read measured 481 MB/s without a reported UFS error. |
| Storage integrity | ![Worked earlier] | integ3 | The readback digest matched. Each of ten later suspend cycles included a UFS read check. |
| Inline encryption hardware | ![Detected] | integ3 | The controller advertised 32 key slots. No inline-encrypted transfer was exercised. |
| NPU firmware | ![Trial only] | 12 Dec | The accelerator firmware reached the ready state and exchanged property requests. This test stopped short of executing a model. |
| NPU inference | ![Unverified] | Linux | An Android reference workload ran under LineageOS. No verified Linux inference output or CPU fallback comparison. |
| GPU and DSP inference | ![Working] | review6 · rpc8 | The GPU and both DSP workers completed a joint run without errors or retained buffer exports. This did not exercise the NPU. |
| DSP session lifetime | ![Working] | review6 · rpc8 | On 21 Dec 2026 the installed client completed 64 closes and the legacy client completed 128, including 64 immediate closes. Each release freed its heap and left no exported buffers. Inference matched reference tokens after an idle DSP restart and a separate suspend. The earlier RELEASE stall did not recur. Recovery from a real timeout remains untested. |
| Resume with peripherals | ![Working] | review6 | Wi-Fi and USB SSH returned on the same boot after RTC wake. The modem and both DSPs were running. No long-duration test on this kernel. |

### Controllers and power

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Interrupt delivery | ![Worked earlier] | integ3 | 160 interrupt lines were recorded. Architected timer counters advanced on all eight CPUs. |
| Reference clocks | ![Worked earlier] | integ3 | Linux reported 19.2 MHz for the crystal reference and 32 kHz for the sleep source. Their physical accuracy is unmeasured. |
| RPMh regulators | ![Partial] | integ3 | The resource controller bound and 33 of 49 regulators were identified as RPMh-related. No RPMh errors were recorded. Lowest-power votes remain unverified. |
| Always-on messaging | ![Detected] | integ3 | The AOSS QMP driver bound without a reported message error. This gives no system sleep-residency measurement. |
| Cache controller | ![Detected] | integ3 | LLCC and two bandwidth monitors bound. Per-client cache slice activation was not observable in this check. |
| Pin multiplexer | ![Detected] | integ3 | The corrected TLMM probe found 43 claimed pins across 128 groups. A complete active-to-sleep comparison remains open. |
| SPMI devices | ![Detected] | integ3 | Sixteen PMIC children appeared. RTC, analog inputs, GPIO, power key, Type-C and temperature alarm functions bound. |
| Peripheral engines | ![Detected] | integ3 | Seven GENI engines bound. The probe found touch, two amplifiers, digital microphone hardware and NFC clients, plus an active Bluetooth UART. |
| Remote messaging | ![Worked earlier] | integ3 | 27 rpmsg devices were present. The modem file service was active with no reported errors and the modem exported QRTR services. |
| Firmware startup | ![Partial] | integ3 | The corrected check saw GPU secure firmware and the packet accelerator. It did not establish Venus firmware startup in that run. |
| Clock offset | ![Worked earlier] | integ3 | The PMIC storage provider was present and the RTC was within 0.63 seconds of system time. Retention through complete power loss remains open. |

### CPU counters, DSP and security

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| CPU frequency | ![Worked earlier] | integ3 | Both schedutil policies reached their maximum under load. A matching peak clock does not establish equivalent thermal policy. |
| Idle states | ![Worked earlier] | integ3 | CPU idle exercised on 13 December. Cluster power collapse remains a separate question. |
| Performance counters | ![Worked earlier] | integ3 | CPU performance monitoring was exercised. Counter accuracy for every event remains open. |
| Audio DSP | ![Working] | review6 | ADSP started. A rear video included microphone audio. No call test. |
| Compute DSP | ![Working] | review6 | On 21 Dec 2026 rpc8 resumed a live FastRPC session after 20.974 s of s2idle and matched reference tokens after an idle CDSP restart. A separate [v3 DMA-BUF trial](https://patchwork.kernel.org/project/linux-arm-msm/patch/20261218-fastrpc-uaf-v3-1-9715b602b5fd@oss.qualcomm.com/) on review6 passed mapping after device close and final unmap. A separate local build (8bfb0811) kept all six CDSP mapping devices registered through idle restart and reopened both nodes. The six-patch trial (2e900c2b) passed buffer mapping, cleanup and a CDSP session open and close. Attribute filtering, failed-copy cleanup and audio pool handling passed isolated tests with simulated services. The phone lacks the audio pool for a live test. Recovery from a real RELEASE timeout remains unverified. |
| Titan M | ![Unverified] | — | No demonstrated Linux StrongBox or Weaver service on this build. |
| Trusted application | ![Partial] | November | The fingerprint application reloaded. Other trusted services have no general acceptance result. |
| Hardware random source | ![Worked earlier] | integ3 | The hardware supplied a 1 MiB sample. All 65,536 blocks of 16 bytes were distinct. This is a functional observation only. |
| Crypto accelerator | ![Unverified] | — | No isolated general-purpose hardware offload result. |
| SoC configuration | ![Worked earlier] | integ4 | The configuration interface was checked on 13 December. Earlier raw reads caused hangs. Avoid direct probing. |

## Buses and clocks

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Interconnect | ![Worked earlier] | integ3 | Five DDR nodes appeared. Bandwidth requests changed under load at the cache controller, external memory interface and cache interconnect. Actual bandwidth remains unmeasured. |
| Interprocessor messaging | ![Partial] | integ3 / review6 | The earlier sweep saw four QRTR nodes. The newer boot started both DSPs and the modem. Independent mailbox recovery remains open. |
| Global clocks | ![Unverified] | — | Peripheral activity exercises consumers. Complete runtime clock gating remains unverified. |
| Display clocks | ![Partial] | October / December | Scanout worked. Blanking and clock shutdown need separate coverage. |
| Video clocks | ![Partial] | December | Venus operated on December builds. Dynamic rates under concurrent streams remain open. |
| Camera clocks | ![Partial] | review6 | Still and video paths ran on 7.4. Repeated stop/start ordering remains unresolved. |
| Power domains | ![Unverified] | — | Individual domain shutdown and restoration have no complete coverage. |
| Address translation | ![Fault] | integ5h / review6 | Ten early SMMU faults preceded display initialization on review6, also seen on earlier builds. The visible effect remains unknown. |
| Wake interrupts | ![Partial] | review6 | RTC wake passed. Individual peripheral wake lines remain unverified. |
| System timers | ![Partial] | review6 | Timed sleeps completed. Independent timer accuracy remains unmeasured. |
| Peripheral DMA | ![Detected] | integ3 | Both GPI controllers bound. None of the 16 channels was busy during the check. Bulk transfers and recovery are unverified. |
| Streaming DMA | ![Unverified] | — | USB networking does not establish BAM offload. |
| CoreSight | ![Unverified] | — | No end-to-end hardware trace result recorded. |
| Crash capture | ![Unverified] | — | Persistent hardware crash reports have no verified recovery result. |
| USB debug block | ![Unverified] | — | The working serial console does not demonstrate the embedded USB debugger. |
| JTAG | ![Unverified] | — | Availability on this production handset is unknown. |

## Stage definitions

- **Working** — The named operation passed on the default setup. Broader reliability and related functions need their own evidence.
- **Partial** — Part of the feature works, or it requires special conditions.
- **Detected** — Linux sees a device or interface. Its intended use still needs confirmation.
- **Worked earlier** — An earlier configuration passed. The current default has no equivalent result.
- **Trial only** — A temporary kernel or experimental component passed on hardware.
- **Fault** — A test reproduced a problem on the listed build. The result column describes any later evidence.
- **Blocked** — A specific missing prerequisite prevented the test.
- **Offline only** — Only a build, simulation or off-device check is available.
- **Unverified** — The records do not establish whether the feature works. A dash means no relevant build was identified.
- **Other variant** — The hardware belongs to a different board variant.

Results from one device through 23 December 2026. Compiled with AI assistance from test records. [Source and recovery notes](README.md#installation-and-recovery)

[Working]: assets/status/working.svg
[Partial]: assets/status/partial.svg
[Detected]: assets/status/detected.svg
[Worked earlier]: assets/status/worked-earlier.svg
[Trial only]: assets/status/trial-only.svg
[Fault]: assets/status/fault.svg
[Blocked]: assets/status/blocked.svg
[Offline only]: assets/status/offline-only.svg
[Unverified]: assets/status/unverified.svg
[Other variant]: assets/status/other-variant.svg
