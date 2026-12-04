# goodwe-esp

An ESP32-S3 on the GoodWe GW3600-DS's external USB port, replacing what the built-in
HF-A11 WiFi module does: it polls the inverter and publishes to Home Assistant over MQTT,
with power limiting. No DNS spoof, no `goodwe_logging_proxy`, and the inverter stays closed.

The HF-A11 does not decode anything: its 66-byte `/Acceptor/Datalog` upload is
`00` + 16-byte serial + `01 00 2e` + the inverter's 46-byte AA55 running-info reply. The
USB port speaks the same AA55 protocol (verified with the host CLI, 2026-10-30), and the
WiFi module stops uploading while USB is in use, so the ESP takes over cleanly. Unplug it
and the A11 resumes: that is the rollback.

## Status

- **ESP firmware** (`src/usb`, env `s3-usb`): running on the inverter since 2026-11-08.
  Registration, polling, HA discovery and the power limit verified on the real inverter.
- **ESPHome component** (`components/goodwe`, `esphome/goodwe.yaml`): the firmware in use.
  Since 2026-12-02 it resets the chip through the RTC watchdog (like the EN button) when USB
  writes keep failing or no inverter enumerates for 10 min: a plain software reset once left
  the inverter unenumerated for six days.
- **Linux**: [`tools/host`](tools/host/README.md) has a CLI and `goodwe-mqtt`, a service
  that does the same from any Linux board on the inverter's USB port. It proved the shared
  libraries first and stays useful for experiments.

`lib/aa55` (protocol, bus master), `lib/goodwe_ha` (HA discovery, control entities, and
`ha::Bridge`, which ties them to the inverter) and `lib/status_led` are shared by both, so
the ESP firmware is only WiFi, MQTT, OTA and USB glue.

```
pio test -e native     # library tests, including the bridge against a simulated inverter
```

## Hardware

- **Board**: dual-USB ESP32-S3 in the DevKitC-1 layout (the one in use is an N16R8 clone
  marked "678AB V0.0.1"). With the module facing up, the left USB-C is the native port and
  goes to the inverter; the right one ("COM", CH343 USB-serial) is for power, flashing and
  logs.
- **VBUS**: as host the S3 must put 5 V on the native port; the inverter's port supplies
  none. On this board the native port's VBUS sits behind a diode; bridge the "USB-OTG"
  pads on the back to connect it to the 5 V rail. "IN-OUT" on the front is for the 5Vin
  pin; leave it open.
- **Cable**: USB-C to USB-B ("printer cable"); the inverter's port is USB-B.
- **LED**: the on-board WS2812 on GPIO48 shows the inverter's state (see `platformio.ini`).
- **Inverter setting**: set the LCD menu "Set Protocol" to **"Monitor Device"** (the other
  option is "WebServer", the factory setting that feeds the HF-A11). From the first-level
  "Set Time" screen, short-press the key once to reach "Set Protocol", hold it for 2 s to
  open the submenu, short-press to pick "Monitor Device" and wait 25 s: the inverter stores
  the choice and the display returns to the main menu. (SS/DS user manual, 4.2 "User
  interface and use of the display", "Set protocol"; the manual calls it a service
  setting.) With "WebServer" the inverter dropped the USB registration every ~30.5 min
  and went deaf for 20–40 s each time (see [docs/protocol.md](docs/protocol.md), "Dropped
  registration"). After the change on 2026-12-02 the 30-min cycle stopped; the inverter still goes deaf two or three times a day (and at night), and the ESP then recovers by a chip reset within 1–10 min.

The inverter's USB port is a HID device `0084:0041`: full speed, one interface, a single
interrupt IN endpoint `0x81` (32-byte packets) and no OUT endpoint, so frames go out as
`SET_REPORT` control transfers (`CC 99 <len>` + frame, padded to 72 bytes). The firmware
uses ESP-IDF's raw `usb_host` API from the Arduino core (2.0.17, IDF 4.4); no HID driver.

### Building

```
cp secrets.ini.example secrets.ini   # WiFi, MQTT broker, optional OTA password
pio run -e s3-usb -t upload          # first time over the COM port
pio device monitor                   # logs on the COM port (opening it resets the ESP)
pio run -e s3-usb -t upload --upload-port goodwe-esp.local   # later, over WiFi (OTA)
```

OTA has the ESP connect back to the sender, so the sender must be reachable from the ESP's
network. Across a firewalled VLAN, copy `.pio/build/s3-usb/firmware.bin` and the core's
`espota.py` to a host on the ESP's network and run
`python3 espota.py -i <esp ip> -I <host ip> -f firmware.bin` there.

Logs also go to MQTT topic `goodwe-esp/log`. Same entities as `goodwe-mqtt` with
`--allow-control` (`-DALLOW_CONTROL=0` drops the control entities), so only one of the two
should be on the inverter at a time.

### ESPHome

`components/goodwe` is the same firmware as an [ESPHome](https://esphome.io) external
component: the USB transport, `lib/aa55` and the `PowerLimit`/name helpers from
`lib/goodwe_ha` are shared (symlinked), but entities go through the ESPHome API instead of
MQTT discovery. [`esphome/goodwe.yaml`](esphome/goodwe.yaml) is a complete config for this
board; any entity can be left out.

```
esphome run esphome/goodwe.yaml      # needs a secrets.yaml next to it
```

Differences from the MQTT firmware:

- New entities under an ESPHome device; the MQTT unique IDs (shared with
  `goodwe_logging_proxy`) and their history don't carry over.
- The power limit as % and as W (`rated_power` set in the YAML: HA reads a number's
  range once, so it can't come from the serial at runtime). The wanted limit is kept in
  flash and re-sent after every registration; the states show the limit last acknowledged.
- Live sensors go unknown 10 minutes after the last running info, like `expire_after`.
- The status LED is plain YAML (a WS2812 light and an interval), same colours.
- No frame tracing; logs go to the COM port and the ESPHome API.

### Mounting

The board sits outside the inverter at the capped USB port; seal the open port and the
board against the weather:

- M25×1.5 cable gland for the open USB port. Check the cap's thread first. Get one that
  seals a 4–5 mm cable (reducing insert) and whose bore passes the USB-C plug: the
  USB-B end stays in the inverter's socket, so thread the cable C end first from that side.
- Weatherproof enclosure for the board, and 5 V into the COM port.

## Protocol

Framing and checksum follow [GoodWeLogger](https://github.com/jantenhove/GoodWeLogger):
`AA 55 src dst ctrl func len data… sumHi sumLo`, where the sum is a 16-bit sum of all
preceding bytes.

## Docs

- [docs/protocol.md](docs/protocol.md): AA55 command table, including curtailment (`03 1E`).
- [docs/reverse-engineering.md](docs/reverse-engineering.md): how that table was recovered
  from GoodWe's EzExplorer.
