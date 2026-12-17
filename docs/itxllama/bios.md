# ITX-Llama - Vortex86EX BIOS

The ITX Llama uses an open-source BIOS from the coreboot/seabios project. The release builds listed below are tested and intended for use on the ITX Llama Rev E and Rev F.

## Flashing a new BIOS image

1. Download an image from the list below
1. Copy the ROM file onto a bootable DOS SD card, rename the file to `itxbios.rom`
1. Ensure [anybios.exe][tool-ANYBIOS] is on your SD card.
1. Boot your ITX Llama without any memory managers, conventional memory only.
1. Run the following command from wherever your ROM file is stored:
    ```batch
    anybios.exe w itxbios.rom
    ```

## 2026-11-27 - New Features, Bug fixes, QoL changes - BETA!

### Image

* BETA! - [itx-llama-v1-rev-F-20261127-054934.rom][20261127]

#### BIOS Changes

* Feature: Users can now set a memory cap in BIOS of 8MB, 16MB, 32MB, 64MB or uncapped
* Feature: Fan control has been overhauled.
    * Fans now support 'kick' settings to prevent not spinning up.
    * Fan speed input now auto-clears when typed, settings take effect immediately
    * Messaging around fans is improved, only 4-pin fans support speed control
* QoL: New Audio Settings flags
    * 'Enable joystick compatibility' now disables SPDIF output and allows functional 2-axis, 2-button joysticks to work
    * 'Disable SPDIF' works properly and should persist into Windows
    * 'Disable SRS' setting exposed and set to 'disabled' by default
* QoL: Improve IDE Timeout handling for ATAPI devices
* QoL: Pressing ESC or F10 to exit BIOS with no changes, now continues instead of rebooting.
* BugFix: Enchance ATAPI Boot fix, remove spurrious IDE Resets
* Bugfix: Enhance External-FM module detection
* BugFix: Enhance memory management around UMBs when DMA transfers are enabled
* Bugfix: Don't allow External FM Synth to overlap with COM1, offer 0x390h instead
* Bugfix: Ensure External FM synth has volume registers initialized on boot
* Bugfix: Internal FM / Line-In mute wasn't set correctly causing inaccurate volume output for the Crystal Synth
* Bugfix: Drop 'VARLOW' for EnergyStar / Setup custom font glyphs, free up 5KB of DOS conventrional memory
* Bugfix: Save whole settings block in one chunk to avoid soft-bricking on partial save
* Bugfix: Ensure L2 cache is flushed when marking as 'disabled' in BIOS
* Bugfix: Better Serial Mouse support on COM1, fix default speed setting to 8N1
* Docs: Fix ROM size and recovery instruction drift

## 2026-08-02 - EMS / UMBs - Significant DOS stability fixes

### Image

* [itx-llama-v1-rev-F-20260802-033326.rom][20260802]

#### BIOS Changes

* Users can now set and use upper memory blocks while booting from SD / SATA without crashing
* Users can now enable EMS with upper memory blocks while booting from SD / SATA without crashing
* Users can keep IDE DMA enabled, BIOS now automatically falls back to PIO if EMS is enabled in the DMA address range and DMA writes are attempted
* Minor: Fix support for larger BIOS images (up to 8MB)


## 2025-11-22 - Major Improvements!

### Image

* [itx-llama-v1-rev-F-20251122-014530.rom][20251122]

#### BIOS Changes

* Add Support for nVidia AGP cards. (huge thank you @sdz!)
* Fix SATA and USB CD-ROM Boot support. (huge thank you @sdz!)

#### VFD Changes

* Replace MiNiDOS VFD with a fresh FreeDOS v1.4 image

## 2025-06-20 - Quality of Life Improvements

### Image

* [itx-llama-v1-rev-F-20250620-194738.rom][20250620]

#### BIOS Changes

* Add WSS Port x530h selection option
* Set "USB as Fixed Disk" to disabled by default
* Fixed a number of help text messages (including Fan RPM edit notes)
* Add new boot tunes!

#### VFD Changes

* Include CTMouse v2.1, Add CTMouse v2.0 (default), Add PMouse
* Include correct version memory manager programs for DOS 6.22
* Add EMS w/UMBs, XMS w/UMBs, and XMS w/o UMBs to boot options
* Move all drivers to `autoexec.bat`, switch to "devload" instead of `config.sys` for initialization
* Add a menu for selecting system driver loadout on boot
* Added `smartdrv.exe`, `himemx.exe`, `slowdown.exe` and `limitmem.sys` to enhance game compatibility out of the box
* Added `autoexec.hdd` and `config.hdd` files intended to be copied to a DOS HDD install which mimic the memory options of the VFD.
* Optimized remaining space on the DOS 7 VFD, removed unused files
* Improved the "Setup Windows 98" script to match the new Llama-tuned Windows 98 Install ISO.
* Fixed the MiNiDOS VFD image (it was broken on the shipping image)


## 2025-03-02 - Batch #2 Original BIOS

### Image

* [itx-llama-v1-rev-F-20250302-063713.rom][20250302]

#### BIOS Changes

* Add GamePort x201h selection option
* Add "Rev F" labels (Rev E still supported)
* Update copyright year to "2025"
* Incorporate a new dockerized build process for BIOS Images
* Incorporated raw VFD images into build process.

#### VFD Changes

* Added a new 2.88MB VFD for MS-DOS 6.22 with several new tools:
    * CTMOUSE.exe (auto-loads)
    * MOVE.exe
    * EDIT.com
    * QBASIC.exe
    * CWDMIX.exe (Crystal Mixer)
    * VC
    * "Test Suite" for verifying onboard accessories
* Added a new VFD option: MiNiDOS v0.02 with tweaks for the ITX Llama
* Add USB and SATA CD drivers to VFD image
* Add Selection Menu branding to boot menu
* Fixed "Setup Win98" menu option
* Updated MS-DOS 7.1 image to 2.88MB and added several new tools
* Added a working EMM386 NOEMS option to both DOS images
* Added a working EMM386 RAM option to MS-DOS 6.22 image

## 2024-10-14 - Original BIOS

### Image

* [itx-llama-v1-rev-E-20241014-091252.rom][20241014]

[tool-ANYBIOS]: https://docs.retrodreams.ca/itxllama/binaries/DOS-utils/ANYBIOS.EXE
[20241014]: https://docs.retrodreams.ca/itxllama/binaries/bios/itx-llama-v1-rev-E-20241014-091252.rom
[20250302]: https://docs.retrodreams.ca/itxllama/binaries/bios/itx-llama-v1-rev-F-20250302-063713.rom
[20250620]: https://docs.retrodreams.ca/itxllama/binaries/bios/itx-llama-v1-rev-F-20250620-194738.rom
[20251122]: https://docs.retrodreams.ca/itxllama/binaries/bios/itx-llama-v1-rev-F-20251122-014530.rom
[20260802]: https://docs.retrodreams.ca/itxllama/binaries/bios/itx-llama-v1-rev-F-20260802-014530.rom
[20261127]: https://docs.retrodreams.ca/itxllama/binaries/bios/itx-llama-v1-rev-F-20261127-054934.rom