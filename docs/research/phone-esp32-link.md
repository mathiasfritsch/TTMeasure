# Research: Which phone-to-ESP32 link has the lowest latency?

Resolves issue #6. Question: which link from the iPhone 13 app to the ESP32 that drives the return-board servo gives the lowest and most predictable one-way latency (budget about 10-30 ms, see PROJECT_CONTEXT.md "Time Budget")? Constraint: the app is sideloaded with a **free Apple ID**, so no entitlement that needs a paid account or Apple approval.

Legend: **[doc]** = stated by a primary source (linked). **[derived]** = follows from the documented mechanism by simple arithmetic. **[unverified]** = estimate or community report; measure it in Phase 4.

## Answer

| Link | Typical one-way | Worst case | Free Apple ID | Verdict |
|---|---|---|---|---|
| **Wi-Fi UDP unicast, ESP32 power save off** | ~2-5 ms **[unverified]** | ~10-30 ms with retries on a busy 2.4 GHz channel **[unverified]**; ~100-300 ms if ESP32 power save is left on (the default) **[doc/derived]** | Yes, no entitlement | **Lowest latency.** First choice. |
| **BLE, write without response, 15 ms interval** | ~8-15 ms **[derived]** | ~30-45 ms (interval scaled to 30 ms by iOS, or 1-2 retransmissions) **[derived]** | Yes, no entitlement | Fits the budget, bounded by the connection interval. Fallback. |
| USB / Lightning serial | - | - | **No** (needs MFi accessory) | Not usable. |
| Audio tones via Lightning-to-3.5 mm adapter | ~5-15 ms **[unverified]** | unknown | Yes | Possible hack, not worth it. |

**Recommendation:** send the tilt angle as a single small **UDP unicast** datagram over Wi-Fi to the ESP32 with **ESP32 Wi-Fi power save disabled** (`esp_wifi_set_ps(WIFI_PS_NONE)` / Arduino `WiFi.setSleep(false)`). Use a fixed IP for the ESP32 (no Bonjour, no broadcast). Keep a BLE path as a fallback; both meet the budget, but UDP has a lower floor. Do not enable Wi-Fi and BLE on the ESP32 at the same time (radio is time-shared). Confirm with a round-trip echo test in Phase 4.

## 1. BLE (Core Bluetooth, write without response)

### iOS connection interval limits
Apple QA1931 (requirements from the Accessory Design Guidelines) **[doc]**:
- Interval Min ≥ 15 ms (multiples of 15 ms)
- Interval Min + 15 ms ≤ Interval Max (Interval Max == 15 ms is allowed)
- Interval Max × (Slave Latency + 1) ≤ 2 s; Slave Latency ≤ 30; 2 s ≤ supervision timeout ≤ 6 s
- "If an accessory requests Interval Min == Interval Max == 15 ms, some Apple devices will scale the interval to 30 ms to balance power and performance constraints."
- 11.25 ms may be accepted only if BLE HID is one of the accessory's connected services.

Source: https://developer.apple.com/library/archive/qa/qa1931/_index.html

The iPhone (central) decides the final parameters; the ESP32 can only request them, and the app cannot read the applied interval **[doc: Apple forum DTS replies; ZHAW measurement paper]**. A request of 7.5 ms is ignored by iOS **[unverified: developer reports]**.
- https://developer.apple.com/forums/thread/806188
- https://srv-clst-301-data66.zhaw.ch/bitstream/11475/6272/1/207706.pdf

### Write without response
`writeValue(_:for:type:)` with `.withoutResponse`: "Core Bluetooth attempts to write the value but doesn't guarantee success. If the write doesn't succeed in this case, you aren't notified" **[doc]**. No ATT round trip, so the packet goes out in the next connection event. Check `canSendWriteWithoutResponse` before writing (only matters for bursts; one 1-4 byte angle per shot never fills the queue).
Source: https://developer.apple.com/documentation/corebluetooth/cbperipheral/writevalue(_:for:type:)

### Latency **[derived]**
A write waits for the next connection event: uniform 0..CI, plus a few ms of stack and ESP32 processing.
- CI = 15 ms: average ~8-10 ms, max ~15-18 ms.
- CI scaled to 30 ms (see QA1931 note): average ~15-18 ms, max ~30-33 ms.
- Each link-layer retransmission (interference, Wi-Fi coexistence on the phone) adds one CI: worst case ~45 ms or more.
- Keep **Slave Latency = 0** so the ESP32 listens on every event (slave latency lets the peripheral skip events).

A developer report (Apple forum, iOS 18.6, 30 ms interval) confirms that sending faster does not lower latency below the interval **[unverified]**: https://developer.apple.com/forums/thread/806188

### ESP32 side
Request min 15 ms / max 15 ms (or max 30 ms to avoid renegotiation drops; one forum report saw disconnects on iOS 16 with 15/15 that a 30 ms max fixed **[unverified]**), latency 0, timeout 2-6 s. In units of 1.25 ms: 15 ms = 12, 30 ms = 24. API: Bluedroid `esp_ble_gap_update_conn_params`, NimBLE `ble_gap_update_params`, Arduino-ESP32 `BLEServer::updateConnParams`. **[unverified: API names from memory; check the ESP-IDF version in use]**

### Pros / cons
- Pro: no network needed, no local network prompt, works anywhere, keeps the phone's Wi-Fi free for the spindoe server (Phase 6).
- Con: floor set by the 15 ms interval (and possibly 30 ms), can't be lowered without HID tricks.

## 2. Wi-Fi UDP

### iOS local network privacy (TN3179) **[doc]**
- "Sending a UDP unicast" and "Connecting a UDP socket" to a local network address **require local network access** (user prompt on first use). Receiving an incoming UDP unicast does not.
- Add `NSLocalNetworkUsageDescription` to Info.plist. `NSBonjourServices` only if you browse/register Bonjour services.
- Resolving a `.local` name (mDNS, e.g. `esp32.local`) also requires local network access.
- **Multicast and broadcast** (including 255.255.255.255) additionally need the `com.apple.developer.networking.multicast` entitlement on iOS. That is a managed capability Apple grants on request, so **not available with a free Apple ID** **[doc for entitlement; free-account part derived]**. UDP unicast does **not** need it. So: no broadcast discovery; use a fixed IP (DHCP reservation on the router, or the ESP32 SoftAP's 192.168.4.1).
- If the alert appears, the system "may deny the operation immediately, before the user has responded". Network framework (`NWConnection`) waits for connectivity; trigger the alert once at app start, not on the first shot.
- In the background with undetermined state, operations are denied silently. The app runs in the foreground anyway (camera).

Source: https://developer.apple.com/documentation/technotes/tn3179-understanding-local-network-privacy

### ESP32 power save (the big trap) **[doc]**
ESP-IDF "Wi-Fi Performance and Power Save":
- "The default Modem-sleep mode is WIFI_PS_MIN_MODEM." In this mode the station "wakes up every DTIM to receive beacon".
- With modem sleep enabled, "the delay in receiving Wi-Fi data may be the same as the DTIM cycle" (MIN) or the listen interval (MAX). With a typical 102.4 ms beacon and DTIM 1-3, that is **up to ~100-300 ms per command** **[derived]**, which alone blows the budget.
- `esp_wifi_set_ps(WIFI_PS_NONE)` disables modem sleep: more power, but received data arrives with the least delay. The ESP32 is mains-powered here, so power is irrelevant.
- ESP32 as AP (SoftAP) does not sleep itself; it buffers unicast for sleeping stations.

Source: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/wifi-driver/wifi-performance-and-power-save.html

Community measurements match: UDP echo round trips of 40-200 ms with default power save, fixed by disabling it **[unverified]**: https://esp32.com/viewtopic.php?p=47850, https://github.com/espressif/arduino-esp32/issues/1484. Another thread reports ~0.5 ms sendto-to-recvfrom on newer ESP32 chips **[unverified]**: https://esp32.com/viewtopic.php?p=143943

### Wi-Fi + BLE on the ESP32 at the same time **[doc]**
The radio is time-division multiplexed between Wi-Fi and BLE ("A coexistence period is divided into 3 time slices"), and in coexist mode "Wi-Fi will remain active only during Wi-Fi time slice", even with `WIFI_PS_NONE`. So enable only one of the two on the ESP32. Recent ESP-IDF versions refuse `WIFI_PS_NONE` when Bluetooth is enabled **[unverified]**.
Source: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/coexist.html

### Topology options
1. **ESP32 as station on the same router** as the phone (and the spindoe server in Phase 6). Two radio hops (phone → AP → ESP32). Works with the hybrid pipeline. Router quality and channel congestion add jitter.
2. **ESP32 as SoftAP**, phone joins it. One hop, no router, ESP32 does not sleep. But the phone is then off the home LAN, so the Phase 6 spindoe server would have to join the ESP32 AP too (ESP32 SoftAP allows up to 10 stations **[unverified]**). Best fit once processing is fully on-device (Phase 7).

### Phone side
- Only phone → ESP32 traffic is latency-critical. The iPhone wakes its radio to transmit, so phone-side Wi-Fi power save should add little to sending **[unverified]**. It does matter for receiving the echo in a round-trip test; take the ESP32-side timestamp or keep traffic flowing (e.g. a 20-50 ms heartbeat) during tests.
- Use `NWConnection` with `.udp` and send a tiny datagram (angle + shot sequence number). Optionally set `NWParameters.serviceClass = .interactiveVoice` to get the WMM voice queue **[unverified effect]**.
- Send the same datagram 2-3 times ~1 ms apart to cover a lost packet (UDP has no retransmission at app level; Wi-Fi link-layer retries still apply). The ESP32 ignores repeats by sequence number.

### Latency **[unverified until measured]**
- Power save off, quiet channel: ~1-5 ms one-way.
- Busy 2.4 GHz channel (many neighbours, Bluetooth on the phone): spikes of 10-30 ms from contention and retries.
- Power save on (default): up to one DTIM period, ~100-300 ms.

## 3. Wired options

- **USB / Lightning serial:** iPhone 13 has Lightning. Third-party serial accessories are only accessible through the External Accessory framework, which is for **MFi accessories**; "The manufacturer of an MFi accessory decides which third-party apps may communicate with their accessories" **[doc]**. A plain ESP32 USB-serial bridge is not MFi, so this is **not usable** (with or without a paid account). Source: https://developer.apple.com/documentation/externalaccessory
- **Audio jack:** iPhone 13 has no jack; Apple's Lightning-to-3.5 mm adapter works. The app could play a short tone or FSK burst encoding the angle, and the ESP32 decodes it on an ADC pin. No entitlement or permission needed for audio output, so it works with a free Apple ID. Output latency with a small `AVAudioSession` IO buffer is in the ~5-15 ms range **[unverified]**, plus decode time. Fragile (volume, other audio), no advantage over UDP. Not recommended.

## 4. What `project.yml` needs (XcodeGen)

No entitlements for either option. Info.plist keys:

```yaml
targets:
  TTMeasure:
    info:
      path: Sources/Info.plist
      properties:
        # Wi-Fi UDP to the ESP32 (TN3179)
        NSLocalNetworkUsageDescription: "Sends the board tilt angle to the return board on your local network."
        # Only if you use Bonjour/mDNS discovery instead of a fixed IP:
        # NSBonjourServices: ["_ttboard._udp"]
        # BLE option
        NSBluetoothAlwaysUsageDescription: "Sends the board tilt angle to the return board over Bluetooth."
        # Only if BLE must keep working in the background (not needed: camera app runs in foreground):
        # UIBackgroundModes: [bluetooth-central]
        # Camera (already needed for capture)
        NSCameraUsageDescription: "Measures the ball with the high-speed camera."
```

- `NSBluetoothAlwaysUsageDescription`: "This key is required if your app uses the device's Bluetooth interface." **[doc]** https://developer.apple.com/documentation/bundleresources/information-property-list/nsbluetoothalwaysusagedescription
- `UIBackgroundModes` is an Info.plist key, not an entitlement, so it would also work with a free Apple ID **[unverified for free provisioning]**.
- Avoid `com.apple.developer.networking.multicast` (broadcast/multicast): needs Apple approval, not available with a free Apple ID.

## 5. Not settled (measure in Phase 4)

- Real one-way latency and jitter of both links on the actual router, ESP32 board and iPhone 13. Method: phone sends angle + sequence number; ESP32 toggles a GPIO/LED on receipt; film the phone screen flash and the LED with the 240 fps camera, or echo back and halve the round trip (with ESP32 power save off and a heartbeat keeping the phone awake).
- Whether iOS on the iPhone 13 accepts 15 ms or scales to 30 ms for a 15/15 request.
- Effect of `NWParameters.serviceClass` on Wi-Fi latency.
- No peer-reviewed study measuring iPhone-to-ESP32 one-way latency was found; all latency figures above except the mechanism-derived bounds are estimates.
