# Waveshare ESP32S3 Ethernet - v18 notes

rev 2, 2026-12-28. **Not hardware-tested yet.** See "Bench checklist" below.

## What v18 is

v17's Ethernet and AP-bridge patches, ported onto WLED `main` at
`7488add258b4209c00a8e2744d47e1dae41b5780` (2026-12-28). `build.json` pins that exact commit so a
rebuild gives the same code. To move to newer `main`, change the sha and run
`scripts/check-target-patches.sh --target waveshare-esp32s3-eth --version v18`.

Why: v17 was built 2026-08-14, when WLED `main` still drove LEDs through NeoPixelBus. On 2026-11-03
WLED replaced it on ESP32 with its own driver, WLEDpixelBus (wled#5704):

- RMT refills run from a high-priority (level 4/5) IRAM interrupt, so Ethernet/WiFi work can't make
  a refill late. Spare RMT memory blocks (incl. the S3's RX blocks) are spread over the TX channels.
  v17's RMT refills were a normal-priority interrupt with 48 symbols (~2 RGB pixels) of buffer,
  the likely cause of the 40fps bullet-bulb glitches. (Inferred, not measured.)
- Parallel LCD/I2S output: each output has its own color layout, all share one bit timing.
  Upstream's LED page allows only one LED type on parallel; patch 0004 lifts that for WS281x RGB +
  SK6812 RGBW (identical bit timing, see below).

v17's vendored NeoPixelBus (RMT 192->48 symbol fix, `_data(nullptr)`) is not used anymore and is
not carried over. v17's sacrificial-pixel fix in `BusDigital` is dropped too: upstream rewrote
that code. v17's bounded `removeAll()` wait is kept.

## Patches

- `0001-w5500-native-lwip-ethernet.patch` - v17 0001, ported. W5500 Ethernet type moved 16 -> 18
  (upstream now uses 16 Domraem-ETHV1, 17 WESP32 Rev7+). `cfg.cpp` migrates a saved 16 to 18 on
  W5500 builds, so a board OTA'd from v17 keeps Ethernet.
- `0002-backbone-ap-bridge.patch` - v17 0002, ported. The bridge early-return in
  `initConnection()` now sits before upstream's new mDNS/OTA stop, so the bridge keeps mDNS up.
- `0003-default-bus-driver.patch` - new. `WLED_DEFAULT_BUS_DRIVER` (default RMT, upstream
  behavior). This build sets 1 = parallel, used for factory-default buses and configs with no
  saved driver. Saved configs keep their driver.
- `0004-mixed-ws281x-sk6812-parallel.patch` - new (rev 2). Lets WS281x RGB and SK6812 RGBW share
  the parallel outputs. Both use 300/900/700/500 ns bits (`WLEDpixelBus_Timings.h`); only the
  reset differs (WS281x 300 us, SK6812 200 us). Firmware (`bus_wrapper.h`): a bus joins parallel
  only if its bit timing matches the first parallel bus, and every parallel bus gets the longest
  reset of all of them (collected in `allocateHardware()`, which runs for all buses before any
  is created, so bus order doesn't matter). LED page (`settings_leds.htm`): `parOk()` allows
  types 22 + 30 together. Encoding is per output (own byte count), so RGB and RGBW lengths can differ.
- `0005-ui-new-outputs-default-i2s.patch` - new (rev 2). Outputs added on the LED page start on
  I2S (LCD). When all 8 parallel slots are used the page's own logic falls back to RMT.
- `0006-led-save-while-rebuilding.patch` - new (rev 2). Double-Save fix. `set.cpp` appended a
  full set of outputs to `busConfigs` on every Save and never cleared it; only `finalizeInit()`
  does. `loop()` cleared `doInitBusses` at the START of the rebuild, so a 2nd Save during the
  rebuild appended a 2nd set (duplicated ports) while `finalizeInit()` was reading the vector.
  Now `doInitBusses` is cleared only after the rebuild, and the LED page (and a JSON cfg post)
  leaves `busConfigs` alone while it is set. Not fixed (upstream, rare): a JSON cfg post sets
  `doInitBusses` inside its bus loop, so `loop()` could start before that post finishes.
- `0007-ui-new-outputs-default-rgb.patch` - new (rev 3). Outputs added on the LED page start on
  RGB color order (upstream GRB). Factory-default outputs: `-D DEFAULT_LED_COLOR_ORDER=COL_ORDER_RGB`
  in the env. Saved configs keep their order: page load (`xml.cpp`) and backup import
  (`l.ins` -> `v.order`) both set the value explicitly; nothing reads the select's first option.
- `0008-default-target-fps.patch` - new (rev 3). `WLED_DEFAULT_TARGET_FPS` (default `WLED_FPS` = 42,
  upstream behavior) for configs with no saved "fps" (fresh boards, and `cfg.cpp` runs with an empty
  doc when cfg.json is missing). This build sets 75. `WLED_FPS` itself is untouched because it also
  sets `FRAMETIME_FIXED` (effect timing) and the startup values in `FX.h`. Saved configs keep theirs.

## Build changes vs v17

`WLED_DEBUG` off, LTO on, `WLED_ETH_DEFAULT=18`, W5500 SPI 40 MHz (was 20),
`WLED_DEFAULT_BUS_DRIVER=1`, usermod `audioreactive` -> `audioreactive_v1` (upstream rename).
`WLED_WATCHDOG_TIMEOUT=0` stays, same as upstream's own S3 envs.

## Builds

- `waveshare_esp32s3_eth_v5` - release build.
- `waveshare_esp32s3_eth_v5_apbridge` - AP-bridge variant (separate firmware).
- `waveshare_esp32s3_eth_v5_v1b_dmx` - V1b + DMX output, stock blocking send (release name NODE-BACKBONE-V1B-DMX-STOCK), see 0011.
- `waveshare_esp32s3_eth_v5_v1b_dmx_bg` - same + background DMX send (NODE-BACKBONE-V1B-DMX-BG), see 0012.
- `waveshare_esp32s3_eth_v5_debug` - debug twin: same code, `WLED_DEBUG` on, LTO off. Flash this
  one if the release build won't boot, and send the serial log; keep the matching `.elf` to decode.
- `flash_mode=qio` / `custom_merge_flash_mode=dio` are inherited from v17 unchanged. That split is
  what stops this board boot-looping in ROM; do not "simplify" it.

## Bench checklist

Same list every round, all items, in order. Record build name + result per item.

1. **Boot**: flash `.full.bin` (or OTA from v17). Boots, no reboot loop, no brownout for 5 min.
2. **Ethernet**: link up, DHCP/static IP as before (OTA from v17 must keep Ethernet: eth type
   16 -> 18 migration). Web UI loads over Ethernet.
3. **LED settings save**: change one output and save; page comes back with the change, no hang.
   Check the Driver column (Advanced) shows what you expect. Then press Save 3-4 times fast:
   output count and settings unchanged, and still unchanged after a reboot.
4. **DDP**: xLights/FPP to the board's Ethernet IP; WLED info shows realtime, fps matches.
5. **All 8 outputs on I2S, mixed**: RGB bullets and RGBW seeds together on parallel (Driver = LCD
   on every output). Each lights with the right prop, right colors (white channel on the seeds),
   right length. Swap which type is on output 1 once: no change.
6. **40fps glitch test**: same mixed setup, 40fps, busy sequence, 10 min. No wrong pixels, no
   flicker at the ends of the shorter strings.
6b. **60fps run**: check WLED Settings > LEDs > "Target refresh rate" is 75 (fresh board) or set it
   to 75 (board with a saved 42, see "60fps" below). All 8 outputs on LCD, longest output <= 540 RGB or 400 RGBW px. 60fps sequence
   from xLights/FPP over DDP, 10 min. Info page "Average FPS" ~60, no glitches.
7. **Soak**: full show at 40fps, overnight. No glitches, no reboots (check uptime).
8. **OTA**: OTA the same build again over Ethernet; comes back up with config intact.

## 60fps

- **Wire limit (LCD/I2S).** The parallel driver sends each bit in 4 steps of t0h = 300 ns, so a bit
  is 1.2 us (`bitPeriod()` = 4 x t0h in `WLEDpixelBus_Timings.h`), not the nominal 1.25 us.
  RGB pixel = 24 bits = 28.8 us, RGBW = 32 bits = 38.4 us, plus the 300 us reset.
  At 60fps (16.67 ms): (16,667 - 300) / 28.8 = 568 RGB, / 38.4 = 426 RGBW max on the longest output.
  RMT uses true 1.25 us bits: 545 RGB / 409 RGBW. Bench limit above leaves ~5% margin.
  All LCD outputs send together, so only the longest output counts.
- **WLED's DDP gate** (`udp.cpp` `handleNotifications()`): a frame is shown no sooner than
  `min(frame time, 16 ms)` after the last show when the DDP frame ended with PUSH (xLights/FPP set
  it), else a fixed 16 ms. At the default 42 fps setting that's 16 ms = 62.5 fps max, only 0.67 ms
  above a 60fps source, so jitter makes it hold a frame and drop the next. This build defaults to 75
  (13 ms gate, ~76 fps max). Boards with a saved 42 (e.g. upgraded from v17) need it set to 75 by hand.
  80+ shows WLED's "High FPS Mode is experimental" warning. Without PUSH the 16 ms gate stays.
- **Network**: 8 x 540 RGB at 60fps is ~6.3 Mbit/s of DDP (estimate); bench item 6b covers it.

## rev 4 (2026-12-28): backbone_monitor usermod

`usermods/backbone_monitor/` (see its readme). Onboard ADS1115 (Vin, 5V) + MCP23008 (8 fuse
inputs) on SDA 48 / SCL 47 via `Wire1`. Addresses, dividers and fuse mapping are from the Node
Backbone V1b schematic rev 5 (2026-08-20, Drive copy). That schematic uses GPIO21 for channel 1
(no GPIO0), i.e. the production layout, not the GPIO0 test boards. The bus has no external
pull-ups, so it runs at 100 kHz on the S3's internal pull-ups.

## rev 4 (2026-12-28): V1b env

`waveshare_esp32s3_eth_v5_v1b`: Node Backbone V1b (the fabbed GPIO21 board, John confirmed
2026-12-28). `DATA_PINS=21,17,16,18,15,3,2,1`, release name `NODE-BACKBONE-V1B`. Everything else
is the base env. The base env stays `17,16,18,15,3,2,1,0` for the older GPIO0 boards. The two have
different release names, so WLED's OTA check blocks flashing one onto the other unless "skip
validation" is ticked. GPIO21 also drives the module's onboard WS2812 (shows ch1 data). WLED main's
S3 pin check allows GPIO21; nothing in this target reserves it.
- `0009-settings-board-status-button.patch` - new (rev 4). Config menu "Board Status" button under
  LED & Hardware, opens the backbone_monitor page `/board`. Hidden unless `/board.json` answers, so
  a build without the usermod shows nothing.
- `0010-leds-fuse-status.patch` - new (rev 4). LED & Hardware page: under each digital output's type,
  "Fuse status: Good / Blown (Port N)" for the board port whose GPIO matches the output's GPIO
  (follows GPIO edits; polls `/board.json` every 5 s). Nothing shown for other GPIOs, non-digital
  types, or builds without the usermod.
- `0011-dmx-output-pins.patch` - new (rev 5, 2026-12-29). WLED's DMX output (SparkFunDMX) hardcodes
  TX = GPIO2 and no enable pin. Now `DMX_OUTPUT_TX_PIN` / `DMX_OUTPUT_EN_PIN` build flags (defaults 2 / -1
  = upstream), used by `SparkFunDMX.cpp` and the pin reservation in `wled.cpp`. Only builds with
  `WLED_ENABLE_DMX` see it. Env `waveshare_esp32s3_eth_v5_v1b_dmx` = V1b + DMX out on TX 45 / EN 46.
  Upstream behaviour kept: output runs every loop pass and blocks ~23 ms (break + 513 bytes at 250k),
  so LED frame rate tops out near 40 fps in that bin. DMX input + RDM responder (esp_dmx) is in every
  v18 build; set RX 42 / TX 45 / EN 46 on the Sync page of the plain V1b bin to test it.
- `0012-dmx-output-background-task.patch` - new (rev 6, 2026-12-29). `DMX_OUTPUT_BACKGROUND`: a core-0
  task (prio 1) sends DMX frames back to back; `SparkFunDMX::update()` returns at once, so neither the
  main loop (`handleDMXOutput()`) nor the E1.31/Art-Net proxy path in `e131.cpp` (network task) waits
  ~23 ms on the UART. Frame send code unchanged, moved to `sendFrame()`. `handleDMXOutput()` refills
  at most every 20 ms. Only env `..._v1b_dmx_bg` sets it.
