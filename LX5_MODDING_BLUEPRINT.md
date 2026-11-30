# Panasonic Lumix DMC-LX5 — Reverse Engineering & Modding Blueprint

## 1. Hardware & Encryption Summary

- **Camera**: Panasonic Lumix DMC-LX5
- **SoC / CPU**: Venus Engine FHD (MN103S / AM33) (`mn10300:LE:32:default`)
- **RTOS**: µITRON
- **Firmware**: `LX5__V20.bin` (v2.01, `16254464` bytes / `0xf80600`)
- **UPD Mode 2 Integrity**:
  - MD5 (`@0x040..0x04F`): `79a38a9f2577cf8fd42f8407aef67dca` (100% verified)
  - Bit-for-bit roundtrip SHA-256: `e59e88ac3a7ecce50a49a2c4775bf73410bfa523b0304188c00d27d86420b2a6`
- **SDRAM Load Address (VMA)**: `0x77880000`
- **Ghidra 12.2 C Decompilation**: **13 535 functions** (**99.84% clean**, 575 941 lines, 13.90 MB) in `decompiled/lx5_program_all.c`

---

## 2. Partition Table (15 Partitions)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `boot` | `0x600` | `0x4000` (16 KB) | `0x00000000` |
| `01` | `program` | `0x4600` | `0x558000` (5472 KB) | `0x00010000` |
| `02` | `storage` | `0x55c600` | `0x0` (0 KB) | `0x00600000` |
| `03` | `eep_ow_a` | `0x55c600` | `0x2000` (8 KB) | `0x00600000` |
| `04` | `eep_ow_b` | `0x55e600` | `0x2000` (8 KB) | `0x00604000` |
| `05` | `eep_adj` | `0x560600` | `0x3000` (12 KB) | `0x00608000` |
| `06` | `eep_fix` | `0x563600` | `0x5000` (20 KB) | `0x0060b000` |
| `07` | `history` | `0x568600` | `0x10000` (64 KB) | `0x00610000` |
| `08` | `opedata` | `0x578600` | `0x28000` (160 KB) | `0x00620000` |
| `09` | `osdover` | `0x5a0600` | `0x240000` (2304 KB) | `0x00648000` |
| `10` | `osddata` | `0x7e0600` | `0x200000` (2048 KB) | `0x00888000` |
| `11` | `packfile` | `0x9e0600` | `0x580000` (5632 KB) | `0x00aa4000` |
| `12` | `ninsho_fc1` | `0xf60600` | `0x4000` (16 KB) | `0x011b4000` |
| `13` | `ninsho_fc2` | `0xf64600` | `0x18000` (96 KB) | `0x011b8000` |
| `14` | `avchd_info` | `0xf7c600` | `0x4000` (16 KB) | `0x011d4000` |

---

## 3. Automated Firmware X-Ray (`lumix_fw_tool.mjs scan`)

```text
=== LUMIX FIRMWARE X-RAY: LX5 v2.01 ===
Partitions: 15
Program VMA (detected): 0x77880000
Free Code Cave (0xFF) : 0x546124..0x557fff (71.7 KB)
  DMC-          -> 0xff10:"DMC-LX5", 0x3c2958:"DMC-GF1"
  .upd          -> 0x400553:"A:\\LX5e.upd", 0x40055e:"A:\\LX5.upd"
  .AHX          -> 0x400567:"\\LX5.AHX", 0x400571:"\\LX5E.AHX"
  FIRMWARE.BIN  -> 0x3d2fc9:"B:\\FIRMWARE.BIN", 0x3d2fd9:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x3d2fab:"wB:\\ROMDATA.BIN", 0x3d2fba:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x39fe3b:"wB:\\SETUP.ADJ", 0x39fe49:"A:\\SETUP.ADJ"
  .RW2          -> 0x39df8f:".RW2", 0x3d85fa:".RW2", 0x3d8a0d:".RW2"
  .RAW          -> 0x39df95:".RAW", 0x3d8600:".RAW", 0x3d8a13:".RAW"
  AVCHD         -> 0x38ca88:"wAVCHD_ROOT", 0x38d16d:"w\\PRIVATE\\AVCHD", 0x38d174:"\\AVCHD"
OSD Magic / Battery   : 0x12345678 / lockout @ 0x104b94
```
