# ZB-GW03 Gateway Firmware (ZYZBP008 / SM-011) — signed images

Firmware for the **ZB-GW03 v1.4** Zigbee bridge: an ESP32 based Ethernet gateway whose radio is the **ZYZBP008** (or **SM-011**) module, Silicon Labs **EFR32MG21A020F768IM32**.

![ZB-GW03 v1.4](https://github.com/xsp1989/zigbeeFirmware/blob/master/Pic/zb-gw03-v1_4-front.jpg)

All images here are **signed**, for the signed bootloader (1.9.1.xx) these bridges ship with.

## Contents

| Folder | Firmware | UART |
|--------|----------|------|
| [`EZSP/`](EZSP) | Zigbee 3.0 coordinator (NCP, EmberZNet / EZSP) | 115200 |
| [`ot-rcp/`](ot-rcp) | OpenThread RCP — Thread Border Router radio | 230400 |
| [`Router-Singed/`](Router-Singed) | Zigbee router images | 115200 |

Only one of `EZSP/` and `ot-rcp/` can be flashed at a time: the first makes the radio a Zigbee coordinator, the second a Thread radio co-processor.

## Upgrading

The radio UART is wired to the on-board ESP32 — the bridge has no USB connector for the radio, so images are **not** written from a PC over a USB cable. Use the gateway's own firmware upgrade path (Tasmota Zigbee firmware upload page, or a TCP serial passthrough to the radio UART). See [`EZSP/README.md`](EZSP/README.md) and [`ot-rcp/README.md`](ot-rcp/README.md).

The USB dongle products (ZB-GW04 and similar) use a different firmware folder and a different upgrade procedure — the images are not interchangeable.

⚠️ **Warning!** Flashing custom firmware may void your warranty. Use at your own risk.
