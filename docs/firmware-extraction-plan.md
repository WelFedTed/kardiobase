# QardioBase 2 — Firmware Extraction & Re-deploy Plan

**Status:** Research / planning draft
**Date:** 2026-12-21
**Context:** Qardio (the vendor) is defunct and the QardioBase 2 no longer functions
against its cloud/app. This is right-to-repair work on hardware you own: the goal
is to get the scale weighing again, ideally with a local/BLE path that needs no
Qardio servers.

> ⚠️ This is a *plan*, not a verified procedure. Several hardware facts below are
> inferred from public teardowns/FCC filings and community reverse engineering,
> and must be confirmed by physically opening **your** unit before you risk a
> flash. Dumping and reflashing firmware can permanently brick the device if the
> MCU, protection fuses, or recovery path differ from what's assumed here. Make a
> full backup dump before writing anything.

---

## 1. What we actually know (sourced)

### 1.1 Model / regulatory
- Device: **QardioBase 2**, model **B200** (variants B200-IVB, B200-IAW). The
  original QardioBase is **B100**.
- FCC ID **2ABF2-888BAS2** ("QardioBase 2 with BT/WIFI function"), applicant
  Qardio, Inc. Equipment class **DTS** (part 15C), **2402–2480 MHz**, with 20 MHz
  and 40 MHz bandwidth modes.
  - Interpretation: a single 2.4 GHz radio subsystem doing **BLE** (advertising/
    GATT) **and 802.11b/g/n Wi-Fi** (40 MHz BW ⇒ 802.11n). SAR filed for an
    ankle/extremity exposure, consistent with a floor scale.
- Rechargeable battery (unlike the original's AAA cells), capacitive touch, and
  the body-composition (impedance) electrodes in the foot plate.

### 1.2 FCC exhibits that matter
The filing includes **Block Diagram**, **Schematic**, **Operational Description**,
and **Operational Description WIFI** — but all four are marked *confidential /
metadata only*, so they are **not** publicly readable. The **Internal Photos** and
**External Photos** exhibits *are* public (as PDFs) and are the best free way to
read chip markings without opening your own unit.

- Internal photos: `fccid.io/2ABF2-888BAS2` → "Internal Photos" (doc 3551072).
- Original QardioBase internal photos (for comparison): FCC ID `2ABF2-888BASE`.

### 1.3 The silicon is NOT publicly pinned down yet
No public teardown text, FCC page, or community doc I found names the exact
MCU/SoC or Wi-Fi part. **Identifying the main chip is the first physical task.**
Given the single-chip 2.4 GHz BLE+Wi-Fi combo and the era (2017), the realistic
candidates to check the markings against are:
- An **ESP32** (Wi-Fi + BLE combo, Tensilica) — very common for this exact
  feature set and era.
- A **Nordic nRF52** (BLE) paired with a separate Wi-Fi module.
- A Realtek / other combo Wi-Fi+BT part with a separate sensor MCU.

Do not assume — read the markings off the board and confirm. The choice of chip
determines *every* later step (debug interface, dump method, toolchain).

### 1.4 The BLE protocol is already reverse-engineered (big head start)
The community has working, clean-room BLE handlers for the B200, derived from the
last official Android app (**2.5.1**). This matters enormously: **you may not need
to touch the firmware at all to get weight readings working.**

From the openScale PR #1557 and LibreBase project:
- Transport: **BLE**, one connection at a time; the phone holds the connection
  during config/reset; operations time out after ~10 s.
- Reports **weight + impedance**, plus body fat / water / skeletal muscle / bone
  when it recognizes the user. B200 stamps each result with a Unix timestamp in
  the result id; B100 sends no id/time.
- Supports user profiles (name ≤6 lowercase alnum, height, birthday, sex, unit),
  guest weigh-ins (held ~30 s), time sync, battery level, and a **Device
  Information** service exposing **model, firmware revision, software revision**.
- Wi-Fi config characteristic returns SSID + passkey *in cleartext*.
- A reset op wipes users + Wi-Fi and restores defaults; an "experimental legacy
  reset" exists for firmware **< 1.8**.

Implication: the scale's local BLE stack is intact and documented. If your unit
"no longer works" only because the **Qardio app / cloud / Wi-Fi sync** is dead,
the hardware itself may be fine and recoverable **without reflashing** (see
Track A).

---

## 2. First: decide whether you even need to reflash

"The product no longer works" can mean several very different things. Diagnose
before you open anything:

| Symptom | Likely cause | Fix track |
|---|---|---|
| Powers on, weighs, but app won't set up / sync | Dead Qardio cloud + app depends on it | **Track A** (local BLE client) — no flashing |
| Powers on but stuck trying to reach Wi-Fi/cloud, won't complete setup | Cloud onboarding dependency | Track A, maybe a factory reset |
| Dead / won't charge / no boot | Battery or power hardware | Hardware repair first, not firmware |
| Boots but bricked by a half-finished OTA | Corrupt firmware | **Track B/C** (reflash) |
| Works but you want it fully local/offline forever | Feature goal | Track A now; Track B/C optional |

**Recommendation:** attempt **Track A first**. It is reversible, needs no
disassembly, and the protocol is already mapped. Only escalate to firmware
extraction/reflash (Tracks B–D) if Track A can't bring the scale back.

---

## 3. Track A — Revive via a local BLE client (no flashing) ★ start here

Goal: talk to the scale directly over BLE with an open-source client, bypassing
Qardio's dead app and cloud entirely.

1. **Confirm it advertises.** Use `nRF Connect` (iOS/Android) or `bluetoothctl`/
   `bleak` (Linux/desktop) to scan. Confirm the device appears and connects, and
   read the **Device Information** service → note the **firmware revision** (this
   tells you whether you're <1.8 for the legacy reset, and is a key fact for any
   later flashing).
2. **Use an existing client:**
   - **openScale** (Android) — PR #1557 adds QardioBase/B200 support.
   - **LibreBase** (Apple/Swift ecosystem) — has a verified-working B200 handler.
   Pair, add your profile, and take a weigh-in. If weight + impedance come
   through, the scale is alive and the only thing that died was Qardio's cloud.
3. **If setup is blocked by a stale Wi-Fi/cloud state:** try the protocol's reset
   (or the legacy reset if fw <1.8) via these clients to clear old users + Wi-Fi,
   then re-add a profile locally. Note: reset returns Wi-Fi creds in cleartext —
   don't paste logs publicly.
4. **Capture your own ground-truth** (optional but recommended before any
   flashing): sniff the BLE traffic between the scale and openScale/LibreBase with
   an nRF52840 dongle + Wireshark (Nordic sniffer) or Android's HCI snoop log, so
   you have a known-good protocol trace of *your* firmware version.

**If Track A fully restores function, stop here** and treat Tracks B–D as optional
"modify firmware" future work. Document what worked in this repo.

---

## 3.5 Can the micro-USB port be used for firmware? (check before opening)

The B200's micro-USB port is documented only as a **charging** port. Nothing
public shows it carrying data, so assume charge-only until tested. It costs two
minutes to find out, and if it *does* carry data it could let us dump/flash
**without opening the case**.

**Test (use a known data-capable cable — many micro-USB cables are charge-only):**
- **Windows:** open Device Manager, plug the scale in, watch for a new
  *Ports (COM & LPT)* entry or an *Unknown USB Device*.
- **Linux:** run `dmesg -w` (or `lsusb` before/after) and plug in.
- **macOS:** `ioreg -p IOUSB` or System Information → USB.

**How to read the result:**
| What appears | Meaning | Next step |
|---|---|---|
| Nothing at all | Charge-only: D+/D− not wired to the MCU | Use internal UART/SWD (Track B) |
| CH340 / CP210x / FTDI COM port | USB-serial bridge to the MCU UART | Try `esptool.py` / serial bootloader over USB |
| DFU / vendor-specific device | Native USB bootloader on the MCU | Identify VID:PID, look for DFU tooling |

Note: a charge-only result from outside doesn't rule out unpopulated USB data
pads on the PCB — only opening the case (Track B) settles that.

---

## 4. Track B — Identify the hardware & debug ports (prereq for any flashing)

Only needed if you must extract/modify firmware. Open the unit (expect clips +
screws under the feet/label; rechargeable pack inside).

1. **Photograph the PCB** (both sides, high-res) and **read every chip marking.**
   Identify: main MCU/SoC, Wi-Fi/BLE part, any external **flash** (SPI NOR, e.g.
   a Winbond `W25Qxx` 8-pin SOIC), the load-cell ADC (e.g. HX711-class), and the
   impedance front-end. Compare against the FCC internal photos first so you know
   what to expect.
2. **Find the debug/programming interface.** Look for labeled or obvious headers /
   test-point rows:
   - If **ESP32**: expose **UART** (TX/RX/GND, 3.3 V) for the bootloader + the
     strapping pins (GPIO0 to GND to enter download mode). JTAG pads may exist.
   - If **Nordic nRF52**: look for **SWD** (SWDIO/SWCLK/GND/VDD), often a 2×5 or
     tag-connect footprint.
   - Generic: any 4–6 pad row near the MCU is a candidate UART/SWD/JTAG.
3. **Identify an external SPI flash**, if present. On many combo designs the
   firmware/filesystem lives in an external SPI NOR that can be dumped **in-situ
   with a clip** (or desoldered and read in a programmer) *independently of the
   MCU's protection* — often the easiest, safest dump path.
4. **Record the firmware version** (from Track A's Device Info) and the chip's
   datasheet so you know the memory map, debug-protection fuses, and recovery
   mode.

Deliverable: a `docs/hardware.md` with annotated board photos, the chip BOM, and
the pinout of each debug port.

---

## 5. Track C — Extract (dump) the existing firmware

Pick the method that matches the hardware found in Track B. **Always dump first,
verify, and keep multiple copies before writing anything.**

- **A. External SPI flash dump (preferred if present):** SOIC-8 clip +
  `flashrom` on a CH341A / FT232H / Raspberry Pi. Dump, then dump again and
  `sha256sum` both — they must match. This usually sidesteps MCU readout
  protection.
- **B. ESP32 path:** connect UART, enter download mode (GPIO0→GND on reset), use
  `esptool.py read_flash 0x0 <size> fw.bin`. If flash encryption/secure boot
  eFuses are *not* burned, this gives a clean image. If they *are* burned, the
  dump is ciphertext and you keep the stock image as-is (don't try to defeat it —
  reflash the whole encrypted image only via the same path).
- **C. SWD/JTAG path (nRF52 / ARM):** OpenOCD + an ST-Link/J-Link/CMSIS-DAP.
  `dump_image fw.bin 0x0 <size>`. **Readout protection** (nRF `APPROTECT`, STM32
  `RDP`) will block reads; if set, you cannot non-destructively dump — fall back
  to method A, or accept that you can only *rewrite* a new image, not recover the
  stock one.
- **D. Last resort:** chip-off / BGA rework — out of scope for a first attempt.

**Checkpoint:** a verified `stock-firmware.bin` (with hashes), a note of the
memory layout, and whether the part is protected/encrypted. **Commit the hashes
and metadata — but see §8: do not commit Qardio's binary itself.**

---

## 6. Track D — Modify & re-deploy

Scope depends on what Track A already achieved and what's bricked:

1. **Minimal / most likely need: restore, not rewrite.** If the scale was merely
   bricked by a bad OTA, reflash the **verified stock dump** back via the same
   interface used to read it (Track C). This is the lowest-risk "re-deploy."
2. **Un-brick with vendor images:** check whether the last official app bundle or
   its OTA cache contains the firmware blob (the app is 2.5.1; the Device Info
   service reports the current rev). An OTA image recovered from the app can be
   re-pushed, but **only if you understand the update transport** (see below).
3. **Custom firmware (biggest effort, optional):** if you want a fully
   independent scale, you'd rewrite the application:
   - ESP32 ⇒ ESP-IDF / Arduino; nRF52 ⇒ nRF Connect SDK / Zephyr.
   - Re-implement: load-cell ADC read + calibration, the impedance/body-comp
     front-end, and a **BLE GATT server matching the documented QardioBase
     services** so openScale/LibreBase keep working unchanged. Drop Wi-Fi/cloud.
   - This requires the Track C dump to understand pin assignments and
     calibration constants, or full reverse engineering of the board.
4. **Understand the OTA/update path before trusting it.** Qardio's own update was
   app-driven over BLE (and/or Wi-Fi). The protocol docs mention firmware
   versions and a `<1.8` legacy quirk but **do not document the OTA characteristic
   itself** — that still needs reverse engineering (from the 2.5.1 app or a BLE
   sniff of an update) if you intend to push images over BLE rather than via the
   wired debug port. Safer first re-deploy is always the **wired** path.

**Golden rules for re-deploy:** keep the stock dump untouched; change one thing at
a time; keep the wired recovery interface connected while testing; confirm you can
re-flash the stock image back *before* you flash anything custom.

---

## 7. Recommended sequence (TL;DR)

1. **Track A** — scan + connect with openScale/LibreBase; read firmware rev; try a
   reset. *If the scale weighs again, you're done (modify-firmware becomes
   optional).*
2. If still dead → **Track B** — open it, ID the MCU + any SPI flash, find
   UART/SWD/JTAG, write `docs/hardware.md`.
3. **Track C** — dump stock firmware (SPI-clip first choice), verify hashes, note
   protection/encryption.
4. **Track D** — reflash stock to un-brick; only then attempt vendor-OTA or custom
   firmware, always keeping the wired recovery path.

---

## 8. Legal / safety / repo hygiene

- **Right to repair:** you own the units and the vendor is defunct; dumping and
  reflashing your own device for repair/interoperability is the intended use case.
- **Do not commit Qardio's copyrighted binaries** (stock dumps, OTA blobs, the
  decompiled app) to this public repo. Keep those **local**; commit only hashes,
  memory maps, pinouts, and *your own* code/notes. Keep a private backup of the
  stock dump off the device.
- **Don't publish secrets:** the Wi-Fi config + reset paths expose SSID/passkey in
  cleartext — scrub logs and traces before committing.
- **Electrical safety:** work on battery, not mains; the load cells and Li-ion
  pack are fragile — avoid shorting the pack.
- **Credit the community:** openScale (PR #1557), LibreBase, and the FCC teardown
  photos did the hard protocol work; link them in anything you publish.

---

## 9. Open questions to resolve next

1. **Exact symptom** — which row of the §2 table matches your units? (decides
   everything)
2. **Main MCU/SoC + Wi-Fi part** — unknown publicly; read off the board (§4).
3. **External SPI flash present?** — determines the easy dump path.
4. **Debug protection / flash encryption state** — determines whether a
   non-destructive dump is even possible.
5. **Current firmware revision** — from the BLE Device Info service (get this via
   Track A even before opening the case).

---

## 10. Sources

- FCC filing (QardioBase 2, 2ABF2-888BAS2), internal photos & exhibit list —
  <https://fccid.io/2ABF2-888BAS2>
- Internal photos exhibit — <https://fccid.io/2ABF2-888BAS2/Internal-Photos/Internal-photos-3551072>
- Original QardioBase (2ABF2-888BASE) teardown photos — <https://fccid.io/2ABF2-888BASE/Internal-Photos/Internal-photo-2752899>
- openScale QardioBase / QardioBase 2 support (protocol, PR #1557) —
  <https://github.com/oliexdev/openScale/pull/1557>
- LibreBase (verified-working B200 handler, issues #42 / #48) —
  <https://github.com/stormychel/LibreBase>
- Qardio official firmware-update help (historical) —
  <https://support.getqardio.com/hc/en-us/articles/115004851845-How-to-update-your-QardioBase-firmware>
