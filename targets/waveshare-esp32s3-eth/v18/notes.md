# Waveshare ESP32S3 Ethernet - v18 notes

rev 1, 2026-12-28. **Not hardware-tested yet.** See "Bench checklist" below.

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
- Parallel LCD/I2S output: each output has its own color layout, all share the first output's
  timing. The LED settings page only allows one LED type on parallel; a 2nd type goes on RMT.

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
  saved driver. Saved configs keep their driver. New outputs added in the UI still default to RMT.

## Build changes vs v17

`WLED_DEBUG` off, LTO on, `WLED_ETH_DEFAULT=18`, W5500 SPI 40 MHz (was 20),
`WLED_DEFAULT_BUS_DRIVER=1`, usermod `audioreactive` -> `audioreactive_v1` (upstream rename).
`WLED_WATCHDOG_TIMEOUT=0` stays, same as upstream's own S3 envs.

## Bench checklist

1. OTA from v17 over Ethernet: Ethernet comes back, LED outputs and drivers unchanged.
2. Bullet bulbs (RGB) on an RMT output at 40fps, network busy: no wrong pixels (v17 glitched here).
3. RGBW seeds on RMT + RGB on parallel at 40fps: both clean.
4. All 8 outputs, mixed types, 40fps, overnight: no glitches, no reboots.
5. W5500 at 40 MHz: link stable, DDP fps from xLights/FPP matches the sequence.
6. Fresh board (erase + full.bin): defaults come up on parallel.
