# TODO — OpenCore EFI ThinkPad L14 (Ryzen 5 4500U) for macOS Ventura

This checklist tracks the work to deliver a professional README.md for the repository.

## Plan Steps

- [x] Analyze repository structure and target machine details (ThinkPad L14 AMD, Ryzen 5 4500U, RAM 16GB).
- [x] Read OC/config.plist and inventory:
  - ACPI tables (SSDT-EC, -ECRW, -HPET, -PLUG-ALT, -PNLF, -USBX, -XOSI) and ACPI patches (PIC IRQ2, RTC IRQ8, _OSI->XOSI).
  - Kernel kexts with versions (Lilu, VirtualSMC suite, AMDRyzenCPUPowerManagement, AmdTscSync, AppleALC, NVMeFix, NootedRed, USBToolBox + UTBMap, Voodoo* stack, Intel BT/Wi-Fi, BlueToolFixup, HibernationFixup, FeatureUnlock, RealtekRTL8111, ThunderboltReset, etc.).
  - Drivers (OpenCanopy, OpenHfsPlus, OpenRuntime, ResetNvramEntry) and Tools (OpenShell, CleanNvram, etc.).
  - NVRAM boot-args and SMBIOS model (MacBookPro16,3) — note: serials/MLB/UUID present and will be redacted in README with instructions to regenerate.
- [ ] Draft README.md (Bahasa Indonesia) with:
  - Overview, hardware target, macOS version (Ventura), and OpenCore components.
  - Working / Not Working / Limitations (AMD + Intel Wi‑Fi/BT constraints, DRM, Continuity).
  - ACPI and Kexts list (with versions) and short roles.
  - Recommended BIOS/UEFI settings.
  - Installation guide (USB, copy EFI, Reset NVRAM, generate SMBIOS via GenSMBIOS, adjust boot-args/alcid).
  - Post-install notes (USB mapping already via UTBMap, audio layout-id alternatives, Wi‑Fi/BT AirportItlwm vs itlwm + HeliPort, sleep/hibernation).
  - Maintenance tips (update kexts/OpenCore safely).
  - Credits and disclaimer (licenses belong to their authors; regenerate serials).
- [ ] Create README.md at repository root.
- [ ] Final review for sensitive data (ensure no real serials/UUID are exposed).
- [ ] Mark tasks completed.

## Notes

- Current boot-args: `-v debug=0x100 keepsyms=1 alcid=18 serverperfmode=1`. For daily use, consider removing `-v debug=0x100 keepsyms=1`.
- SMBIOS in config is for testing only. Replace with your own using GenSMBIOS before public use or sharing screenshots/logs.
- UTBMap is present; consider setting `XhciPortLimit` to `false` after verifying all ports.
