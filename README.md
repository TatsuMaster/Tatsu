# Tatsu

Tatsu is a small 64-bit operating system, written from scratch. It runs on PCs with an x86_64 processor, under BIOS as well as UEFI, and on the Raspberry Pi 3, 4 and 5. Version 0.1.0 carries the code name “Rebirth”.

After starting, Tatsu greets you with a command prompt. From there you can explore the machine: what sits on the PCI bus and on USB, which drives are mounted, what the processor offers and which tasks are running. Files on hard disks, floppy disks and SD cards can be read and displayed.

## Contents of a Release

A release of Tatsu consists of the following files. Which ones you need depends on how you start.

<figure markdown="1" data-columns="194 212 75.46">

| File | Contents | Starts via |
|------|----------|------------|
| `Tatsu.iso` | image for CD and DVD | BIOS, UEFI |
| `Tatsu_v0.1.0_x86_64_floppy.img` | image of a 1.44 MB floppy disk | BIOS, UEFI |
| `Tatsu_v0.1.0_x86_64_hdd_mbr.zip` | hard disk image with MBR, 96 MB, to write to a hard disk or USB stick | BIOS, UEFI |
| `Tatsu_v0.1.0_x86_64_hdd_gpt.zip` | the same with GPT | BIOS, UEFI |
| `Tatsu_v0.1.0_x86_64.zip` | the files `EFI/BOOT/BOOTX64.EFI` and `tatsu/` to copy onto a FAT32 stick | UEFI |
| `Tatsu_v0.1.0_x86_64_pxe.zip` | the files for starting over the network | BIOS |
| `Tatsu_v0.1.0_aarch64.zip` | loader and kernel for the SD card of a Raspberry Pi 3, 4 or 5 | Raspberry Pi |
| `Tatsu_Handbuch_DE.pdf`, `Tatsu_UserManual_EN.pdf` | this manual in German and English | – |

<figcaption>The files of a release</figcaption>
</figure>

All media carry the same ramdisk `ramfs.img`. It contains one file, `FeatureSet.md`, which lists everything this version can do. The Raspberry Pi firmware is not part of the release; the Tatsu SD-Writer downloads it itself while writing the card. Every ZIP file also contains the folder `licenses` with the licence texts, see the appendix “Licences”.

## System Requirements

### PC with x86_64

- **Processor:** a 64-bit processor from Intel or AMD with SSE2. On a 32-bit processor Tatsu stops during start with “No 64-Bit CPU found”. If the processor supports the NX bit, Tatsu uses it to protect the stacks of its tasks.
- **Firmware:** a classic BIOS or UEFI. Under UEFI, Secure Boot must be switched off; the loader is not signed.
- **Memory:** after starting via BIOS a contiguous region of 64 MB, via UEFI at least 96 MB.
- **Graphics:** any card supporting VESA VBE 3.0 (BIOS), or under UEFI a linear frame buffer. Tatsu drives the graphics adapters of QEMU and VirtualBox directly.
- **Keyboard and mouse:** via PS/2 or USB, also both at once. The keyboard must have a German layout; this version has no other layouts.
- **Drives:** hard disks and SSDs on AHCI, after starting via BIOS also on IDE, 1.44 MB floppy drives and SD cards in PCI card readers. Tatsu reads FAT 12, FAT 16 and FAT 32.

### Raspberry Pi

- **Model:** Raspberry Pi 3, 4 or 5.
- **SD card:** a card with FAT32 holding loader, kernel and firmware. The Tatsu SD-Writer sets it up in a single step.
- **Screen:** via HDMI. Without a screen, Tatsu writes its start log to the serial interface on GPIO 14 and 15; it cannot be operated that way.
- **Keyboard:** a USB keyboard with German layout.

# Known Limitations {.appendix}

Tatsu 0.1.0 is a first version. It cannot yet do the following:

- **Storage is read-only.** Tatsu does not write to hard disks, floppy disks and SD cards; changes are only possible under `/tmp` and `/storage/ramfs`.
- **No USB mass storage.** USB sticks and USB hard disks are detected but not mounted.
- **No ISO 9660.** Tatsu starts from CD and DVD but does not read their file system.
- **FAT only.** Other file systems are skipped.
- **German keyboard layout only.**
- **No programs.** Tatsu runs only its built-in commands; programs on a storage device cannot be started.
- **Floppy disk and IDE only after a start under BIOS.**
- **No network.** Tatsu starts from the network via PXE, but does not use the network card afterwards.
- **One processor core.** Tatsu detects all cores but works on one only.
- **No sound.**
