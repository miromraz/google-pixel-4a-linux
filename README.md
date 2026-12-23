# Google Pixel 4a on Linux

On the **Pixel 4a LTE** (`sunfish`, SM7150), BengalOS boots into Phosh and both cameras save JPEG and DNG photos. The rear camera also records 4K30, 1080p60 and slow motion. Reopening the rear preview can time out. The Pixel 4a 5G (`bramble`) uses different hardware.

**Linux 7.4 is the default.** The previous 7.2.8 kernel remains available in systemd-boot. There’s no public installer, and the published kernel sources don’t yet cover the running build.

## Hardware support · 22 December 2026

[All hardware tests](FEATURES.md) · [Camera](#camera) · [Stock checklist](#stock-camera-checklist) · [SM7150](FEATURES.md#compute-and-security) · [Stock Android](STOCK.md) · [Status key](FEATURES.md#stage-definitions)

| Feature | Support&nbsp;on&nbsp;Linux | Results on 7.4 unless noted |
| --- | --- | --- |
| Boot, Wi-Fi and Phosh | ![Working] | review6 started Phosh on a normal boot. SSH worked over Wi-Fi and USB before and after suspend. |
| Rear and front photos | ![Working] | v10 saved 12 MP rear and 8 MP front photos, a JPEG and DNG pair, night photos and a Motion Photo. |
| Tap to focus | ![Partial] | v8q focused on a selected edge under the torch. An earlier tap failed in the dark. |
| Video | ![Working] | v10 recorded silent clips at 4K30, 1080p60, 1080p30 and in slow motion with no lost frames. The rear microphone clip on v8o decoded with sound. Front audio and long recordings remain untested. |
| Rear preview restart | ![Fault] | On 7.2.8 the control bus timed out when the app reopened the sensor. A 7.4 RAM boot retried a sensor read. |
| Display startup | ![Fault] | Both 7.2.8 and 7.4 logged ten early memory translation faults. The display link stayed enabled despite separate [display timing errors](FEATURES.md#display-and-input). |
| Touch and graphics | ![Worked earlier] | Touch at login and Adreno 618 acceleration worked in November. |
| Calls, SMS and LTE | ![Worked earlier] | November tests included a two-way earpiece call. The December tests ran without a SIM. Do not rely on emergency calls. |
| Speaker and headphones | ![Worked earlier] | Both outputs played audio in November. |
| Headset microphone | ![Partial] | The input produced samples on 7.2.8. A speech recording through a wired headset still needs checking. |
| GPS | ![Partial] | The receiver saw satellites but did not confirm a position. |
| Charging | ![Partial] | Unreliable current readings prevented a sustained 9 V charging measurement. |
| Fingerprint unlock | ![Unverified] | No recorded enrollment or unlock with a real finger. |
| Suspend-to-idle | ![Working] | Two timed wakes passed on the installed kernel, including one with a live DSP session. Deep sleep remains unverified. |
| GPU and DSP inference | ![Working] | Adreno 618 and two Hexagon workers ran inference together. The compute DSP also resumed a session after sleep. |

## Camera

**21.5/30 points (72% coverage).** Seventeen functions passed in full and nine earned half credit. Image quality needs a separate comparison. Both sensors take full-size photos. The app merges a burst into a JPEG (seven frames in dim light) and saves the original exposure as a DNG.

On 22 December camera build **v12b** became the default on review6. It replaces v10 and v11 and keeps their camera drivers. The installed app then went through its photo and video modes in a dark room: 26 checks passed, no video frame was missing and the image processor reported no failed frame. The first v12 build could not save a rear photo in complete darkness; v12b fixes that. Exposure, noise reduction and Night Sight now follow the stock camera’s own rules. Night photos, the tripod mode, Portrait and the 2× zoom run on the phone. They earn half credit until they are judged on real scenes. Panorama, Photo Sphere and video stabilization are installed but unproven.

On 23 December build v14 became the default. A normal rear photo now uses frames taken before the press: the app was ready for the next one after 0.4 seconds and saved the file after 6. Flash photos use steady LED light and a merged burst, following the method found in Google’s camera. In a dark room 41 checks passed with no missing video frame and no failed image processor frame. Only the flash photo had light, so this run says nothing about picture quality in daylight.

v16 followed the same day. Phase detection reads the binned video modes as the stock camera does, so on a still scene 1080p60 focus reached the sharpest point in 10 of 10 starts instead of none, and 1080p30 in 8 of 10. Google’s colour shading correction, which had never been switched on, now runs for every frame. The image processor driver keeps one command buffer per recording: nine one-minute recordings at 1080p30, 1080p60 and 4K30 lost no frame. 46 checks passed on the phone. One host test for time lapse length failed now and then; v17 fixes the cause.

**v17** is installed since the late morning of 23 December. The viewfinder shows the tone of the merged photo and follows both sliders. Under the LED its mean brightness differed from the photo by 3.4 of 255, against 32 before. Focus in dim rooms gained two missing parts of the stock method. In light that weak that the sensor sees mostly noise it still runs to the near end, and so does the stock code on the same recordings. 46 checks passed; the photos taken in room light were sharp.

**v19** is installed since the afternoon of 23 December. Autofocus now reads the gyroscope as the stock camera does: a turn ends the hold, and the search waits until the phone is still. A tap on the front camera and in Night Sight ends by the stock app’s rules. The viewfinder no longer stops for a moment while a photo is computed: old app 8 of 56 presses with lost frames, new app 0 of 58, with the kernel’s huge page collector sped up to provoke it. 46 checks passed without a lost video frame, and the rear photos in room light were sharp. The gyroscope rules were tested with recorded and played-back movement, not in a hand.

One weakness remains in dim light. The app runs the sensor at full size, as stock does. At about 60 ms and gain 40 on a plain wooden shelf, most photos ended at the near limit and out of focus. Flash and Night Sight photos of the same scene were sharp. The stock focus code fails in the same way on a model of this scene. A phone with stock Android hasn’t been measured.

On 21 December the first 7.4 installation missed the front camera’s exposure result twice. Camera build **v8p** lets the matching measurement arrive one frame later. After a normal reboot the app saved a JPEG and DNG from each camera and returned to preview. The earlier **integ5g** and **integ5h** tests used Linux 7.2.8.

[Stock modes](#stock-camera-checklist) · [App controls](#app-controls) · [HDR and RAW](#how-a-photo-is-made) · [Hardware processing](#hardware-processing) · [Video](#video-and-sound) · [Test history](FEATURES.md#photography)

| Sensor | Preview on integ5g | Photos on review6 |
| --- | --- | --- |
| Sony IMX363, rear | 2016 × 1136 through the image processor. Hybrid autofocus tested at 2016 × 1512. | 4032 × 3024 JPEG and DNG. Tap focus can fall back to contrast alone. |
| Sony IMX355, front | 1920 × 1080 through the image processor. A separate test paired 25 full-size raw and processed frames. | 3280 × 2464 JPEG and DNG. The app saved the pair at ISO 615. |

### Stock camera checklist

Each row scores **1** for the named result on the installed 7.4 kernel, **0.5** for a partial result or an older build, and **0** for failed, untested or host-only work. Hardware blocks don’t earn extra points.

Stock features come from [Google’s announcement](https://blog.google/intl/en-in/products/hardware/new-pixel-india-2020/), the [video specifications](https://support.google.com/pixelphone/answer/16043605?hl=en-AS), [Photography Blog’s app walkthrough](https://www.photographyblog.com/reviews/google_pixel_4a_review) and [HardwareZone’s zoom test](https://www.hardwarezone.com.sg/mobile/smartphones/review-google-pixel-4a-review-great-performance-even-better-price). Comparing image quality will take photos of the same scenes on both systems.

| Stock function | Points | Linux result |
| --- | ---: | --- |
| Rear photo | 1 | v14 saved a 4032 × 3024 hardware-encoded JPEG and was ready for the next photo after 0.4 seconds. Three quick presses gave three photos. |
| Selfie | 1 | v10 saved a 3280 × 2464 JPEG. |
| RAW + JPEG | 1 | v10 saved a rear pair. On both sensors, v8p saved a four-frame JPEG and a single-frame DNG with matching ISO and exposure time. |
| Self-timer | 1 | Both cameras counted down three seconds and returned to preview. |
| Live preview | 1 | v10 drew 28.5 fps on the rear camera and returned to preview after every capture. In the dark the front view slows to 18 fps for a longer exposure. The earlier intermittent rear restart timeout remains open. |
| Rear 1080p with sound | 1 | A short clip decoded with both video and microphone tracks. |
| Switch cameras | 1 | v10 switched from rear to front and back in the same session. |
| Rear autofocus | 0.5 | v16 found the sharpest point of a still scene in 10 of 10 starts in the photo view and at 1080p60, 8 of 10 at 1080p30. In dim light the photo view often ends at the near limit; an earlier 20 of 20 was measured in a smaller sensor mode. Moving subjects and other distances remain untested. |
| Tap focus | 1 | In a hands-on test of v10 the camera focused where the picture was tapped. v12b applied a tap and returned to continuous focus by itself. Focus in dim light remains weak. |
| Dual exposure controls | 1 | Brightness and shadow sliders act in the viewfinder and in the photo. In room light shadows at +2 EV raised the mean brightness of a v17 photo from 105 to 148. |
| HDR+ | 0.5 | Both sensors merged four raw frames. No matched test of motion artifacts or retained highlights. |
| Optical stabilization | 0.5 | The rear controller responded. The motion test couldn’t measure blur reduction. |
| Front 1080p30 | 1 | The v10 clip had 155 frames, none missing. Audio on the front camera is untested. |
| Automatic white balance | 0.5 | Both sensors ran the algorithm. A changing-light comparison against stock is missing. |
| Live HDR+ preview | 0.5 | v17 draws the merged photo’s tone at 30 fps. Under the LED the view was within 3.4 of 255 of the photo. In daylight with strong contrast the rear view differed by 1.7 to 3.8. The front camera hasn’t been compared. |
| Night Sight | 0.5 | v12b returned to preview 7 seconds after the press and saved the rear photo after 17. A handheld street photo on v11 was not good enough; v12b rebuilt the mode and has not been outside yet. |
| Astrophotography | 0.5 | The tripod mode ran for 251 seconds and saved a 12 MP photo. No sky or star alignment tested on the phone. |
| Super Res Zoom | 0.5 | v10 saved a 12 MP photo at 2×, rebuilt from a burst. Its gain in detail over a plain crop hasn’t been measured on a real scene. |
| Portrait mode | 0.5 | On the phone, the installed tool blurred the background of a public test portrait in 1.7 seconds. No person has been photographed with it. |
| Face-priority metering | 0 | v10 sends detected faces to exposure and focus. No real face has been in front of the camera, so no effect is shown. |
| Motion Photos | 1 | v10 saved a JPEG with a 2.2-second clip inside. |
| Top Shot | 1 | v10 offered five ranked moments and saved the one picked, at 756 × 1008. |
| Panorama | 0 | A hands-on sweep on v10 failed. The mode was rebuilt after the stock app in v11 and has not been tried by hand since. |
| Photo Sphere | 0 | A guided capture is installed. No sphere captured yet. |
| Flash photo | 1 | In a dark room v16 saved two sharp, evenly lit 4032 × 3024 photos of a wooden shelf in matching colour, 8 seconds after the press. It was ready for the next one after about 2 seconds. With the phone lying flat after a cold start the stabilizer’s lens can swing and soften the picture. No photo of a person and no comparison with stock. |
| Fused video stabilization | 0 | A gyroscope-based stabilizer is installed but stays off until this phone is calibrated. |
| Rear 4K30 | 1 | v10 saved a 3840 × 2160 clip of 138 frames, none missing. |
| Rear 1080p60 | 1 | Eight short v16 clips and earlier one-minute recordings with the same driver had no frame missing. |
| Slow motion | 1 | v10 recorded 1080p from a 120 fps sensor mode and saved it at quarter speed: 451 frames, none missing. |
| Time lapse | 1 | v10 saved an accelerated 1080p clip from a 12-second recording. |

**17 full + 9 partial × 0.5 + 4 unverified or missing × 0 = 21.5/30 (72%).** Full passes alone account for **17/30 (57%)**. The clips were 5 to 12 seconds long, silent and recorded in the dark. These are selected capture functions. Gallery editing and Google Lens are outside the count.

### App controls

The GTK app uses a patched libcamera stack. Reproducing these results requires matching modules, firmware and sensor calibration. Installing a distribution camera app alone won’t give you this pipeline.

| Control | What you can select | Last phone result |
| --- | --- | --- |
| Photo | Burst JPEG, or JPEG plus a raw DNG | Both sensors saved pairs on v8p. |
| Quick capture | 3 MP rear or 8 MP front PNG | v8i saved a rotated 3264 × 2448 front PNG from the processed stream. |
| Camera selector | Rear or front | Switching returns to photo mode. v10 switched both ways in one session. |
| Framing | Off, thirds or golden ratio | The grid appeared during both v8p countdowns. The guides stay out of the saved image. |
| Timer | Off, 3 or 10 seconds, with a cancel action | Both 3-second runs passed. The 10-second option has no recorded device result. |
| Exposure | Auto or compensation in one-third stops | v8p held −⅔ EV for the front burst and saved JPEG and DNG files after the first build missed the metering result. |
| Focus area | Tap to focus, double-tap to reset | On review6 the focus area moved and reset during video. The square shows the requested area even when focus fails. |
| Recording | Silent or microphone. 1080p30, plus 1080p60, 4K30, slow motion and time lapse on the rear camera | v10 saved every silent kind. Microphone clips were last recorded on v8o, rear only. |

The [launch app review](STOCK.md#cameras) found no manual ISO dial in Google Camera. The Linux test tools can set sensor gain directly. In one front-camera test, alternating analog and digital gain kept mean brightness between 66.3 and 66.9. The GTK exposure slider controls a different setting.

### How a photo is made

On review6 with v8p, the rear camera took four 32.867 ms exposures at ISO 491. The front took four 33.201 ms exposures at ISO 615. Linux combined the raw data into a JPEG and saved **one original frame** as the DNG. Open the DNG and you’re looking at the chosen exposure before the merge.

| Step | What ran | What still needs a comparison |
| --- | --- | --- |
| Metering | The app waits for exposure data from the same frame. This fixed a front capture that received 145 pairs but never got a usable exposure result in time. | Exposure settling at startup and after sudden lighting changes. |
| Shutter and buffering | The host library keeps a ring of timestamped frames. The phone test collected a burst after metering. | Zero shutter lag requires a usable frame from before the press. No shutter-to-capture time measured. |
| Frame selection | In the v8p test, the rear DNG used the second of four frames and the front DNG used the fourth. | Gyroscope-assisted rejection of blur in real hand movement. |
| Alignment | The processor estimates motion on successively finer image tiles. It shifts raw samples in even pixel steps to preserve the Bayer pattern. | Rotation, parallax and non-rigid movement such as a moving face. |
| Merge and denoise | The software combines overlapping tiles in the frequency domain and suppresses noise. v8o merged four 30 ms front exposures at ISO 615. | A measured noise and detail comparison with a single exposure and stock HDR+. |
| Color and detail | The software finish includes demosaicing, white balance, lens shading, a color matrix, luma and chroma denoising, dehazing and sharpening. | A color chart, a flat field and fine textures in matched light. |
| Local tone | v8n used the metering grid to blend brightness at several scales and produced a full-size rear JPEG. | Highlight clipping and shadow detail in the same backlit scene. This step runs in software. |
| File output | The Qualcomm JPEG encoder compressed both photos. DNG readers checked the raw layout, white balance, orientation, ISO and exposure. | The v8o front DNG matched all six noise coefficients at one ISO. Other sensitivities need live captures. |

### Hardware processing

Preview and still capture take different paths. The preview tests passed frames through Qualcomm’s image front end (IFE) and image processing engine (IPE). The full-size JPEG starts from raw sensor data. In particular, the front still path bypassed the IPE on the full-width side stream.

| Block or operation | Support&nbsp;on&nbsp;Linux | Evidence and limit |
| --- | --- | --- |
| Sensor control bus (CCI) | ![Fault] | Rear preview restart timed out on v8m and recovered. Three similar timeouts in twelve boot records describe startup, a different test. |
| CSI-2 receiver and decoder (CSIPHY, CSID) | ![Working] | Both sensors delivered full-resolution bursts. Earlier receiver tests also exercised repeated starts. |
| Raw DMA and processed output (RDI, PIX) | ![Working] | The v8p capture used paired raw and processed streams. Simultaneous capture from both cameras is unverified. |
| Black level subtraction | ![Worked earlier] | On isp57, mean dark output stayed below 1.5 on a 0–255 scale for both sensors at 1× and 8× gain. |
| Linearization and Bayer channel gains | ![Partial] | The ISP has per-sensor settings. Rear gain changes reached the hardware. No full response curve measured. |
| Bad pixel and bad column correction | ![Unverified] | Parameters exist. No controlled count of defects before and after correction. |
| Adaptive Bayer filtering (ABF) | ![Unverified] | No isolated noise/detail result for either sensor. Front filter behavior remains uncertain. |
| Demosaic and gamma | ![Partial] | The front end produced color images. The low-light curve and edge artifacts haven’t been checked against Android. |
| Lens shading and color correction | ![Partial] | isp57 added the missing rear 2016 × 1512 shading table. No matched corner brightness or chart measurement. |
| Exposure and white balance statistics | ![Partial] | On integ5c, 312 of 320 white balance grid cases were within 0.01% of the reference. All 320 matched later on a host. Manual white balance corrections have host tests only. |
| Contrast and phase statistics (BF, PDAF) | ![Worked earlier] | One v8g run returned 150 contrast and 149 confident phase measurements. The smaller v8n tap region lost phase data. |
| Global tone mapping (GTM) | ![Partial] | Both previews ran with automatic tone curves on v8e. Host tests matched 1,300 calculations. Live switching between distinct curves still needs proof. |
| Image control processor (ICP) and IPE | ![Working] | Both preview and recording streams used the IPE on 7.4. Earlier v8e tests returned 40 of 40 frames per sensor. |
| Adaptive noise reduction (ANR) | ![Worked earlier] | v8f stepped through three rear gain settings in both directions. All 60 frames completed. An earlier build lost fine detail in the test below. |
| Adaptive spatial filter (ASF) | ![Trial only] | A separate 2016 × 1512 run completed 300 frames at 30.33 fps with sharpening enabled. It amplified noise as well as edges. |
| Hardware local tone mapping (LTM) | ![Fault] | All three disabled-module comparisons changed pixels unexpectedly. Output returned to baseline afterward. The software JPEG result above uses a different path. |
| Temporal filtering and multi-pass processing | ![Offline only] | A reduced-frame buffer helper ran on a host. No live sequence with valid current and previous frames through every pass. |
| Bayer processing segment (BPS) | ![Offline only] | No sensor frame submitted to this block. The software raw merge works independently. |
| Crop and resize | ![Partial] | Sensor-specific crops ran on both cameras. Edge placement after resizing hasn’t been measured. |
| Face detection accelerator | ![Partial] | v8f received one report per frame. None contained a face. |
| Color transforms (CST, CC, GLUT, CV) | ![Trial only] | integ4 converted YUV to RGB, applied a color matrix and gamma curve, then converted back to YUV. The converter processed 100 frames at 2016 × 1512. |
| Chroma resampling | ![Partial] | Small differences in dark regions grew after gamma correction. Across the complete color path, 4.7% of luma samples in one dark full-size image differed from the reference by more than one code value. |
| Distortion and motion compensation (ICA) | ![Unverified] | No paired geometry test with the warp enabled and bypassed. |
| Camera command and buffer handling | ![Partial] | Paired buffers reached the app. No sustained bandwidth, command recovery or long-session buffer lifetime result. |
| Vision processor (CVP) downscaling | ![Fault] | December trials hung the phone and required a power-button restart. Video recording uses another block. |
| JPEG encoder | ![Working] | v8p used the hardware encoder for both sensors. The earlier integ4 round-trip test also exercised hardware decoding. |
| Venus video encoder | ![Working] | H.264 recording worked with audio on the rear camera. No camera-to-HEVC result. |

#### How much detail survives?

On 16 December, enabling hardware sharpening raised measured edge contrast by **82%** and noise in flat areas by **85%**. The next day, a separate noise reduction test cut noise by about **60%** but also reduced the average brightness gradient in textured areas by **77%**. Both experiments used the rear camera at 2016 × 1512.

These are comparisons with each filter switched off on Linux. We still need the same scene from Android to tell whether the latest settings preserve as much fine detail.

### Video and sound

On review6 with v8o, all four 1080p clips decoded. The microphone clip had 95 video frames and 148 AAC packets. FFmpeg warned about a duplicate timestamp in its test output, but the original video packet timestamps increased throughout all four clips.

The earlier v8k rear clip on 7.2.8 lasted **3.262 seconds**. It had 97 H.264 frames and 154 packets of 48 kHz mono AAC audio. Audio began 48 ms before the picture and ended 29 ms before it. That’s enough to verify both tracks, too short to judge drift or lip sync.

On v8m, changing exposure from −1 EV to +1 EV and back to Auto moved mean brightness from 78 to 163 to 102. The transition was visible in the recording. On v8n a tap moved the lens during a 1080p clip. Continuous focus on a moving subject is still untested.

In a much darker scene on v8p, the same video settings produced mean brightness values of 3.50, 12.36 and 10.87. The clip failed the bright-scene check. +1 EV and Auto hit the same exposure target. The separate front still test passed at −⅔ EV.

On 21 December the rear camera faced the desk during the torch-lit video. Reflected light let v8p pass the brightness threshold. After Auto settled, mean brightness measured **159 on Auto, 104 at −1 EV and 217 at +1 EV**. The camera reported focus, but the lens faced the desktop. The brightest pixels reached 255 at +1 EV.

With the phone flipped over, v8p saved two 4032 × 3024 JPEG and DNG pairs under continuous torch light. Both JPEGs showed a wooden board with a bright reflection near the center. Autofocus failed on the first shot and again with the focus area on the board’s edge. Neither photo resolved the grain clearly.

On 21 December **v8q** became the default camera build on review6. It limits the lens scan to the measured travel range and checks a wider area for sharp edges in 12 MP stills. After reboot, automatic focus and a selected focus area both resolved the grain under the torch. Each took about four seconds. Across 79 lines of the JPEG, the median width of the transition from wood to background fell from 80 to 10 pixels on Auto and from 50 to 10 pixels with the edge selected. This comparison covers one stationary subject.

A backlit moving subject would let us compare blown highlights, ghosting and missed focus in one scene. [More stock comparisons](STOCK.md#cameras)

## Earlier 7.4 RAM trials

On 21 December, `7.4.0-sm7150-sunfish-review6` booted from a 96 MiB disk in RAM, woke after a 20-second RTC sleep and restored USB and Wi-Fi access. The rear camera bus timed out during startup and the ten early display faults recurred. The first return to 7.2.8 failed to start the sensor proxy. After a second normal boot all twelve saved slot, EFI and configuration hashes matched.

In an earlier trial the phone booted `7.4.0-rc7-sm7150-sunfish-review4` with BengalOS 0.26.1210.2. SSH worked over USB and Wi-Fi, including after one 20-second suspend-to-idle test. Wi-Fi SSH took a second attempt after wake. The modem and both DSPs started. The rear camera driver retried its first sensor ID read and then attached. Older kernels also logged this retry. That trial did not cover camera capture or calls.

U-Boot loaded the boot manager and kernel from a temporary EFI disk. The matching modules and two module loading rules were staged on the phone and removed or restored after the trial. Both Android boot slots and the default EFI entry matched their pre-test hashes after reboot.

## Installation and recovery

The default entry boots `7.4.0-sm7150-sunfish-review6` with updated camera, video and DSP modules. Keep `7.2.8-sm7150-sunfish-integ5h` as the fallback. The older integ5g entry is no longer on the EFI partition. Use the systemd-boot entry with its BengalOS options. Do not boot the bare EFI file. The kernel, module extensions and userspace must match. The links below cover only parts of that setup.

Only 18 MiB remained free on the test phone’s EFI partition. Check free space and preserve a verified fallback before any update. The public image, source manifest, checksums and firmware list are incomplete. The partition layout and rollback procedure still need testing. Keep a working boot entry and device-specific backups. Do not flash the raw U-Boot output or combine older distribution instructions with this development build.

## Source and upstream work

| Component | Available material |
| --- | --- |
| U-Boot | [Pixel 4a review candidate](https://github.com/miromraz/u-boot/tree/6998f4795a352eead79f8a4fb26a91be6e37363b) and [cross-build instructions](https://github.com/miromraz/mobile-linux/blob/main/verification/README.md#qualcomm) |
| Linux | Installed kernel: [exact source snapshot](https://github.com/miromraz/linux/tree/sunfish/kernel-7.4-review6) and [its history on 7.4-rc7](https://github.com/miromraz/linux/tree/sunfish/kernel-7.4-rc7). The snapshot leaves out documentation, configs and packaging, and a few code files differ. Camera drivers of build v19: [camera-20261223](https://github.com/miromraz/linux/tree/sunfish/camera-20261223). Older: [integration base](https://github.com/miromraz/linux/tree/56319b1e6c12cecd49de033852b0e0f15fccb1f3) and [six microphone changes](https://github.com/miromraz/linux/tree/9c553ca1bce34972a19b331c616c7393a3c0204b). The two older parts together have not been built or booted. |
| Distribution | [Earlier Mobian port](https://github.com/miromraz/mobian-pixel4a-port) for historical context. The current BengalOS recipe is still under publication review. |

The working boot chain starts with Google’s bootloader, then U-Boot and systemd-boot. The public U-Boot candidate linked above predates the USB clock fix. On this handset, starting an earlier build from Fastboot masked a USB console failure that appeared when the same build was installed.

## Credits and related ports

This port builds on work by the Linux, U-Boot, Qualcomm mainlining, BengalOS, Debian, Phosh and Mesa communities. Development includes AI-assisted integration. Individual source histories carry contributor attribution.

See [Mobile Linux](https://github.com/miromraz/mobile-linux) for related devices and shared development work.

[Working]: assets/status/working.svg
[Partial]: assets/status/partial.svg
[Worked earlier]: assets/status/worked-earlier.svg
[Trial only]: assets/status/trial-only.svg
[Fault]: assets/status/fault.svg
[Offline only]: assets/status/offline-only.svg
[Unverified]: assets/status/unverified.svg
