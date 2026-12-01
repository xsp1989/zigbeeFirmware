# OpenThread RCP (Radio Co-Processor) Firmware
for the **ZB-GW03** Zigbee bridge (ZYZBP008 / SM-011 module) — Silicon Labs EFR32MG21

⚠️ **Warning!** Flashing custom firmware may void your warranty. Use at your own risk.

This firmware **replaces** the Zigbee (EZSP) coordinator firmware. After flashing, the radio no longer speaks EZSP and cannot be used as a Zigbee coordinator until EZSP firmware is flashed back.

---

## Compatible hardware

Targets the **ZB-GW03 v1.4** Zigbee bridge: an ESP32 based Ethernet gateway whose radio is the **ZYZBP008** (or **SM-011**) module, Silicon Labs **EFR32MG21A020F768IM32**.

![ZB-GW03 v1.4](https://github.com/xsp1989/zigbeeFirmware/blob/master/Pic/zb-gw03-v1_4-front.jpg)

This folder targets the **ZB-GW03 gateway only**. The image is the **signed** variant, matching the signed Gecko Bootloader (1.9.1.xx) these bridges ship with.

The Zigbee (EZSP) images for the same gateway are in [`../EZSP`](../EZSP); the two families are not interchangeable at runtime.

The USB dongle products (ZB-GW04 and similar) use their own firmware folder and a **different upgrade procedure** — the images and the flashing steps are not interchangeable.

Note that on ZB-GW03 the radio UART is wired to the on-board ESP32, **not** to a USB connector: the board has no USB-UART bridge and no USB CDC interface, so the radio is reached through the gateway, not by plugging the bridge into a PC.

---

## Firmware in this folder

| File | Stack | Baud rate | Flow control |
|------|-------|-----------|--------------|
| `ot-rcp-nsw_2.7.3.0_230400.ota` | OpenThread SDK 2.7.3.0, RCP mode | 230400 | none (`nsw`) |

---

## Configuration

Configuration Parameter | Value
------------------------|------
Part | EFR32MG21A020F768IM32
Module | ZYZBP008 / SM-011
Stack | OpenThread, RCP mode (no Thread stack on the radio)
Interface | UART, 8N1
Baudrate | 230400
TX | PB01
RX | PB00
CTS / RTS | Not used in this build
Protocol | Spinel over HDLC
Bootloader | Gecko Bootloader 1.9.1.xx (signed / secure boot)

#### Notes
- Uses the **Spinel** protocol instead of EZSP.
- The radio only provides the 802.15.4 radio and a partial Thread stack; the full Thread stack runs on the host (`otbr-agent`).
- Thread version and feature set follow the OpenThread SDK 2.7.3.0 release; Thread 1.4 features additionally depend on the host OTBR version and the RCP build configuration.
- The 230400 baud rate is what the firmware is compiled with. Whatever talks to the radio — the ESP32 host firmware, or the OTBR host — must be configured for 230400 as well.

---

## File name explained

`ot-rcp-nsw_2.7.3.0_230400.ota`

| Field | Meaning |
|-------|---------|
| `ot-rcp` | OpenThread Radio Co-Processor firmware |
| `nsw` | No flow control (neither XON/XOFF nor RTS/CTS) |
| `2.7.3.0` | Silicon Labs OpenThread SDK version |
| `230400` | UART baud rate |

---

## Host side

The RCP is useless on its own: a host must run the Thread stack and talk Spinel to it over UART. Typical setups:

- Home Assistant with the **OpenThread Border Router** add-on
- `ot-br-posix` on Linux / Raspberry Pi
- Any Matter / Thread controller that supports an external RCP

Because the radio UART is wired to the ESP32 inside the bridge, the UART has to be exposed to the OTBR host — Tasmota's TCP serial bridge, or any serial-over-TCP passthrough firmware on the ESP32, plus a PTY on the host:

```
socat pty,link=/dev/ttyRCP,raw,echo=0 tcp:<bridge-ip>:<port>
otbr-agent -I wpan0 -B eth0 --radio-url spinel+hdlc+uart:///dev/ttyRCP
```

This build has no flow control (`nsw`), so a short, wired network path between the bridge and the OTBR host is preferable; a lossy or high-latency link shows up as Spinel retries and an unstable Thread network.

---

## Firmware upgrade procedure

### Prerequisites

- Stop everything that uses the radio: `otbr-agent`, the Home Assistant OTBR add-on, any serial passthrough.
- Back up the current firmware / NVM3 if you may want to return to the previous state.
- Keep the bridge powered and on a stable link for the whole transfer — an interrupted upload leaves the radio in the bootloader until a valid image is uploaded again.

### Flashing

ZB-GW03 is a complete gateway, so the image is **not** written from a PC over a USB cable: the gateway firmware running on the ESP32 delivers it to the radio over the internal UART. Two ways are known to work.

#### Option A — Tasmota web UI (recommended)

1. Open the web UI of the Tasmota firmware running on the bridge.
2. Go to the Zigbee firmware upload page (present when Tasmota is built with Zigbee support).
3. Select `ot-rcp-nsw_2.7.3.0_230400.ota` and start the upload, then wait for it to report success.

Tasmota stops the radio, activates the Gecko Bootloader, transfers the image with XMODEM (128-byte) over the internal UART and restarts the radio.

#### Option B — TCP serial passthrough

1. Put the radio into the Gecko Bootloader. The passthrough firmware must be able to drive the radio's bootloader activation and reset lines; if a previous upload was interrupted, the radio is already sitting in the bootloader and this step is not needed.
2. Enable the TCP ↔ UART bridge on the ESP32 (Tasmota `TCPStart`, ESPHome `stream_server`, or the vendor passthrough firmware).
3. On the PC, map the TCP stream to a local serial port:

   ```
   socat pty,link=/dev/ttyRCP,raw,echo=0 tcp:<bridge-ip>:<port>
   ```

4. Send the file to `/dev/ttyRCP` with an XMODEM (128-byte) sender, or with a flasher tool that accepts a `socket://<bridge-ip>:<port>` URL.

Either way, the radio runs the new application at the baud rate compiled into it — 230400 — so the gateway and the OTBR host must use 230400 to talk to it afterwards.

### Recovery

If an upload is interrupted, the radio stays in the Gecko Bootloader and does not run the application. The bootloader is still reachable over the same UART — resend the image (Option A, or Option B without the activation step). A signed image that fails signature verification is rejected the same way, so make sure you use the signed build from this folder.

With Option B, the bootloader verifies the image and starts the application once the transfer completes. If it stays in the bootloader menu instead, send `2` (run) or reset the radio.

### After flashing

- Start the host stack and check that the RCP answers, e.g. `ot-ctl state`, `ot-ctl rcp version`.
- On a fresh RCP, form or join a Thread network again — the Thread dataset lives on the host, so it is not carried over from the Zigbee firmware.

### Returning to Zigbee

Flash any EZSP image from [`../EZSP`](../EZSP) the same way (e.g. `../EZSP/ncp-uart-sw-7.4.5.0_115200.ota`). Zigbee NVM3 data and Thread settings do not migrate between the two firmware families, so expect to re-commission the device.

---

## Abbreviations legend

* `rcp` = Radio Co-Processor (radio only, no full stack on the device)
* `ncp` = Node Co-Processor (Zigbee coordinator firmware — the EZSP images in [`../EZSP`](../EZSP), not this one)
* `ot` = OpenThread
* `spinel` = OpenThread host/radio serial protocol
* `hdlc` = HDLC framing used by Spinel over UART
* `s2` = EFR32 Series 2 (e.g. EFR32MG21)
* `uart` = UART interface
* `nsw` = no flow control
* `sw` = software flow control (XON/XOFF)
* `hw` = hardware flow control (RTS/CTS)
* `115200` / `230400` / `460800` = UART baud rate
* `otbr` = OpenThread Border Router

---

## Versions and changelog

#### 2.7.3.0 (OpenThread SDK 2.7.3.0, RCP)
- First OpenThread RCP release for the ZB-GW03 (ZYZBP008 / SM-011) signed hardware.
- UART 230400 8N1, no flow control, TX `PB01`, RX `PB00`.
- Signed and encrypted image for Gecko Bootloader 1.9.1.xx.
