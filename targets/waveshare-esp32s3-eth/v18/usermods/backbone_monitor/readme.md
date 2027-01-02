# backbone_monitor (rev 2, 2026-12-28)

NODE Backbone onboard monitor. Reads the board's ADS1115 and MCP23008 on their own I2C bus
(SDA 48 / SCL 47, `Wire1`). WLED's global I2C (`Wire`) stays free for the STEMMA QT port.

Values from the Node Backbone V1b schematic (rev 5, 2026-08-20):

| Chip | Addr | Pin | Signal | Scale |
|---|---|---|---|---|
| ADS1115 | 0x48 | AIN0 | +5V via 10k/10k | x2 |
| ADS1115 | 0x48 | AIN1 | Fuse_12V (after main fuse) via 30k/2k | x16 |
| MCP23008 | 0x20 | GP0-GP7 | channel 1-8 fuse (NPN to GND, internal pull-up) | LOW = OK |

Channel to fuse: ch1 F1, ch2 F2, ch3 F3, ch4 F4, ch5 F6, ch6 F7, ch7 F8, ch8 F9 (F5 = main).

Shows:
- Board Status page at `/board` (rev 2): Vin, 5V rail, Port 1-8 `Good` / `Blown` / `No power`
  with each port's GPIO, firmware, uptime, CPU temp, network. Updates every 2 s from
  `/board.json`. Linked from Info, the add-on's Usermods section, and Config (button under
  LED & Hardware, patch 0009; it only shows when `/board.json` answers).
- Info page: Vin, 5V rail (2 decimals), Fuses (`All good`, `Blown: port 3, 7`, or
  `no pixel power`), Board status link.
- LED & Hardware page (patch 0010): `Fuse status: Good / Blown (Port N)` under each output on a
  board port GPIO.
- `/json/info` -> `backbone`: `vin`, `v5`, `fuse[8]` (`ok` / `blown` / `nopower`), `ads`, `mcp`.
- MQTT: `<topic>/backbone/vin`, `/v5` every `mqttSec`; `/backbone/fuse1..8` (retained) every
  `mqttSec` and at once when a fuse changes.

Vin is measured after the main fuse, so a blown main fuse or pixel PSU off reads ~0 V and all
channels show `nopower` (below `vinMin`, default 4 V), not `blown`.

Boards without the chips (plain Waveshare ESP32-S3-ETH): the Info page says not found, and the
bus is re-probed every 30 s.

Settings (Usermods page, `BackboneMonitor`): enabled, SDA, SCL, readSec, mqttSec, vinMin,
vinScale, v5Scale.
