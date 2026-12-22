# QardioBase 2 schematics: search results

**Searched:** 2026-12-22. **Result:** no public schematic, block diagram or
service manual found for the QardioBase 2 (B200).

## Where a schematic exists, and why we can't read it

Qardio filed a schematic with the FCC under ID
[2ABF2-888BAS2](https://fccid.io/2ABF2-888BAS2), but its
[confidentiality letter](https://fccid.io/2ABF2-888BAS2/Letter/Confidentiality-Letter-3551075)
requested long-term confidentiality for the schematics, block diagrams and
operational descriptions. fccid.io lists these as metadata only, with no file.

| Exhibit | Size | Public? |
|---|---|---|
| Schematic | 497.5 KB | No |
| Block Diagram | 197.1 KB | No |
| Operational Description | 52.8 KB | No |
| Operational Description WIFI | 214.3 KB | No |
| [Internal photos](https://fccid.io/2ABF2-888BAS2/Internal-Photos/Internal-photos-3551072) (9 pages) | 816.8 KB | **Yes** |
| [Test report](https://fccid.io/2ABF2-888BAS2/Test-Report/Test-Report-3551080) | 2.9 MB | Yes |

The QardioBase X ([2ABF2-888BASX](https://fccid.io/2ABF2-888BASX/User-Manual/User-Manual-5936193))
schematic and block diagram are withheld too. Its internal photos are public.

Web searches for a teardown, repair guide, circuit diagram or service manual
for the B200 also found nothing.

## Hardware facts found along the way

From the FCC test report (it names no chipset; hardware and software versions
are given as "N/A"):

- Battery: lithium-ion polymer, model BP1050, 3.8 V. Charging: 5 V micro-USB.
- Antenna: dipole, 2.34 dBi peak.
- Wi-Fi: 802.11b/g/n, 2.4 GHz, HT20 and HT40, up to 150 Mbps.

*Inference, not confirmed:* HT40 support fits an ESP32 and argues against
20 MHz-only parts such as the ESP8266 or TI CC3200. It does not identify the
chip, since other Wi-Fi parts also support HT40.

From [sanchescom/qardiobase-ble](https://github.com/sanchescom/qardiobase-ble/blob/HEAD/PROTOCOL.md)
(one B200 unit, firmware 2.04, software 2.55.x):

- BLE characteristic `4CFBA361-6520-4542-9C36-B0E4AB0BF5EC` is described as the
  firmware OTA data channel. **Do not write to it**: the format is unknown.
- Opcode `09` on the main stream characteristic is described as firmware info
  (seen in the app, not exercised).

## Next step

Read the chip markings from the FCC internal photos. They have **not** been
viewed yet: fccid.io shows automated downloads a security check, so the PDF has
to be saved from a normal browser. If the markings are not legible, photograph
the board in a real unit and trace the relevant nets (power, UART/SWD, flash,
load-cell ADC) into our own partial schematic.
