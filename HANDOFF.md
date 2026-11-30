# Session Handoff — Panasonic Lumix DMC-LX5

Point any AI agent or developer to `HANDOFF.md` + `LX5_MODDING_BLUEPRINT.md`.

## Verified State
- **Bit-for-Bit Decryption & Re-signing**: Verified via `lumix_fw_tool.mjs` (SHA-256: `e59e88ac3a7ecce50a49a2c4775bf73410bfa523b0304188c00d27d86420b2a6`).
- **Extracted Partitions**: All **15 partitions** in `decrypted_partitions/`.
- **Full C Decompilation**: **13 535 functions** (99.84% clean, 575 941 lines) in `decompiled/lx5_program_all.c` + `decompiled/functions_index.txt` (base VMA `0x77880000`).

## Quick Commands
```bash
node lumix_fw_tool.mjs info LX5__V20.bin
node lumix_fw_tool.mjs decrypt LX5__V20.bin LX5__V20_DECRYPTED.bin
node lumix_fw_tool.mjs scan LX5__V20_DECRYPTED.bin
node lumix_fw_tool.mjs unpack LX5__V20_DECRYPTED.bin decrypted_partitions
node lumix_fw_tool.mjs repack LX5__V20_DECRYPTED.bin decrypted_partitions LX5_MOD_DEC.bin
node lumix_fw_tool.mjs encrypt LX5_MOD_DEC.bin LX5_CUSTOM.bin --version 9.99
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/01_program.bin lx5_program.elf auto
```
