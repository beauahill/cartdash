# Cart Dash execution plan

The brief is `README.md`. This file tracks the order of work, status, and decisions made along the way. Hardware unknowns are tracked in `docs/verify.md`. Ideas that are out of scope for now go in `docs/wishlist.md`.

## Decisions

| Date | Decision |
|---|---|
| 2026-11-05 | The BMS is managed with the JBD app, so its Bluetooth protocol is expected to be JBD. Still confirm the service UUIDs on the real BMS before relying on it. |
| 2026-11-05 | ACC sleep stays as the brief says: light sleep 60 s after ACC off. Reporting charge state to Home Assistant while parked moves to the wish list. |
| 2026-11-05 | The Kelly is on hand. The swap happens once the factory CAN captures are done and checked (see the gate in Track A). There is no fixed date. |
| 2026-11-05 | Factory CAN captures run on a Linux laptop with SocketCAN, so listen-only mode is enforced by the kernel driver. |
| 2026-11-05 | Raw CAN captures are committed under `captures/` as gzip files. The factory bus captures cannot be redone after the swap, so git is their backup. |
| 2026-11-05 | The USB protocol has one written spec (`docs/usb_protocol.md`), a JSON schema, and sample lines in `protocol/`. The tools, the firmware tests, and the app tests all check against the same samples. |
| 2026-11-05 | Course maps with front, center, and back yardage are a primary feature (Track G). It is app only: GPS from the head unit's receiver, course data from OpenStreetMap stored on the head unit. |
| 2026-11-05 | Courses: Bell Nob (Gillette), Gillette Golf Club (Gillette), Casper Country Club (Casper), Newcastle Golf Course (Newcastle). |
| 2026-11-05 | The course screen has two views: holes drawn as shapes, and an aerial photo view. Photos are USGS NAIP aerial imagery, which is public domain and so can be stored on the head unit with no account or license terms. |
| 2026-11-23 | No CAN bus at the factory screen: the candidate wires are speaker outputs (millivolts key on, open circuit between pairs). The factory CAN capture (Track A) is dropped and the Kelly swap can happen any time. |
| 2026-11-05 | 3 to 5 yards of accuracy is good enough. The head unit's GPS is the plan; a GNSS module on the ESP32 only if on-course checks come out worse than that. |
| 2026-11-23 | Firmware platform pinned to espressif32 8.0.0, which is Arduino core 3.3.12 (ESP-IDF 5.x APIs for TWAI, PCNT, and sleep). JSON with ArduinoJson 7.4.2. Serial is the S3's built-in USB Serial/JTAG port (`ARDUINO_USB_MODE=1`, `ARDUINO_USB_CDC_ON_BOOT=1`), core debug output off. |
| 2026-11-23 | Android data layer: `DataSource` emits raw JSON lines, not `Flow<CartState>` as the brief's layout says, and `CartLink` does the parsing and link status for every source. That way Sim, TCP, and USB all go through the same parser and the same 1 s link timer, and link status counts every line, not just `state`. `CartLink` lives in the Application until `LinkService` takes it over in Phase 1. Firmware files beyond the brief's layout: `protocol.cpp` (JSON out, line reader, cmd handling), `logic.cpp` (blinker latch, speed math), `config_store.cpp` (NVS), `host_main.cpp` (laptop stream). |
| 2026-11-23 | Android toolchain: AGP 9.5.2, Kotlin 2.4.21, Gradle 9.9.2, JDK 17. compileSdk is 37.2 because the current Compose libraries require it; minSdk stays 31. Package `com.cartdash`. JSON with kotlinx.serialization, parsed to `JsonObject` and type checked by hand, so the receiver rules match `tools/cartdash_proto.py`. |
| 2026-11-23 | Dash look, chosen from mockups: layout A (twin round gauges) for the drive dash, layout C for the course screen, blue accent, Barlow Condensed numerals, speedometer 0 to 45 mph, night theme while the headlights are on. Red and amber are kept for warnings only. Spec: `docs/dash_design.md`. |

## Hardware status

- [x] Head unit on hand: CPU-Z checks done, ADB over Wi-Fi paired (2026-11-24). Remaining head unit checks are in `docs/verify.md`.
- [ ] Mating connectors: DJ7161Y-2.3-11 (16 pin), DJ7091Y-2.3-11 (9 pin), DJ613-2.3A terminals. Ordered from Amazon 2026-11-10, due end of November. Hole counts confirmed (16 and 9). They must be the screen-side half (square shroud), see `docs/pinout.md`. Alternative: once the factory screen is retired, its own pigtails are ready-made mating plugs. Not needed for the CAN capture (back-probing), needed for Phase 2.
- [ ] Isolated CANable 2.0 or other candleLight adapter, flashed with candleLight firmware so Linux sees it as `can0` through the `gs_usb` driver.
- [ ] ESP32: Waveshare ESP32-S3-Zero, 3-pack ordered 2026-11-23 (ESP32-S3FH4R2: 4 MB flash, 2 MB quad PSRAM, native USB on its USB-C port, about 24 usable pins, onboard RGB LED). Also needed: PC817 and 6N137 optos, small 12V to 5V buck.
- [ ] Isolated CAN transceiver for the ESP32 to Kelly link. An ADM3053 module is simplest because it makes its own isolated supply. An ISO1050 needs a separate isolated 5V on the bus side.
- [x] Kelly KAC7250ND on hand.
- [ ] Power and input parts: converter, fuses (F1 rated 80 V DC or more), 5 V buck, optos, USB VBUS blocker, wire, enclosure. List in `docs/wiring.md`.

## Next, while waiting for the ESP32 and the plugs

None of these need the new parts. Rough order:

1. **BMS laptop test** (`docs/bms_test.md`): confirms the JBD protocol and saves the captures the firmware decoder is built against.
2. **Head unit checks over ADB** (laptop CLI): density, CarPlay package, vendor version, then the wake broadcast across an ACC off and on cycle on the bench (`docs/verify.md`).
3. **Track D, the dash restyle** (laptop CLI), then **Track G2, the yardage engine and course screen**. Both are app only.
4. **Bezel measurements** (`docs/bezel.md`), then the parametric bezel design.
5. **Order the power and input parts** in `docs/wiring.md`, so they are on hand with the ESP32. Review the wiring diagram first.
6. **Speed pulse**: measure its frequency while rolling, if the meter has a Hz setting. That sizes the 6N137 input.

When the ESP32 boards arrive:
- Finish Phase 0: change `platformio.ini` for the S3-Zero, flash, and watch the stream.
- Phase 1: the USB link to the head unit.
- Phase 3: the BMS over Bluetooth. It needs no cart wiring, only the board on USB power near the cart, so it can come before Phase 2.

When the plugs arrive:
- Test fit them against the harness.
- Build the adapter harness and the opto board.
- Phase 2: the inputs.

The Kelly swap can happen any time. Phase 4 follows it.

## Build environment

Cloud sessions cannot reach the PlatformIO registry, GitHub downloads, or `dl.google.com` (Android SDK and Google Maven), so firmware and Android builds run on the Linux laptop. Two ways to let Claude build:

1. Run a Claude Code session on the laptop (Claude desktop app, or `claude remote-control` in a terminal inside the repo).
2. Or allow these hosts in the cloud environment's network settings: `dl.google.com`, `api.registry.platformio.org`, `dl.registry.platformio.org`, `github.com`, `objects.githubusercontent.com`.

The Python tools need only PyPI, which already works. Course files need the OpenStreetMap Overpass API (`overpass-api.de`) and aerial photos need the USGS imagery services (`basemap.nationalmap.gov`, `imagery.nationalmap.gov`). Cloud sessions cannot reach those either, so run the course tools on the laptop or allow those hosts too.

## Open question: power for the ESP32 and head unit

Found 2026-11-23: no constant 12V at the factory screen plugs. The screen gets pack voltage (68 V, key switched) on the 9 pin red/blue, and the 16 pin red is 12 V with the key on only. The brief assumed a constant 12V feed for the ESP32 and for the head unit's memory input.

Both readings were taken against the same black wire, the two plug blacks are the same ground, and with the screen unplugged the harness red/blue still reads 68 V to that black, so the harness ties the cart's 12V negative to the pack negative (confirmed 2026-11-23). The brief assumed the two systems were isolated. Its rules still stand, for a different reason: under heavy motor current the shared negative cable can sit a volt or two off between the controller and the dash, which upsets CAN links and inputs that are not isolated. So keep the optos and the isolated CAN transceiver, and add no new ground paths (no frame bonds). The converter itself reads 0 ohms between its input and output negatives, so it is non-isolated; option B below can use a non-isolated buck converter.

The 12V converter has a keyed enable wire (owner, 2026-11-23; confirm with a meter at its output, key off), so there is no constant 12V anywhere on the cart. Two ways forward:

- **A. Everything off the key.** No extra hardware. The ESP32 boots in about a second at key on and powers off with the key, so the brief's ACC light sleep and last MQTT publish go away (charge reporting is already on the wish list). The head unit cold boots Android at every key on, roughly 15 to 40 s, and loses power abruptly at every key off; most units cope, some lose settings or the clock.
- **B. An always-on 12V feed from the pack.** A 60 to 72 V in, 12 V out buck converter, fused at the pack, feeding the head unit's constant input and the ESP32; it need not be isolated, since the negatives are already joined at the factory converter. The head unit then sleeps and wakes in a second or two. Size it for the head unit's full running current (about 10 A): on these units the constant input carries the operating power and ACC is only a signal. Choose one with a low idle draw and add a storage switch, so an idle converter and a sleeping head unit cannot drain the pack over a winter.

**Decided 2026-11-23: option B.** Bench test of the head unit: a cold boot takes about 30 s (repeated), while waking from sleep with constant power takes 3 to 4 s. Parts and wiring:
- Converter: input range covering at least 50 to 80 V (golf cart "48/60/72V to 12V" units with a 30 to 90 V input are typical; a full charge reaches about 73 V), 12 V output (13.8 V is fine), 10 A (5 A if speakers are never connected), non-isolated is fine, and a listed no-load current, ideally under 20 mA.
- Input from the pack's main positive and negative, not from the screen plug's 68 V wire (that one is keyed). The cart has a battery disconnect that is set for storage: tap after it, so storage cuts the converter, head unit, and ESP32 to zero draw. Fuse about 5 A right at the tap, and about 10 A on the 12 V output.
- Output feeds the head unit's yellow (constant) and the ESP32's 12 V to 5 V buck. The head unit's red (ACC) goes to the cart's switched 12V (16 pin hole 4), which the ESP32 also watches through an opto for sleep and wake, as the brief describes.
- Drain while parked: roughly 1 W (converter idle, head unit and ESP32 asleep), about 0.3% of the pack a day. Set the head unit's sleep duration to a day or two so it then shuts down fully. The battery disconnect covers storage.

## Order of work

### Step 0: Repo foundation
- [x] Brief, `.gitignore`, docs skeleton (`pinout.md`, `protocols.md`, `verify.md`, `wishlist.md`, this plan).
- [x] USB protocol spec, schema, and sample lines.
- [x] CI for the Python tools. Firmware and Android jobs get added with Phase 0.

### Track A: Factory CAN capture (before the Kelly swap)

**Dropped (2026-11-23): there is no CAN bus at the factory screen.** The candidate wires sat at millivolts with the key on (a powered bus idles near 2.5 V) and read open circuit between pairs, because they are the screen's speaker outputs to speakers no longer connected. The screen gets everything it shows from its own wires (blinkers, headlights, forward gear, speed pulse, pack voltage). The Kelly swap no longer waits on anything. The capture tools are kept for sniffing the Kelly in Phase 4. The unchecked steps below no longer apply.

- [x] `tools/can_capture.py` and `tools/can_log_analyze.py`, tested against synthetic captures. Usage is in `tools/README.md`.
- [x] Wire worksheet at the factory screen plugs: functions, hole numbers, readings in `docs/pinout.md`.
- [x] Ohms check on the two candidate pairs: open circuit on both (speaker outputs).
- [ ] At or after the swap: does the speed pulse (9 pin hole 9) still pulse, and does forward (16 pin hole 7) still switch? If either came from the Tianji, it goes dead with it.
- [ ] Bench check: plug in the CANable, run `can_capture.py check` and `can_capture.py setup`.
- [ ] Meter checks from the brief (CANH to CANL resistance, idle voltages). For every digital line on both factory plugs also record: does it switch 12V or switch to ground, its voltage, whether it is PWM, and whether it comes from the Tianji or from a switch. Lines that come from the Tianji (speed pulse, speed mode, maybe reverse) disappear after the swap just like its CAN traffic.
- [ ] Bitrate scan (`can_capture.py scan`).
- [ ] The six capture sessions from the brief. Film the factory screen during each one with a clock in frame. Log phone GPS during session 5. Type DROK readings as markers (`v=66.4 a=-48`) during sessions 3 and 5.
- [ ] **Gate before the swap:** run the analyzer on every session and confirm the bitrate is right, every capture has traffic, and the markers line up with byte changes. Commit the captures.
- [ ] Write findings to `docs/protocols.md` and `docs/factory_can.dbc`.

### Phase 0: Both sides on fake data
Firmware:
- Pin the PlatformIO platform and Arduino core version. The TWAI, PCNT, and sleep APIs differ between core 2.x and 3.x.
- One FreeRTOS task per job: USB send (highest priority), USB commands, simulator, and later BLE, CAN, WiFi/MQTT, and inputs.
- Shared state is one struct behind a mutex with a timestamp per field. The USB task copies it under the lock and builds JSON outside the lock. Staleness is decided at send time, so every data source gets it for free.
- The simulator drops fields now and then so the app's `--` path gets used from day one. It stays selectable at runtime (`set_config sim`) for bench tests.
- Config is stored in NVS and written by `set_config`.
- Board is the Waveshare ESP32-S3-Zero, not the N16R8 the first build was set up for. Before the first flash, change `firmware/platformio.ini` to 4 MB flash, quad PSRAM (`board_build.arduino.memory_type = qio_qspi`, `board_build.psram_type = qspi`), and a 4 MB partition table with room for a large app (for example `min_spiffs.csv`, two 1.9 MB app slots). Pin map from Waveshare's S3-Zero pinout: avoid 19 and 20 (USB), 26 to 32 (in-package flash and PSRAM), and strapping pins 0, 3, 45, 46; 21 drives the onboard RGB LED, handy as a status light.
- Native unit tests: JSON output against `protocol/fixtures`, staleness, blinker latch, speed math, and later each decoder.

Android:
- Compose, minSdk 31, kotlinx.serialization with `ignoreUnknownKeys`. Lines that are not JSON objects are skipped (the ESP32 ROM prints plain text at reset).
- Stale and missing fields become `null` in the data layer, so the UI has one way to show `--`.
- Link status comes from a 1 s timer on received lines, not from the connection state.
- `SimSource`, `TcpSource` (10.0.2.2:5555 from the emulator), and `tools/fake_esp.py`.
- Build the dash in an emulator profile with the head unit's real resolution and density (`adb shell wm density`). Heavy font with tabular digits so numbers do not jitter, and a small dead band on displayed speed.

Done when the emulator shows the dash on fake data and the ESP32 streams simulated JSON in a serial monitor.

Status (2026-11-23):
- [x] Firmware scaffold in `firmware/`: shared state with a timestamp per field and staleness decided at send time, JSON out, cmd handling with a `log` reply for each command, NVS config, the simulator (drops Kelly data from 70 s to 75 s of every 90 s so fields go stale), USB send and command tasks, task watchdog. Builds for the S3.
- [x] Firmware native tests (`pio test -e native`, 19 cases): state lines against `state_full`, `state_minimal`, and `state_stale`, hello, log, all of `cmd.jsonl`, bad commands, `garbage.jsonl` and the 2048 byte limit through the line reader, staleness edges and `millis()` wrap, blinker latch, speed math, simulator.
- [x] `pio run -e host` builds the simulator and JSON builder for the laptop; `tools/tests/test_firmware_stream.py` runs 120 s of its stream through `cartdash_proto.parse_line` and the JSON schema.
- [x] Android app in `android/`: protocol parser, line splitter with the 2048 byte cap, `DataSource`, `SimSource`, `TcpSource` (reconnects with backoff), `CartLink` (link lost after 1 s without a line), and the dash. Tapping SOURCE on the dash switches Sim and TCP for now; `--es source TCP` does the same from adb.
- [x] Android unit tests (`./gradlew testDebugUnitTest`, 25 cases) port the receiver checks in `tools/tests/test_protocol.py` against the same fixtures, plus the link timer, line splitter, simulator, speed dead band, and `TcpSource` against a local server (reconnect, send, prompt cancel).
- [x] CI jobs for the firmware and the Android app (`.github/workflows/firmware.yml`, `android.yml`). Not yet run on GitHub.
- [x] Dash seen running in the `cartdash_headunit` emulator (2000x1200, density 240) on `SimSource` and over TCP on each `fake_esp.py` scenario. Seen in screenshots: right blinker arrow lit, brake, low beam, regen kW in green, the night theme following the headlights, the amber regen warning (71.6 V, +30 A while moving), BMS and controller fault banners, stale Kelly and BMS readings shown as `--` while the rest update, and LINK LOST during the dropout. Same layout at density 160. Not captured in a screenshot yet: left blinker lit, gear R, park brake. The check found two problems that are now fixed: the gear letter was cut off, and the speed `--` was not dimmed. The cell tile was cut to the lowest cell from the layout arithmetic beforehand.
- [ ] Flash an ESP32-S3 and watch the stream in `pio device monitor`. Needs the board (Hardware status above).
- Deferred on purpose: the app sending every `set_config` after each connect needs the settings screen (Phase 6) to have values worth sending.

### Phase 1: Real link on the head unit
- The ESP32-S3 built-in USB port resets the chip on some DTR/RTS changes. The app sets both lines explicitly after opening the port. Watch `uptime_s` in `hello` to catch unexpected resets.
- ESP32 USB writes use a short timeout so a host that stops reading cannot stall the firmware.
- usb-serial-for-android may need a custom probe table entry for VID 0x303A and the PID the firmware reports.
- Confirm the ESP32 still enumerates with VBUS cut, on the bench first.
- The USB attach intent filter goes on a small invisible activity that pokes `LinkService` and closes. If it sits on the dash activity, every replug pulls the dash over CarPlay.
- `LinkService`: foreground service of type `connectedDevice`, sticky, reconnects with backoff. Started on boot, on launch, on USB attach, and on the head unit's wake broadcast.
- Many UIS7862 units sleep on ACC off instead of shutting down, so `BOOT_COMPLETED` only fires on a cold boot. Capture `adb logcat` across a key off and on cycle to find the wake broadcast. This unit has the TW vendor layer (`com.tw.*`, TWCore), so look for broadcasts from those packages. Wireless debugging drops while the unit sleeps, so reconnect after wake and dump the buffer with `logcat -d -b all`.
- Launcher activity: `singleTask`, landscape, keeps the screen on, back does nothing.
- Test: replug, ESP32 reset, head unit sleep and cold boot, ESP32 sleep and wake, reconnect while CarPlay is in front. Then an overnight run that counts `seq` gaps.

### Phase 2: Digital inputs
- Wire each opto for how its line switches (12V or ground). Filter PWM lines.
- Inputs are active low with pull-ups, so a cut wire reads as off.
- Scope the speed pulse before picking parts. The 6N137 needs a 5V supply; pull its open collector output up to 3.3V, never 5V. Count with PCNT and its glitch filter. Calibrate against GPS.
- ACC off for 60 s goes to light sleep with ACC as the wake source, after one final MQTT publish.

### Phase 3: BMS over BLE (JBD)

The owner's JBD app connects to the BMS (2026-11-24). Steps, in order:

1. [ ] Laptop probe (`tools/bms_probe.py`, guide in `tools/README.md`): find the BMS address, confirm the JBD service (`FF00`, notify `FF01`, write `FF02`), confirm reads work without the PIN, and save captures parked, charging, and with a load, noting the JBD app's readings for each in `captures/README.md`. This answers the BMS rows in `docs/verify.md` before any firmware is written. Reference decoder: `tools/jbd.py`, tested.
2. [ ] Firmware decoder `bms_jbd.cpp`: a port of `tools/jbd.py` (frame assembler across notifications, checksum, basic info, cells, fault codes), pure functions with native tests that replay the files in `captures/bms/` and must agree with `tools/jbd.py` on every frame.
3. [ ] BLE client task `bms_ble.cpp` with NimBLE-Arduino (much lighter than Bluedroid): connect to the BMS address from `config.h`, subscribe to `FF01`, ask for basic info every 1 s and cells every 2 s, write the results into shared state with their timestamps so staleness works as it does for every other field. If no answer arrives for 5 s, drop the connection and reconnect with backoff. Log the signal strength (RSSI) as a `log` line on connect. The PIN, if reads turn out to need it, comes from `secrets.h` only.
4. [ ] Simulator stays: with `sim` on, the BMS task does not connect.
5. [ ] Bench test on the S3-Zero next to the cart, then in its mounting spot: watch `soc_pct`, `cell_v_*`, and `bms_temp_f` on the dash, and the BMS fields go to `--` within 2 s when the BMS is out of range.

Notes:
- **One connection at a time.** While the ESP32 is awake it holds the BMS connection, so the JBD phone app cannot connect with the key on. With the key off, the ESP32 sleeps after 60 s and lets go, and the phone app works again. That is enough for changing BMS settings, so there is no "release the BMS" command for now.
- WiFi and BLE share one radio. Back off WiFi reconnect attempts while home WiFi is not in range.
- The app needs nothing new: it already shows every BMS field, and `bms_faults` banners.

### Phase 4: Kelly decode
- Look for Kelly's CAN protocol document for the KAC-N series first. Some Kelly controllers broadcast status frames, others only answer requests. If this one only answers, listen-only sniffing shows a silent bus and the ESP32 has to send requests on the Kelly bus. That is allowed; the no-transmit rule is for the factory bus.
- The isolated side ground of the transceiver goes only to the Kelly CAN ground. Check whether the Kelly already terminates the bus before adding 120 ohms.
- The ESP32 has one CAN controller, so it sits on the Kelly bus only.
- Serial fallback uses RS232 levels and needs an isolated RS232 transceiver. It probably shares the port with the Kelly Bluetooth adapter.
- Gear source: the factory screen read forward from 16 pin hole 7 and reverse from 16 pin hole 1 (12 V each). After the swap the gear rocker likely wires to the Kelly direction inputs, so recheck both wires; if they go dead, the Kelly may report direction, or tap the rocker.
- Regen warning: Kelly battery current in the charge direction while pack voltage is above 71 V. Until the Kelly is decoded, use BMS charge current while speed is above 2 mph (charge current while parked is the charger).

### Phase 5: Home Assistant
- MQTT discovery, retained state, availability topic, 1 Hz while ACC is on and home WiFi is connected. Final publish before sleep.
- Needs no cart hardware, so it can be built against simulated data whenever convenient.

### Track G: Course GPS (app only, alongside the hardware phases)

Starts once the Phase 0 app exists. Nothing here needs cart hardware until G3.

G1, course data:
- [x] `tools/course_from_osm.py`: query OpenStreetMap for a course, write `courses/<name>.geojson`, and report each hole as ok, NO GREEN, or MISSING, with sanity checks on green depth, green size, and length for the par. First live run on 2026-11-06 (from the laptop; Overpass refuses cloud sessions even with the host allowed).
- [x] Course file format: `docs/course_format.md`. Yardage reference: `tools/courselib.py`.
- [x] Build and check each course (`courses/README.md` tracks them). All 54 mapped holes are ready for yardage:
  - [x] Bell Nob, Gillette: 18 of 18. Mapped lengths match the scorecard's Black tees within 3%, except hole 10.
  - [x] Bell Nob Short Course: 9 of 9, all par 3, built from the unnumbered holes inside Bell Nob's boundary. The inferred routing was right but started at the wrong hole; numbering confirmed by the owner and recorded in the overrides file.
  - [x] Gillette Golf Club, Gillette: 9 of 9. Its abandoned eastern expansion is excluded in the overrides file.
  - [x] Casper Country Club, Casper: 18 of 18.
  - [x] Newcastle Country Club, Newcastle: 9 of 9.
- [x] Scorecards: pars, handicaps, and tee yardages for Bell Nob, Casper, and Gillette Golf Club in `courses/<course>.overrides.json`. Newcastle's pars come from OpenStreetMap. The short course is par 3 throughout.
- [x] `tools/course_preview.py` draws a course and each hole as PNGs, on the drawn shapes or the photo, to check data by eye.
- [ ] Fix gaps by tracing in the OpenStreetMap editor (iD), whose satellite layers are licensed for tracing. Those satellite images cannot be downloaded for the app, which is why the photo view uses USGS imagery.
- [x] `tools/course_imagery.py`: one JPEG per course from the USGS NAIP image service, cut to the course boundary plus 40 m, with a sidecar giving its bounds (`docs/course_format.md`). The USGS basemap tiles stop at zoom 16 (about 1.7 m per pixel here), too coarse, so it uses the NAIP export service at 0.5 m per pixel instead. That service grows any asked area until its pixels are square in degrees, which squashed the first photos by up to 100 m; the tool now asks for square degree pixels, reads back the extent the service really returned, and resamples onto the grid. A test with dots at known spots near chunk edges guards it. A green 25 to 30 m across is about 50 pixels: fine as a background, soft up close. Mapped green outlines line up with the greens in the photos. NAIP is flown every two to three years, so new construction can be missing (Gillette Golf Club's east side). If NAIP looks too soft, sharper commercial imagery needs an account and that vendor's SDK for offline use.

G2, yardage engine and course screen (emulator):
- `Yardage.kt`, pure Kotlin with unit tests:
  - Local flat projection around each green (error is negligible at golf distances). Meters to yards is times 1.09361.
  - Center is the middle of the green outline.
  - Front and back are where the line from the cart through the center crosses the green edge, nearest and farthest. Fixed points in the course file win.
  - Current hole: nearest hole line, plus moving on once the cart leaves a green toward the next tee. Manual previous and next always override.
  - Smoothing, plus averaging every fix while the ESP32 reports speed 0, so numbers hold still when parked by the ball.
  - Accuracy gate: dim the numbers and show the accuracy when it is worse than about 10 yards.
- `LocationSource` with `ReplayLocation`: replays GPX tracks, or drives a simulated round along each hole's line of play, so the emulator shows real course data moving.
- `CourseScreen`: hole drawn tee at the bottom and green at the top, cart dot, huge front, center, back numbers, hole and par, previous and next buttons, a compact strip with speed, SOC, blinkers, and warnings. Readable in sun: thick shapes, high contrast colors, no thin lines. Look: layout C in `docs/dash_design.md`.
- Two views with a toggle that is remembered: **Drawn** (shapes from the course file) and **Photo** (the aerial photo, rotated the same way, with the green outline, cart dot, and yardage drawn on top). Photo view falls back to Drawn when a course has no imagery file.
- The course screen appears automatically inside a course boundary. The overlay shows center yardage over CarPlay.

G3, on the real head unit:
- [ ] Confirm the head unit has GPS and where its antenna goes (under the roof, clear sky view; the plastic roof does not block GPS).
- [ ] Time to first fix after key on (the unit sleeps, so it should be a warm start).
- [ ] Accuracy: park at about 20 sprinkler heads or 150 yard markers with known yardage to center and record the error in `docs/verify.md`. Typical head unit GPS is within 3 to 5 yards in open sky; trees make it worse.
- [ ] Target is 3 to 5 yards. Only if it comes out worse: add a dual band (L1 and L5) GNSS module to the ESP32 on a spare UART, send `lat`, `lon`, and `gps_acc_m` as new optional `state` fields (no protocol version change), and add an `EspGnss` location source.

### Track D: Dash look (app only, any time)

Restyle the app to `docs/dash_design.md`. Nothing here needs cart hardware.
- [ ] Bundle Barlow Condensed and Barlow in `res/font/` with the OFL license file. Confirm tabular digits keep the speed number from shifting sideways.
- [ ] Theme tokens for night and day from the spec, the accent glow at night, and the theme override (Auto, Day, Night).
- [ ] Drive dash, layout A: top bar with signal lights, clock, SIM chip and the single most severe banner; speed dial 0 to 45 mph; center column with gear stack and power bar; battery dial with the SOC color steps; bottom row of four tiles and the CARPLAY, COURSE, and MENU buttons.
- [ ] Menu: data source, theme, firmware version, the screen readout (`densityDpi`, px and dp size, `u` in px) for the density VERIFY item, and the last 200 `log` lines from the ESP32 for debugging in the cart without a laptop.
- [ ] Check in the emulator on every `fake_esp.py` scenario, in both themes, including the cases not yet captured: left blinker, gear R, park brake, SOC under 30% and under 15%, and a `--` in every field.
- The course screen's look (layout C) is built with `CourseScreen` in Track G2.

### Phase 6: Android polish
- Overlay: a Compose view in an overlay window needs its lifecycle and saved state owners set by hand. Confirm on the real unit that it draws over the CarPlay app.
- Speed calibration: with GPS available, the app can compare GPS speed to the reported speed on a straight run and suggest the tire diameter or gear ratio.
- CarPlay app picker: Android 11 and later need a `<queries>` entry for launcher intents, or the app list comes back nearly empty.
- Trips are computed in `LinkService`, not the UI. Skip gaps longer than 1 s. Save about every 10 s. Range estimate is SOC times about 8.3 kWh divided by recent Wh per mile. Trip and range fill the spots marked Phase 6 in `docs/dash_design.md`.
- Test day and night themes outside in direct sun. A light background often reads better on a glossy screen than a dark one.
