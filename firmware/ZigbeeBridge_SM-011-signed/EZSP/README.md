# EmberZNet (EZSP) Zigbee 3.0 Coordinator (NCP) Firmware
for the **ZB-GW03** Zigbee bridge (ZYZBP008 / SM-011 module) — Silicon Labs EFR32MG21

⚠️ **Warning!** Flashing custom firmware may void your warranty. Use at your own risk.

These images turn the radio of the bridge back into a **Zigbee coordinator** (EZSP / NCP). They are the counterpart of the OpenThread RCP images in [`../ot-rcp`](../ot-rcp): only one of the two can be flashed at a time.

---

## Compatible hardware

Targets the **ZB-GW03 v1.4** Zigbee bridge: an ESP32 based Ethernet gateway whose radio is the **ZYZBP008** (or **SM-011**) module, Silicon Labs **EFR32MG21A020F768IM32**.

![ZB-GW03 v1.4](https://github.com/xsp1989/zigbeeFirmware/blob/master/Pic/zb-gw03-v1_4-front.jpg)

This folder targets the **ZB-GW03 gateway only**. The images are the **signed** variant, matching the signed Gecko Bootloader (1.9.1.xx) these bridges ship with.

The USB dongle products (ZB-GW04 and similar) use their own firmware folder and a **different upgrade procedure** — the images and the flashing steps are not interchangeable.

---

## Firmware in this folder

| File | EmberZNet | Flow control | Baud rate |
|------|-----------|--------------|-----------|
| `ncp-uart-nsw_6.5.5_115200.ota` | 6.5.5 | none (`nsw`) | 115200 |
| `ncp-uart-sw_6.7.10_115200.ota` | 6.7.10 | XON/XOFF (`sw`) | 115200 |
| `ncp-uart-sw_6.10.9_115200.ota` | 6.10.9 | XON/XOFF (`sw`) | 115200 |
| `ncp-uart-sw_7.3.1.0_115200.ota` | 7.3.1.0 | XON/XOFF (`sw`) | 115200 |
| `ncp-uart-sw-7.4.3.0_115200.ota` | 7.4.3.0 | XON/XOFF (`sw`) | 115200 |
| `ncp-uart-sw-7.4.5.0_115200.ota` | 7.4.5.0 | XON/XOFF (`sw`) | 115200 |
| `ncp_uart_sw-9.1.2.0_115200.ota` | 9.1.2.0 | XON/XOFF (`sw`) | 115200 |

---

## Which image to use

- **`ncp_uart_sw-9.1.2.0`** is the newest image. It uses XON/XOFF software flow control, so TX/RX wiring is enough — but its EZSP version is newer than most hosts support, so check the host side first.
- **`ncp-uart-sw-7.4.5.0`** is the safe default for the ZB-GW03: also XON/XOFF, and the EZSP version is supported by current ZHA / Zigbee2MQTT releases.
- **`ncp-uart-nsw_6.5.5`** is the only build without any flow control; keep it for links where XON/XOFF can not be used.
- The EZSP protocol version follows the EmberZNet SDK release. The host side (ZHA / `bellows`, Zigbee2MQTT / `zigbee-herdsman`) has to support that EZSP version, so check before crossing a major version, and keep the previous image around to roll back.

---

## Configuration

Configuration Parameter | Value
------------------------|------
Part | EFR32MG21A020F768IM32
Module | ZYZBP008 / SM-011
Stack | EmberZNet, NCP mode (EZSP)
Interface | UART, 8N1
Baudrate | 115200
TX | PB01
RX | PB00
CTS / RTS | PD03 / PD04 (not used by the images in this folder)
Protocol | EZSP (EmberZNet Serial Protocol)
Bootloader | Gecko Bootloader 1.9.1.xx (signed / secure boot)

---

## File name explained

`ncp-uart-sw-7.4.5.0_115200.ota`

| Field | Meaning |
|-------|---------|
| `ncp` | Zigbee coordinator / Node Co-Processor firmware |
| `uart` | UART interface |
| `sw` / `nsw` / `hw` | Software flow control (XON/XOFF) / no flow control / hardware flow control (RTS/CTS) |
| `7.4.5.0` | EmberZNet (and therefore EZSP) version |
| `115200` | UART baud rate |

---

## Firmware upgrade procedure

ZB-GW03 is a complete gateway, so the image is **not** written from a PC over a USB cable: the gateway firmware running on the ESP32 delivers it to the radio over the internal UART. The procedure is the same as for the OpenThread RCP images — see [`../ot-rcp/README.md`](../ot-rcp/README.md) for the details.

1. Stop everything that uses the radio (`otbr-agent`, the Home Assistant OTBR add-on, any serial passthrough).
2. Back up the Zigbee NVRAM if you want to keep the network — for EZSP images this can be done with the `bellows` NVRAM backup/restore tool.
3. Upload the chosen image through the gateway:
   - **Tasmota** — use the Zigbee firmware upload page of the web UI and select the `.ota` file.
   - **TCP serial passthrough** — map the ESP32 TCP ↔ UART bridge to a local serial port and send the file with an XMODEM (128-byte) sender.
4. Keep the bridge powered for the whole transfer. After the restart the coordinator runs the new firmware at 115200.

### Recovery

If an upload is interrupted, the radio stays in the Gecko Bootloader and does not run the application. The bootloader is still reachable over the same UART — resend the image. A signed image that fails signature verification is rejected the same way, so make sure you use the signed build from this folder.

---

## Switching between EZSP and OpenThread RCP

Both firmware families are published for this hardware, but they are not interchangeable at runtime:

- **EZSP** (this folder) — the radio is a Zigbee coordinator; Zigbee integrations (ZHA, Zigbee2MQTT, ...) work, Thread does not.
- **OpenThread RCP** ([`../ot-rcp`](../ot-rcp)) — the radio is a Thread radio co-processor; an OTBR host can use it, Zigbee does not work.

Flashing one replaces the other. NVM3 settings do not migrate between the two families, so switching back means re-commissioning the device (re-pairing Zigbee devices, or forming/joining the Thread network again).

---

## Abbreviations legend

* `ncp` = Node Co-Processor (Zigbee coordinator firmware in this folder)
* `rcp` = Radio Co-Processor (the OpenThread images in `../ot-rcp`)
* `ezsp` = EmberZNet Serial Protocol
* `s2` = EFR32 Series 2 (e.g. EFR32MG21)
* `uart` = UART interface
* `nsw` = no flow control
* `sw` = software flow control (XON/XOFF)
* `hw` = hardware flow control (RTS/CTS)
* `115200` = UART baud rate
