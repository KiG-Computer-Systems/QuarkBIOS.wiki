Welcome to the QuarkBIOS wiki!

# QuarkBIOS Wiki

Welcome to the **QuarkBIOS** Wiki!  
QuarkBIOS is an open-source experimental Legacy BIOS and bootloader project for x86 / x86-64 platforms. It implements 16-bit real-mode boot code and focuses on classic BIOS functionality: CPU initialization, hardware services, interrupt handling, and handoff to higher-stage loaders or kernels.

This Wiki provides in-depth documentation, design notes, and tutorials for contributors and researchers.

---
## Contents
- [Architecture Overview](Architecture-Overview)
- [Build & Run](Build-and-Run)
- [Interrupt Services](Interrupt-Services)
- [Boot Process](Boot-Process)
- [Development Roadmap](Development-Roadmap)
- [Contribution Guide](Contribution-Guide)

# Architecture Overview

QuarkBIOS is designed to replicate the minimal functionality of a classic IBM PC BIOS.

## Core Components
- **Real Mode Initialization**  
  Sets up segment registers, stack, and clears the direction flag.
- **Interrupt Vector Table (IVT)**  
  Provides handlers for INT 10h (video), INT 13h (disk), INT 16h (keyboard).
- **POST Emulation**  
  Basic hardware checks and screen output.
- **Bootloader Integration**  
  Reads sectors from disk and transfers control to higher-stage loaders.

## Memory Layout
- `0x0000:0000` — IVT (256 vectors)
- `0x07C0:0000` — Bootloader (MBR)
- `0x0000:8000` — QuarkBIOS UI and code
- `0xB800:0000` — VGA text buffer (80x25)

## Design Philosophy
- Minimalism: implement only essential BIOS services.
- Transparency: every step documented, no "magic" code.
- Educational: comments and docs explain architecture for learners.

# Build and Run

## Requirements
- NASM (Netwide Assembler)
- QEMU (Quick Emulator)
- Optional: GNU Make

## Build Instructions
```bash
nasm -f bin src/bootloader.asm -o build/boot.bin
nasm -f bin src/bios_ui.asm -o build/bios.bin
```

## Create disk image
dd if=/dev/zero of=disk.img bs=512 count=2880
dd if=build/boot.bin of=disk.img conv=notrunc
dd if=build/bios.bin of=disk.img bs=512 seek=1 conv=notrunc

## Run in QEMU
```
qemu-system-i386 -drive format=raw,file=disk.img
```

---

## 4. Interrupt Services
```markdown
# Interrupt Services

QuarkBIOS implements a minimal subset of BIOS interrupts:

- **INT 10h (Video Services)**  
  - Set text mode (80x25, 16 colors)
  - Print characters to screen
- **INT 13h (Disk Services)**  
  - Read sectors from disk (CHS addressing)
- **INT 16h (Keyboard Services)**  
  - Wait for keypress
  - Return scan code and ASCII

Future plans include expanding INT 13h for LBA support and INT 14h for serial I/O.

# Boot Process

1. **Stage 0 (MBR)**  
   - Located at LBA0 (sector 0).
   - Initializes segments, stack, and loads QuarkBIOS from LBA1+.

2. **Stage 1 (QuarkBIOS)**  
   - Runs at `0000:8000`.
   - Sets up IVT, video mode, and displays UI.
   - Provides basic BIOS services.

3. **Stage 2 (Loader)**  
   - Reads kernel image (planned ELF support).
   - Switches to protected mode.

4. **Stage 3 (Kernel)**  
   - Executes higher-level OS code.

# Development Roadmap

- [x] Minimal BIOS with IVT
- [x] VGA text UI
- [x] Disk read via INT 13h
- [ ] POST emulation
- [ ] Protected mode transition
- [ ] ELF kernel loader
- [ ] Serial debug output
- [ ] Comprehensive documentation

# Contribution Guide

See [CONTRIBUTING.md](../blob/main/CONTRIBUTING.md) for detailed rules.

## Quick Summary
- Fork the repo
- Create a feature branch
- Make changes with clear comments
- Test in QEMU
- Submit a Pull Request

All contributions are licensed under GPLv3.