# QardioBase 2 (B200) hardware, read from the FCC internal photos

**Source:** [FCC internal photos, 2ABF2-888BAS2, doc 3551072](https://fccid.io/2ABF2-888BAS2/Internal-Photos/Internal-photos-3551072)
(9 pages, 2017 test sample), viewed 2026-12-22. The photos are low resolution,
and a retail unit may differ. Confirm every part on a real board.

**There is no single Wi-Fi + BLE chip and no ESP32.** The main board carries two
separate radio modules plus a separate large chip that is probably the main MCU.

## Parts

| Part | What the photos show | Confidence |
|---|---|---|
| Main board | Silkscreen `BS300 MAIN PCB`, 2017; LED matrix on the front | High |
| Wi-Fi module | `longsys`, label `WiFi IOE Module`, about 16 x 30 mm, U.FL connector | High |
| Wi-Fi chip | Marking reads as Qualcomm `QCA4010` | High: blurry, but matches the module below |
| Wi-Fi module model | Longsys LTM3210 (same chip, size and 2 MB flash) | Likely; model number not visible |
| Wi-Fi module flash | GigaDevice `25Q16C`, 8-pin SPI NOR, 16 Mbit (2 MB) | High |
| BLE module | Silkscreen `BTA-C1000-2`, `PCB-133-3`: EnzyTek BTA-C1000 | High |
| BLE chip | CSR1000, with 512 Kbit (64 KB) EEPROM | From the module manual; chip is under a sticker |
| Main MCU | Large QFP beside the LED matrix, marking unreadable | **Unknown; probably TI MSP430, see below** |
| Rear chips | Four QFPs behind the LED matrix, probably LED drivers | Unread |
| USB board | `PC17H007`, `BS300 USB`, 2017.05.10: micro-USB, a switch, four wires | High |

### Why the main MCU is probably an MSP430

This is inference, not a reading:

- Beside the BLE module is an unpopulated 2x7 (14-pin) header. That is the
  standard TI MSP430 JTAG header size.
- Its blurred label, and those of several nearby test points, look like they
  start with `MSP_`.

Not established: which chip runs the scale logic, and which one receives the BLE
OTA data.

## Debug and dump access

**Main board**

- Unpopulated 14-pin header, possibly MSP430 JTAG.
- Labelled test points on the rear, including what look like TX/RX pairs.

**Wi-Fi module**, if it is an LTM3210
([manual](https://manualmachine.com/longsys/ltm3210/16037484-user-manual)):

| Pins | Function |
|---|---|
| 38 / 39 | Debug UART0 TX / RX |
| 2 / 3 | High-speed UART1 RX / TX |
| 26 / 27 | USB D+ / D- (manufacturing test) |
| 30 | SPI flash chip select |
| 19 | Module reset, active low |

The SPI flash is a standard 8-pin part under the module's shield can, so a clip
read needs the shield removed.

**BLE module** ([EnzyTek manual](https://fccid.io/2AABGBTAC1000/User-Manual/User-Manual-pdf-1978486)):
UART on J5 (TX) / J6 (RX), SPI on J13 MISO, J14 MOSI, J15 CSB, J16 CLK.

**Micro-USB port: almost certainly charge-only.** On page 2 of the photos, four
wires leave the USB board. Two are labelled GND and USB5V. The traces from the
other two run to the power switch (SW1), not to the USB socket, so no wire is
left for USB data (D+/D-). The user manual also describes the cable only as a
charging cable. This is read from photos of a 2017 test sample; the plug-in test
in the plan would confirm it on a real unit.

## What this changes

- `esptool` and the ESP32 route do not apply.
- There may be **three separate firmware images**: main MCU, QCA4010, CSR1000.
- Dumping the Wi-Fi flash alone probably will not capture the weighing logic.
- If the MCU is an MSP430, a blown JTAG fuse/lock would block a normal dump.

## Next step

Open a unit and take a sharp photo of the large QFP on the LED side and of the
label next to the 14-pin header.
