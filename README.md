# OpenCore-Kernel-0.31

# OpenCore-Kernel (OCK)

**OpenCore-Kernel** is a lightweight, modular, and open-source kernel written from scratch in C and Assembly. It is designed for educational purposes, system experimentation, and as a foundation for building custom operating systems.

---

## Features

- **Multiboot-compliant** (boots with GRUB)
- **Custom shell** with built-in commands
- **Feather** – A minimal text editor (with Ctrl+O save support)
- **ELF loader** – Load and execute ELF binaries
- **Keyboard interrupt handler** – Full keyboard support
- **Hardware cursor** – VGA text-mode display
- **Basic filesystem** (OpenFS)
- **Lightweight** – Runs in QEMU with just 128 MB RAM

---

## Commands

| Command | Description |
|---------|-------------|
| `help`   | Show available commands |
| `clear`  | Clear the screen |
| `doey`   | Permission system (simulated) |
| `feather`| Open the Feather text editor |
| `boxie`  | Simple file manager |
| `sdisk`  | Show disk information |
| `exit`   | Exit the shell |

---

## How to build

```bash
# Assemble bootloader
nasm -f elf32 boot.S -o boot.o

# Compile kernel
gcc -m32 -ffreestanding -c kernel.c -o kernel.o

# Assemble interrupt handlers
nasm -f elf32 isr.asm -o isr.o

# Link everything
ld -m elf_i386 -T link.ld -o kernel.bin boot.o kernel.o isr.o
