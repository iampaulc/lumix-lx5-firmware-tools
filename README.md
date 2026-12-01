# Panasonic Lumix DMC-LX5 — Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, decryption, re-signing, and full **Ghidra MN103S C decompilation (13 535 functions / 575 941 lines of C)** for the **Panasonic Lumix DMC-LX5** (Venus Engine FHD (MN103S / AM33), µITRON RTOS) — powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **UPD Mode 2 Encryption Verified Bit-for-Bit**:
  - Stream cipher: **MT19937** + plaintext bit-parity index skip (same master key as DMC-TZ6 & DMC-FZ45).
  - MD5 verified (`@0x040`): `79a38a9f2577cf8fd42f8407aef67dca`.
  - Roundtrip verified: `SHA-256 = e59e88ac3a7ecce50a49a2c4775bf73410bfa523b0304188c00d27d86420b2a6`.
- **Full C Decompilation Included (`decompiled/lx5_program_all.c`)**:
  - `01_program.bin` mapped at exact SDRAM base **`0x77880000`** (`mn10300:LE:32:default`).
  - **13 535 functions** decompiled (**99.84% clean**, **575 941 lines of C**, ~13.90 MB) + searchable index (`decompiled/functions_index.txt`).
- **All 15 Partitions Extracted (`decrypted_partitions/`)**.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/lx5_program_all.c` | Full Ghidra 12.2 C decompilation of `01_program.bin` (`@0x77880000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all functions |
| `decrypted_partitions/` | All 15 extracted partitions + `partitions.json` |
| `LX5__V20.bin` / `LX5__V20_DECRYPTED.bin` | Official & decrypted v2.01 firmware images |
| `LX5_MODDING_BLUEPRINT.md` | Partition table, SDRAM base, service files, RAW/AVCHD & OSD targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs info LX5__V20.bin
node lumix_fw_tool.mjs decrypt LX5__V20.bin LX5__V20_DECRYPTED.bin
node lumix_fw_tool.mjs scan LX5__V20_DECRYPTED.bin
node lumix_fw_tool.mjs unpack LX5__V20_DECRYPTED.bin decrypted_partitions
```
