# Seeed XIAO ESP32-S3 (NODE Mini V1b) - v18 notes

rev 2, 2027-01-02. **Not hardware-tested. Not compiled locally** (PR CI builds the default env).
No Mini V1b board on the bench yet.

## What this is

The Backbone v18 code base on the Mini: WLED `main` at `7488add` (same `build.json` sha),
patches `0001`-`0012` and `usermods/backbone_monitor` copied verbatim from
`targets/waveshare-esp32s3-eth/v18` at `585f601`. Keep the two copies in sync when either changes.
One deliberate difference (rev 2): the Mini's `backbone_monitor` copy takes `BBMON_PORT_PINS`
(the 8 board port GPIOs for Board Status / fuse status), because the default `DATA_PINS` lists only 6.
What each patch does: see `targets/waveshare-esp32s3-eth/v18/notes.md`.

0001 (W5500) and 0002 (AP bridge) apply but their code is behind `WLED_USE_W5500` / `WLED_AP_BRIDGE`,
which this target doesn't set. The rest of 0001 (volatile `doInitBusses`, bounded LED-save wait,
bounded `removeAll()`) applies to the Mini too, and 0006 won't apply without it.

## Builds

Factory default outputs (rev 2, John 2027-01-02): ports 1-6 (GPIO1-6). Ports 7/8 (GPIO7/8) are left
unconfigured; the quick start covers adding them. A board with a saved config keeps its outputs.

| Env | Release name | Adds |
|---|---|---|
| `seeed_xiao_esp32s3_v18` | `NODE-MINI-V1B` | default |
| `seeed_xiao_esp32s3_v18_dmx` | `NODE-MINI-V1B-DMX-STOCK` | DMX out TX 9, blocking send |
| `seeed_xiao_esp32s3_v18_dmx_bg` | `NODE-MINI-V1B-DMX-BG` | DMX out TX 9, background send (0012) |

OTA from the v16 Mini build (`SEEED-XIAO-ESP32S3-V2`, IDF4) or between these three needs
"Ignore firmware validation". For v16 -> v18 a `.full.bin` USB flash is the safer first step.

## Mini V1b vs Backbone V1b (from the Mini V1b PCB nets)

| | Backbone V1b | Mini V1b |
|---|---|---|
| LED ch1-8 | 21,17,16,18,15,3,2,1 | 1,2,3,4,5,6,7,8 |
| Network | W5500 Ethernet + WiFi | WiFi only |
| ADS1115/MCP23008 I2C | SDA48/SCL47, always on | SDA5/SCL6 via J15 jumpers, shares LED ch5/ch6 |
| DMX TX | 45 | 9 (hardwired) |
| DMX EN | 46 (GPIO) | header U2 jumper to 3V3 (no GPIO) |
| DMX RX | 42 | header U4, not on any GPIO |
| STEMMA QT | 38/39 | none |

Same chips, addresses (0x48 / 0x20), dividers (5V 10k/10k, Vin 30k/2k) and fuse bit order
(GP0-7 = ch1-8), so backbone_monitor runs unchanged with `BBMON_SDA=5 BBMON_SCL=6`.

- **Monitor or ch5/ch6, not both.** With the J15 jumpers on, GPIO5/6 still feed the '541 inputs
  for ch5/ch6. WLED sets up LEDs before usermods, so while 5/6 are LED outputs the monitor reports
  its pins in use and stays off. To use it: delete outputs 5/6, fit J15, reboot.
- **DMX input / RDM** needs EN and RX (header U4) wired to free GPIOs by hand, then set on the
  Sync page of the plain bin. GPIO43/44 aren't routed; J14 breaks out GPIO7/8 (= ch7/ch8).

## Bench checklist

Backbone v18 checklist items 1, 3-8 (skip 2, Ethernet), over WiFi, plus:
- Board Status page with J15 fitted and outputs 5/6 removed: Vin, 5V, fuse states.
- DMX bins with the U2 EN jumper fitted.
