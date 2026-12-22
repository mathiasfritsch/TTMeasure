# Research: live 240 fps capture on iPhone 13 (AVFoundation)

Answers issue #3: what can a custom AVFoundation app on iPhone 13 deliver for live 240 fps capture?

**Source trust levels used below**
- **[Apple doc]**: Apple developer documentation (developer.apple.com, fetched December 2026).
- **[Apple header]**: doc comments in the iOS 18.0 SDK `AVFoundation.framework` headers (Apple-written; read from the public mirror `xybp888/iOS-SDKs`).
- **[Apple DTS]**: answer by an Apple DTS engineer on the Apple Developer Forums.
- **[Apple spec]**: Apple's iPhone 13 tech specs page.
- **[Community]**: not from Apple. Used only where Apple says nothing, and labelled.
- **UNVERIFIED**: could not be confirmed from any source; needs a measurement on the phone.

## Short answer

- iPhone 13 records **1080p at 240 fps** [Apple spec]. A custom app gets it by picking a device format whose `videoSupportedFrameRateRanges` reaches 240 and setting `activeFormat` plus `activeVideoMin/MaxFrameDuration` to 1/240 s. A session preset cannot do it [Apple doc].
- **Exposure, ISO, focus and white balance can all be fixed manually** while running at 240 fps (`setExposureModeCustom`, `setFocusModeLocked(lensPosition:)`, `setWhiteBalanceModeLocked(with:)`) [Apple doc, Apple header]. In custom mode the exposure can be shorter than the frame time [Apple header].
- The **exact iPhone 13 limits** (shortest exposure, ISO range, binning, field of view of the 240 fps formats) are **not published by Apple**. They are per-format properties that the app must read on the device. Older iPhones' 240 fps 1080p formats are **binned** with a shortest exposure around **1/22 000 s** and a max ISO around **960** [Apple forums, user post], so 1/2000 to 1/4000 s is very likely available. UNVERIFIED for iPhone 13.
- **Delay from exposure to `captureOutput`**: Apple publishes no number. It can be measured on the phone by comparing each buffer's presentation timestamp with the session clock at delivery time. UNVERIFIED.
- **Per-frame budget**: one frame every **4.17 ms**. Work in the delegate must stay below that on average, or frames are dropped (reported via `captureOutput(_:didDrop:from:)`). Holding on to sample buffers also causes drops [Apple doc].
- **Build**: one Info.plist key is required for the camera (`NSCameraUsageDescription`). With the RallyReactor XcodeGen template it is a single build setting, `INFOPLIST_KEY_NSCameraUsageDescription` [Apple doc]. Add `NSLocalNetworkUsageDescription` for UDP to the ESP32, or `NSBluetoothAlwaysUsageDescription` for BLE [Apple doc].

## 1. Which formats support 240 fps

**Facts**
- iPhone 13 (main camera): "Slo-mo video support for 1080p at 120 fps or 240 fps". The front TrueDepth camera only does 1080p at 120 fps [Apple spec](https://support.apple.com/en-us/111872).
- "On iOS devices, some specialized options (such as high frame rate) require directly setting a capture format on an AVCaptureDevice instance." Setting `activeFormat` switches the session preset to `inputPriority`, and the session then no longer configures the format automatically [Apple doc: Formats](https://developer.apple.com/documentation/avfoundation/capture-device-formats).
- Set `activeFormat`, `activeVideoMinFrameDuration` and `activeVideoMaxFrameDuration` together, between `beginConfiguration()`/`commitConfiguration()` and inside `lockForConfiguration()` [Apple doc: activeFormat](https://developer.apple.com/documentation/avfoundation/avcapturedevice/activeformat). Setting a frame duration that is not in the format's `videoSupportedFrameRateRanges` raises an exception [Apple doc: activeVideoMinFrameDuration](https://developer.apple.com/documentation/avfoundation/avcapturedevice/activevideominframeduration).
- Each `AVCaptureDevice.Format` reports `isVideoBinned`. "Binning is a pixel-combining process which can result in greater low light sensitivity at the cost of reduced resolution" [Apple doc: isVideoBinned](https://developer.apple.com/documentation/avfoundation/avcapturedevice/format/isvideobinned). It also reports `videoFieldOfView` (horizontal, degrees) [Apple doc](https://developer.apple.com/documentation/avfoundation/avcapturedevice/format/videofieldofview).
- An Apple DTS engineer gave this recipe for 1080p 240 fps on the back wide camera: do not use a session preset; set `automaticallyConfiguresCaptureDeviceForWideColor = false`; search `device.formats` for a format with `maxFrameRate == 240` and 1920x1080; set `activeFormat` and `activeVideoMinFrameDuration = CMTime(value: 1, timescale: 240)`; add an `AVCaptureVideoDataOutput` [Apple DTS, forum thread 681431](https://developer.apple.com/forums/thread/681431).

**Reference data from older iPhones (not iPhone 13)**
- iPhone XS back wide camera, printed by a user in the same thread: `'420f' 1920x1080, { 1-240 fps}, fov:69.654, binned, supports vis, ... ISO:24.0-960.0, SS:0.000045-1.000000` [user post in Apple forum thread 681431](https://developer.apple.com/forums/thread/681431). So on that phone the 240 fps 1080p format is **binned**, ISO 24-960, shortest exposure 45 µs (about 1/22 000 s), horizontal FOV about 70°.

**Not verified for iPhone 13**
- The list of 240 fps formats (1920x1080 only, or also 1280x720), whether they are binned, their FOV, and their pixel formats. UNVERIFIED. Apple's device compatibility reference stopped before iPhone 13, and I found no published format dump for iPhone 13 (model `iPhone14,5`).
- **How to settle it**: a tiny probe app (same XcodeGen template) that prints `device.formats` for `builtInWideAngleCamera`. The `description` of each format already contains resolution, fps range, FOV, binned, ISO range and exposure range (format of the XS line above). This is a 30-line app and should be the first thing built.

## 2. Shortest exposure and ISO limits in custom mode

**Facts**
- Limits are per format: `minExposureDuration`, `maxExposureDuration`, `minISO`, `maxISO` on `AVCaptureDevice.Format` [Apple doc: minExposureDuration](https://developer.apple.com/documentation/avfoundation/avcapturedevice/format/minexposureduration), [maxISO](https://developer.apple.com/documentation/avfoundation/avcapturedevice/format/maxiso). Values outside them raise an exception in `setExposureModeCustom(duration:iso:completionHandler:)` [Apple doc](https://developer.apple.com/documentation/avfoundation/avcapturedevice/setexposuremodecustom(duration:iso:completionhandler:)).
- Exposure and frame rate in custom mode [Apple header, `activeVideoMinFrameDuration` / `activeVideoMaxFrameDuration`]:
  - "When exposureMode is AVCaptureExposureModeCustom, setting the activeVideoMinFrameDuration affects max frame rate, but not exposureDuration. You may use setExposureModeCustomWithDuration:ISO:completionHandler: to set a shorter exposureDuration than your activeVideoMinFrameDuration, if desired."
  - "If you call setExposureModeCustomWithDuration:ISO:completionHandler: with an exposureDuration longer than the current activeVideoMaxFrameDuration, the activeVideoMaxFrameDuration will be lengthened to accommodate the longer exposure time." So an exposure longer than 1/240 s silently lowers the frame rate. Keep exposure at or below 1/240 s.
- The completion handler gets a `syncTime`: "a timestamp which matches that of the first buffer to which all settings have been applied". It is on the device clock and must be converted before comparing with video data output timestamps [Apple header, `setExposureModeCustomWithDuration:ISO:completionHandler:`].
- Only relevant if a photo output is added: photo capture can override custom exposure unless `photoQualityPrioritization = .speed` [Apple doc](https://developer.apple.com/documentation/avfoundation/avcapturedevice/setexposuremodecustom(duration:iso:completionhandler:)). The plan uses no photo output.
- `isAutoVideoFrameRateEnabled` lowers the frame rate in low light; it is off by default and changing the active format resets it to off [Apple doc](https://developer.apple.com/documentation/avfoundation/avcapturedevice/isautovideoframerateenabled).
- `automaticallyAdjustsVideoHDREnabled` defaults to `true` and may switch video HDR on if it fits the format [Apple doc](https://developer.apple.com/documentation/avfoundation/avcapturedevice/automaticallyadjustsvideohdrenabled). Set it to `false` and `isVideoHDREnabled = false` for a fixed, predictable image.

**Not verified for iPhone 13**
- The actual numbers for the 240 fps format(s): shortest exposure and ISO range. UNVERIFIED. The XS reference (45 µs, ISO 24-960) suggests 1/2000-1/4000 s (250-500 µs) is well within range, but the max ISO of a binned 240 fps format may be low, so the light level decides image noise.
- A search result pointed to a forum thread (674180) where a developer reported that the minimum exposure seemed tied to 1/240 s in a 240 fps format. I could not open the thread (rate limited) and the Apple header above contradicts it for custom mode. UNVERIFIED; the probe app settles it by reading back `device.exposureDuration` after setting 1/4000 s.

**What the numbers mean for this project** (simple arithmetic, not from a source)
- Ball at 15 m/s with 1/4000 s exposure: moves 3.75 mm during exposure, about 7 px at 75 px per 40 mm ball. At 1/2000 s: 7.5 mm, about 14 px.
- Ball surface at 150 rev/s topspin moves about 18.8 m/s relative to the ball centre, so dots smear about 4.7 mm at 1/4000 s. Shorter exposure (1/8000 s or less, if the format allows it) needs more light but makes dots sharper.

## 3. Locking focus and white balance

**Facts**
- Focus: `setFocusModeLocked(lensPosition:completionHandler:)` "Locks the lens position at the specified value, and sets the focus mode to a locked state" [Apple doc](https://developer.apple.com/documentation/avfoundation/avcapturedevice/setfocusmodelocked(lensposition:completionhandler:)). Lens position is 0.0 (closest focus) to 1.0 (furthest, not infinity), and "does not correspond to an exact physical distance, nor does it represent a consistent focus distance from device to device" [Apple header, `lensPosition`]. Check `isLockingFocusWithCustomLensPositionSupported` first; if false, only `currentLensPosition` can be locked [Apple doc](https://developer.apple.com/documentation/avfoundation/avcapturedevice/islockingfocuswithcustomlenspositionsupported).
- White balance: `setWhiteBalanceModeLocked(with:completionHandler:)` with gains between 1.0 and `maxWhiteBalanceGain` [Apple doc](https://developer.apple.com/documentation/avfoundation/avcapturedevice/setwhitebalancemodelocked(with:completionhandler:)). Check `isLockingWhiteBalanceWithCustomDeviceGainsSupported`; if false, only the current gains can be locked [Apple doc](https://developer.apple.com/documentation/avfoundation/avcapturedevice/islockingwhitebalancewithcustomdevicegainssupported).
- Both completion handlers return the `syncTime` of the first buffer with the new setting [Apple header].
- Practical approach: run auto focus and auto white balance once under the floodlights, then lock with `currentLensPosition` / current gains, and store the values for the next session.

**Also turn off** (all documented as adding latency or changing the image)
- Video stabilization: off by default; "Video stabilization introduces additional latency into the video capture pipeline" [Apple doc: preferredVideoStabilizationMode](https://developer.apple.com/documentation/avfoundation/avcaptureconnection/preferredvideostabilizationmode). Keep it `.off`.
- Geometric distortion correction: on by default where supported [Apple doc](https://developer.apple.com/documentation/avfoundation/avcapturedevice/isgeometricdistortioncorrectionenabled). Either keep it on and calibrate with it on, or switch it off and calibrate the raw lens. Decide once, before the checkerboard calibration in Phase 3.
- Keep `videoZoomFactor` at 1.0 (zoom crops and may upscale) [Apple doc](https://developer.apple.com/documentation/avfoundation/avcapturedevice/videozoomfactor).

## 4. Delay from exposure to `captureOutput`

**Facts**
- Apple publishes **no latency figure** for `AVCaptureVideoDataOutput`.
- Every output buffer timestamp is on `AVCaptureSession.synchronizationClock` [Apple doc](https://developer.apple.com/documentation/avfoundation/avcapturesession/synchronizationclock). So the age of a frame at delivery can be measured inside the delegate: `CMClockGetTime(session.synchronizationClock) - sampleBuffer.presentationTimeStamp`.
- Things Apple documents as adding delay: video stabilization (above), and cinematic stabilization modes "much more latency" [Apple header, `AVCaptureVideoStabilizationMode`].
- BGRA output forces a conversion of every frame; Apple recommends native bi-planar YCbCr (`420v`/`420f`), and the lossy compressed variants where the app's consumer accepts them. BGRA uses about 2.6x more memory than `420v` [Apple TN3121](https://developer.apple.com/documentation/technotes/tn3121-selecting-a-pixel-format-for-an-avcapturevideodataoutput). For a CPU ball detector, request uncompressed `420f` and work on the Y (luma) plane only.

**Not verified**
- Which moment the presentation timestamp marks (start of exposure, end, or start of sensor readout). Apple does not say. UNVERIFIED.
- The real delay on iPhone 13 at 240 fps. UNVERIFIED. [Community] A forum user saw a frame age of up to about 1 s with `cinematicExtended` stabilization on an iPhone 15 Pro ([forum thread 742022](https://developer.apple.com/forums/thread/742022)), which only shows that stabilization must stay off. No clean measurement without stabilization was found.
- Sensor rolling-shutter readout time. Apple does not publish it. It matters because a fast ball is slightly skewed within one frame. UNVERIFIED.
- **How to settle it**: (1) log the in-app frame age as above; (2) for the full chain, film an LED driven by the ESP32 and log the time from LED-on to the frame where the app detects it, which also covers the "glass" part that the timestamp cannot show.

## 5. How much per-frame processing fits at 240 fps

**Facts**
- Budget: 1/240 s = **4.17 ms** between frames.
- If the delegate queue is still busy when a new frame arrives, frames are dropped; `alwaysDiscardsLateVideoFrames` defaults to `true` [Apple doc](https://developer.apple.com/documentation/avfoundation/avcapturevideodataoutput/alwaysdiscardslatevideoframes), [setSampleBufferDelegate](https://developer.apple.com/documentation/avfoundation/avcapturevideodataoutput/setsamplebufferdelegate(_:queue:)).
- Every dropped frame is reported to `captureOutput(_:didDrop:from:)` with a reason: `FrameWasLate` (processing too slow), `OutOfBuffers` (app holds buffers too long) or `Discontinuity` [Apple doc](https://developer.apple.com/documentation/avfoundation/avcapturevideodataoutputsamplebufferdelegate/captureoutput(_:diddrop:from:)). Counting these gives a direct drop-rate measurement.
- Sample buffers come from a shared pool: "If multiple sample buffers reference such pools of memory for too long, inputs will no longer be able to copy new samples into memory and those samples will be dropped." Copy what you need (for example a 60x60 crop) and release the buffer [Apple doc](https://developer.apple.com/documentation/avfoundation/avcapturevideodataoutputsamplebufferdelegate/captureoutput(_:didoutput:from:)).
- Work may move to another queue, but then the app must keep memory bounded itself [Apple doc: setSampleBufferDelegate].
- `AVCaptureVideoDataOutput` may deliver smaller "preview-sized" buffers when `automaticallyConfiguresOutputBufferDimensions` is `true` (the default) [Apple doc](https://developer.apple.com/documentation/avfoundation/avcapturevideodataoutput/automaticallyconfiguresoutputbufferdimensions). Check the delivered width/height; set it to `false` to be sure of full 1920x1080.
- Heat and power: under high "system pressure" the capture system may reduce quality or shut down. Observe `device.systemPressureState` and react, for example by lowering frame rate [Apple doc](https://developer.apple.com/documentation/avfoundation/avcapturedevice/systempressurestate-swift.class).

**Not verified**
- How many milliseconds a given detector takes on the A15. UNVERIFIED; must be timed. Rough guide (arithmetic only): a full 1920x1080 luma plane is about 2 MB per frame, about 500 MB/s at 240 fps. Background subtraction restricted to the flight corridor (a horizontal band) and on a downsampled image, then full-resolution crops only around the ball, is the kind of work that should fit in 4 ms. Running a neural net (spindoe dot detector) on every frame in the callback probably does not; do that on collected crops after the shot, or on the server as planned.
- The buffer pool size (how many frames may be held at once). Apple does not document it. UNVERIFIED.

## 6. Info.plist keys and settings for XcodeGen on GitHub Actions

The RallyReactor template (`C:\projects\RallyReactor\project.yml`) uses `GENERATE_INFOPLIST_FILE: YES` with `INFOPLIST_KEY_*` build settings, and the workflow builds unsigned with `xcodebuild ... CODE_SIGNING_ALLOWED=NO` and zips `Payload/` into an IPA. The template has no camera code yet.

**Required / useful keys** (each `INFOPLIST_KEY_*` setting is documented in the [Xcode build settings reference](https://developer.apple.com/documentation/xcode/build-settings-reference))
| Build setting | Why | Source |
|---|---|---|
| `INFOPLIST_KEY_NSCameraUsageDescription` | Required. Without the key the system terminates the app when it asks for camera access. | [Apple doc](https://developer.apple.com/documentation/avfoundation/requesting-authorization-to-capture-and-save-media) |
| `INFOPLIST_KEY_NSLocalNetworkUsageDescription` | Needed for UDP to the ESP32 or an HTTP server on the LAN. | [Apple doc](https://developer.apple.com/documentation/bundleresources/information-property-list/nslocalnetworkusagedescription) |
| `INFOPLIST_KEY_NSBluetoothAlwaysUsageDescription` | Only if BLE is used for the ESP32. | [Apple doc](https://developer.apple.com/documentation/bundleresources/information-property-list/nsbluetoothalwaysusagedescription) |
| `INFOPLIST_KEY_UISupportedInterfaceOrientations_iPhone` | Fix one orientation so the image axes never change during a session. | build settings reference |
| `INFOPLIST_KEY_UIStatusBarHidden` | Optional, full-screen preview. | build settings reference |

No microphone key is needed if no audio input is added. No photo library key is needed unless recordings are saved to Photos [Apple doc: requesting authorization].

Example addition to `project.yml` (under `targets.<App>.settings.base`):
```yaml
INFOPLIST_KEY_NSCameraUsageDescription: "Films the ball at 240 fps to measure speed, angle and spin."
INFOPLIST_KEY_NSLocalNetworkUsageDescription: "Sends board angles to the return board on the local network."
INFOPLIST_KEY_UISupportedInterfaceOrientations_iPhone: UIInterfaceOrientationLandscapeRight
```

**Other runtime facts**
- The camera does not run in the background; the session is interrupted and resumes in the foreground [Apple doc](https://developer.apple.com/documentation/avfoundation/avcapturesession/interruptionreason/videodevicenotavailableinbackground). Keep the app in front and the screen on (`UIApplication.shared.isIdleTimerDisabled = true`).
- Not verified: whether the network permission prompt appears correctly in a sideloaded unsigned-then-Sideloadly-signed build. Expected to behave like any development build. UNVERIFIED.

## Open questions (need a probe app on the phone)

1. iPhone 13 240 fps format list: resolutions, binned, FOV, pixel formats, min exposure, ISO range.
2. Does `setExposureModeCustom` with 1/4000 s (or shorter) stick at 240 fps? (Read back `exposureDuration`.)
3. Frame age at delivery (`synchronizationClock` now minus PTS), with stabilization off.
4. Drop rate under a realistic detector load (count `didDrop` reasons).
5. Rolling-shutter skew of a fast ball (visible as a slanted ball edge or via a fast LED pattern).

A single probe app built with the RallyReactor template can answer 1-4 in one session; it is a natural first step of Phase 1 ("minimal AVFoundation test app").
