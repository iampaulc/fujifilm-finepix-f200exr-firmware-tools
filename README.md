# Fujifilm FinePix F200EXR - Firmware Tools & Ghidra Decompilation

Companion repository for **Fujifilm FinePix F200EXR** firmware (v1.20 / internal v1.32, `FPUPDATE.DAT`, Type 3 XOR 0xFF).

## Repository Structure

- `FPUPDATE.DAT` - Original Fujifilm firmware update container (SHA-256: `fc910d895f2a565a5c77aeba7ec41c821047a602491efa18b109316fae8115ed`, 100% bit-for-bit unpack/repack roundtrip verified)
- `extracted/payload_decrypted.bin` - Decrypted firmware payload (`ARM:LE:32:v5t`, 13,304,208 bytes)
- `decompiled/` - Full Ghidra 12.2 headless C decompilation (15,491 functions)
  - `program_all.c` - Decompiled C source
  - `functions_index.txt` - Function address & name index

## Toolkit

Unpacked and analyzed using [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware).
