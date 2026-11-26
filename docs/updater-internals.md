# The updater, from inside the RTOS

Everything in `partial-updates.md` was found by reading and emulating the camera's own update code.
This doc records where that code lives and what it checks, so others can verify or extend it.

## Where the firmware lives

The decompressed image is a packed set of 89 files (`firmware-hash-chain.md`). The interesting ones:

| TOC index | Component | Notes |
|---|---|---|
| 0–65 | lens shading `.shb` | per-lens correction, selected by the 6-bit lens code |
| 68–76 | `img/data/*.bin` | the ISP parameter blocks (IMGP-updatable; see `partial-updates.md`) |
| 80 | **bootloader** | ~36 KB ARM stub; a Socionext *Stubby* loader (its strings include `[stubby]`, `(No security)`). No SD or update logic. |
| 84 | Linux boot | Stubby stage + Linux kernel + device tree. Linux runs on one core of the same SoC. |
| 86 | **main RTOS** | ~30 MB; contains the whole `HSK FW UPD` updater. The SoC is a Socionext Milbeaut (device-tree name SC2000-class; camera codename "Ludwig"). |
| 87 | **boot/power controller** | Cortex-M0 image (`CM0_BL0`): the first code to run at power-on. It brings up memory, picks the active boot partition and loads #80. ¹ |
| 88 | romfs | the Linux **initramfs** (root filesystem for the Linux side), not UI assets. ¹ |

**There is no independent recovery updater, but the main firmware is stored twice (A/B).** ¹
The updater runs inside the main RTOS (#86), and the bootloader can't read a card. But the update
does not overwrite the running copy: the writer (`str_if_write_fw_component`, `0x412f85e8` in M11
2.6.4) puts the RTOS, Linux and initramfs into eMMC partition 4 or 3, chosen by the current active
signature (`APP1` = `0x41505031` / `APP2` = `0x41505032`, both built in that function), and only
then does `change_active_fw_partition` (`0x4130bc54`) flip the signature to the new copy.

What that means:
- A power loss mid-write **most likely** leaves the previous firmware active. This is read from the
  code, not tested — and should not be tested.
- The service-menu item **"DEBUG Firmware Fallback"** (`str_if_switch_active_fw_partition`) switches
  back to the previous copy in one step — **but only if the camera still boots** far enough to reach
  that menu.
- There is **no automatic rollback**: a build that installs fine but crashes at start-up stays active.
  That's why `partial-updates.md` prefers IMGP edits (they never touch the RTOS) and why you keep a
  stock downgrade file on a card.

## Loading #86 for analysis

The RTOS is a raw ARM image. Its reset code sets the vector base to `0x41000000`
(`LDR r0,=0x41000000 ; MCR p15,0,r0,c12,c0,0`), so load it at that base. String references are
`MOVW`/`MOVT` pairs, not a literal pool. It disassembles cleanly as ARMv7-LE; a headless Ghidra
import at base `0x41000000` resolves the functions below.

## What the updater checks, in order

`HSK_FW_UPDATE_CheckFirmwareFile` runs before anything is written:

1. **Outer header** (`CheckFirmwareFileHeader`): magic `0x2e2caf3e`, header length ≥ 0x40, format word
   `0x10`, `file_size − header_len == payload_size`, end-of-header marker `0xd1d350c1` at `header_len−4`,
   and the payload **MD5** at `+0x18`. The header itself is not hashed.
2. **Decompress** the payload to the image (the hardware `Im_RAW` decoder first, with a "LIMIT OVER"
   error path and a software fallback). Uncompressed length must match.
3. **TOC header MD5** (`CheckFirmwareFileTOCHeader`): inner magic `0x70c4ead3`, table at `0x28`, data
   marker `0xda7ada7a`, and the MD5 of the file table.
4. **Every TOC entry MD5** (`CheckFirmwareFileTOCEntries`): the MD5 of each packed file.

Only if all of that passes does `UpdateDevice` branch on the bundle type (`partial-updates.md`) and
reach `*RUN UPDATE PROCESS*` / `str_if_write_fw_file`. **A corrupt payload is refused before any
write.** The remaining real risk is loss of power during the write of a full `CUST` image.

Version acceptance for `CUST` files is `CheckValidCustomerDeviceUpdate`, decompiled in
`partial-updates.md` (the `+0x34` "from" field is the downgrade lever).

## Emulating it (no camera)

Because the checks are ordinary functions, you can run them on a PC with a CPU emulator (Unicorn):
map #86 at `0x41000000`, point the function at a candidate file in emulated memory, and stub the few
OS calls (logging, timers, the MD5 helper if you prefer). This reproduces the camera's accept/reject
decision exactly, and mutation tests (corrupt a byte, confirm it now rejects) show the harness is
really exercising the check. Every result in `partial-updates.md` was emulated this way first and
then confirmed on the camera — recommended practice before any flash.

## Still open

- Whether the install-time path verifies anything beyond these MD5s (none was found; not proven).
- Whether lens shading correction also affects the DNG. (The `.shb` layout itself is now decoded:
  four Bayer planes of 39 × 26 gains in Q13 — 8192 = 1.0 — one block per estimated-aperture band;
  the zeros at the edges are padding, not data. ¹)
- `ltm.bin` behaviour (local-contrast / possible highlight-bloom lever) — under test.

---
¹ Thanks to **polygonfuture**, whose independent M11-P research (shared with us, Nov 2026) pointed to
the A/B partition scheme, the role of #87/#88 and the `.shb` layout. The A/B mechanism and the
`APP1`/`APP2` constants were re-checked in the M11 2.6.4 RTOS before writing this.
