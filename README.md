![Image](https://github.com/user-attachments/assets/ef3746d6-1389-4e74-9106-504c24c80ef2)
# OpenCore EFI — Lenovo ThinkPad L14 (AMD Ryzen 5 4500U) — macOS Ventura

EFI ini adalah konfigurasi OpenCore yang sudah diuji untuk menjalankan macOS Ventura pada Lenovo ThinkPad L14 dengan prosesor AMD Ryzen 5 4500U dan RAM 16GB. Fokus repositori ini adalah stabilitas harian (daily driver) dengan dokumentasi yang jelas agar mudah dipakai dan dipelihara.

Status: Tested on macOS Ventura, dengan akselerasi grafis APU AMD via NootedRed.

PERINGATAN PRIVASI
- File OC/config.plist pada repo ini berisi nilai SMBIOS contoh (SystemSerialNumber/MLB/UUID/ROM) untuk keperluan pengujian. Jangan gunakan nilai tersebut untuk penggunaan harian.
- Wajib generate SMBIOS unik milik Anda sendiri sebelum login iCloud/iMessage/FaceTime.
- Cara generate: gunakan GenSMBIOS, model yang dipakai di sini: MacBookPro16,3. Ganti semua field di PlatformInfo → Generic (SystemSerialNumber, MLB, SystemUUID, ROM).

Spesifikasi Target
- Model: Lenovo ThinkPad L14
- CPU: AMD Ryzen 5 4500U (Renoir, 6C/6T)
- GPU: Radeon Vega (APU)
- RAM: 16GB
- Storage: NVMe (umum)
- Wi‑Fi/Bluetooth: Intel (dengan AirportItlwm/itlwm + IntelBluetoothFirmware)
- Ethernet: Realtek RTL8111

Ringkasan Fitur
- Bootloader: OpenCore (GUI picker via OpenCanopy)
- macOS: Ventura (13.x)
- Akselerasi Grafis APU AMD: NootedRed.kext
- Power Management AMD: AMDRyzenCPUPowerManagement + AmdTscSync
- Audio: AppleALC dengan layout-id (alcid=18) — dapat diubah jika perlu
- Keyboard/Trackpad: VoodooPS2 + VoodooI2C (+ HID + Synaptics) dan VoodooRMI
- Brightness Keys: BrightnessKeys.kext
- Baterai & Sensor: VirtualSMC + SMCBatteryManager + SMCAMDProcessor + SMCProcessorAMD + SMCRadeonGPU
- USB: USBToolBox + UTBMap (mapping khusus ThinkPad L14)
- Wi‑Fi Intel: AirportItlwm/itlwm (pilih salah satu)
- Bluetooth Intel: IntelBluetoothFirmware + IntelBTPatcher + BlueToolFixup
- Ethernet: RealtekRTL8111
- Sleep/Hibernation: HibernationFixup (hibernation disarankan off di Hackintosh)
- Tools: OpenShell, CleanNvram, ResetSystem, dsb.

Apa yang Berfungsi
- Akselerasi grafis APU AMD (NootedRed) di Ventura
- Wi‑Fi Intel (AirportItlwm; atau itlwm + HeliPort)
- Bluetooth Intel (dengan BlueToolFixup untuk 12+/Ventura)
- Audio internal (AppleALC, alcid=18 default)
- Keyboard/Trackpad (PS2 + I2C + RMI)
- Brightness keys (fungsi FN kecerahan)
- Baterai dan sensor (SMC/EC)
- Ethernet Realtek RTL8111
- USB 2/3 (via USBToolBox + UTBMap)
- Sleep (standby) dasar; hibernasi direkomendasikan off (Fixup terpasang)

Keterbatasan / Catatan
- Layanan Apple (iMessage/FaceTime/iCloud) memerlukan SMBIOS valid. Pastikan generate baru (lihat bagian SMBIOS).
- DRM/Netflix/TV App berpotensi bermasalah pada platform AMD (umum di Hackintosh AMD).
- Continuity/AirDrop/Handoff/Sidecar/Universal Control berpotensi terbatas karena Intel Wi‑Fi belum 100% kompatibel untuk fitur Apple ini.
- Pembaca sidik jari, pembaca kartu SD, modul WWAN, dsb: belum diuji.
- AirportItlwm vs itlwm: Jangan aktifkan keduanya bersamaan. Pilih salah satu sesuai preferensi.

Struktur EFI
- BOOT
  - BOOTx64.efi
- OC
  - OpenCore.efi
  - ACPI: SSDT-EC.aml, SSDT-ECRW.aml, SSDT-HPET.aml, SSDT-PLUG-ALT.aml, SSDT-PNLF.aml, SSDT-USBX.aml, SSDT-XOSI.aml
  - Drivers: OpenCanopy.efi, OpenHfsPlus.efi, OpenRuntime.efi, ResetNvramEntry.efi
  - Kexts: lihat daftar di bawah
  - Resources (Audio/Font/Image/Label) — untuk OpenCanopy
  - Tools: OpenShell.efi, CleanNvram.efi, BootKicker.efi, ListPartitions.efi, MmapDump.efi, ResetSystem.efi

ACPI yang Digunakan (OC/ACPI)
- SSDT-EC.aml — Emulasi/penyesuaian Embedded Controller
- SSDT-ECRW.aml — EC read/write (akomodasi beberapa kebutuhan EC)
- SSDT-HPET.aml — Perbaikan HPET/IRQ
- SSDT-PLUG-ALT.aml — PluginType untuk power management
- SSDT-PNLF.aml — Backlight / kontrol brightness untuk iGPU
- SSDT-USBX.aml — Properti daya untuk device USB
- SSDT-XOSI.aml — Rename _OSI → XOSI (dengan patch di ACPI → Patch)

Patch ACPI Aktif
- PIC IRQ 2 Patch
- RTC IRQ 8 Patch
- Rename _OSI → XOSI (untuk SSDT-XOSI)
- (Patch lain non-aktif sesuai template, dibiarkan default)

Daftar Kext (versi dari config)
- Lilu 1.7.1
- VirtualSMC 1.3.7 (SMCBatteryManager 1.3.7, SMCAMDProcessor 1, SMCProcessorAMD 1.0.1, SMCRadeonGPU 0.3.3)
- AMDRyzenCPUPowerManagement 0.7.2
- AmdTscSync 2.0.0
- AppleALC 1.9.5
- NVMeFix 1.1.3
- NootedRed 1.0.0
- USBToolBox 1.1.1 + UTBMap 1.1
- VoodooPS2Controller 2.3.7 (+ Keyboard/Mouse/Trackpad plugins)
- VoodooI2C 2.8 (+ VoodooI2CHID, VoodooI2CSynaptics, VoodooGPIO, VoodooI2CServices)
- VoodooRMI 1.3.5 (+ RMISMBus 1.0, RMII2C 1.0)
- BrightnessKeys 1.0.3
- ECEnabler 1.0.4
- FeatureUnlock 1.1.5
- HibernationFixup 1.4.9
- IntelBluetoothFirmware 2.4.0 + IntelBTPatcher 2.4.0
- BlueToolFixup 2.6.8
- AirportItlwm 2.3.0 dan itlwm 2.3.0 (PILIH SALAH SATU)
- RealtekRTL8111 2.4.2
- ThunderboltReset 1.0.0d1

Catatan Wi‑Fi: AirportItlwm vs itlwm
- Gunakan salah satu:
  - AirportItlwm.kext → integrasi langsung dengan preferensi Wi‑Fi macOS (pilih versi yang cocok dengan macOS Ventura).
  - itlwm.kext → gunakan aplikasi HeliPort untuk mengelola koneksi.
- Disarankan men-disable salah satu di Kernel → Add (Enabled=false) jika Anda memilih yang lain.

Konfigurasi Inti (cuplikan penting)
- NVRAM → boot-args: -v debug=0x100 keepsyms=1 alcid=18 serverperfmode=1
  - Untuk penggunaan harian, Anda bisa menghapus -v debug=0x100 keepsyms=1 agar boot lebih bersih.
  - alcid=18 bisa diubah (coba 17/18/21) jika layout audio berbeda.
- Kernel → Quirks: DisableLinkeditJettison=true, PanicNoKextDump=true, PowerTimeoutKernelPanic=true, ProvideCurrentCpuInfo=true, XhciPortLimit=true (dapat dimatikan setelah UTBMap tervalidasi), dsb.
- AMD Vanilla patches (algrey, Visual, CaseySJ, dsb) sudah terpasang untuk kompatibilitas 10.13–13.x.
- UEFI → Drivers: OpenCanopy, OpenHfsPlus, OpenRuntime, ResetNvramEntry (picker GUI aktif).
- Misc → Boot: PickerMode=External, ShowPicker=true, Timeout=5.

Pengaturan BIOS/UEFI yang Direkomendasikan
- Disable: Secure Boot, Fast Boot, CSM/Legacy Boot
- Enable: UEFI Only, AHCI (untuk storage SATA; NVMe default)
- Virtualization/SVM: boleh diaktifkan (opsional)
- TPM: opsional (tidak wajib untuk macOS)
- Atur boot order untuk memprioritaskan UEFI: USB (saat instalasi) atau disk macOS.

Panduan Instalasi Singkat
1) Siapkan USB installer macOS Ventura mengikuti panduan Dortania (disarankan).
2) Mount partisi EFI USB dan salin folder EFI ini ke EFI USB (EFI/OC lengkap).
3) SMBIOS:
   - Jalankan GenSMBIOS → pilih MacBookPro16,3 → generate serial/MLB/UUID/ROM
   - Masukkan ke OC/config.plist → PlatformInfo → Generic
   - Jangan gunakan nilai SMBIOS bawaan repo.
4) Opsi Wi‑Fi:
   - Pilih salah satu: AirportItlwm atau itlwm (+ HeliPort), matikan yang tidak dipakai.
5) Reset NVRAM:
   - Di OpenCore picker, tekan Space → pilih Reset NVRAM (atau gunakan ResetNvramEntry/ CleanNvram) lalu reboot kembali ke picker.
6) Boot ke installer → install macOS Ventura seperti biasa.
7) Setelah selesai, salin folder EFI dari USB ke EFI disk macOS (post-install).

Pasca-Instalasi & Tuning
- Hibernasi: Disarankan dimatikan di Hackintosh.
  - Atur via Terminal:
    - sudo pmset -a hibernatemode 0
    - sudo pmset -a standby 0
    - sudo pmset -a autopoweroff 0
- USB: Setelah memastikan semua port aktif sesuai UTBMap, set XhciPortLimit=false (Kernel → Quirks) untuk stabilitas.
- Audio: Jika audio tidak sesuai, coba ganti alcid (17/18/21) di boot-args.
- Wi‑Fi: AirportItlwm harus versi khusus untuk Ventura; jika pakai itlwm gunakan HeliPort.
- Update: Saat update macOS, pastikan OpenCore dan semua kext (Lilu, AppleALC, NootedRed, dsb) ikut diperbarui ke versi yang kompatibel.

Troubleshooting Umum
- Boot hang/loop: Reset NVRAM, cek boot-args, matikan verbose/debug untuk daily use.
- iMessage/FaceTime gagal: Pastikan SMBIOS unik, nilai ROM valid (6 byte), login iCloud terakhir.
- Wi‑Fi tidak muncul: Pastikan hanya satu kext Wi‑Fi aktif (AirportItlwm atau itlwm), versi sesuai macOS.
- Sleep bermasalah: Periksa HibernationFixup, matikan hibernasi, validasi USB mapping.
- Audio hening: Ubah alcid di boot-args, lalu reboot.
- Kext tidak ter-load: Pastikan urutan Lilu → plugin (AppleALC/NootedRed/BlueToolFixup) benar dan Enabled=true.

Kredit
- OpenCore (Acidanthera): OpenCorePkg, OpenCanopy, OpenRuntime, OpenHfsPlus
- Lilu + Plugin: Lilu, AppleALC, NVMeFix, BlueToolFixup
- VirtualSMC: VirtualSMC, SMCBatteryManager, SMCAMDProcessor, SMCProcessorAMD, SMCRadeonGPU
- AMD: AMDRyzenCPUPowerManagement, AmdTscSync, AMD kernel patches (algrey/Goldfish64/Visual/CaseySJ, dsb)
- Grafis APU AMD: NootedRed
- Input: VoodooPS2, VoodooI2C (+ HID + Synaptics + GPIO + Services), VoodooRMI (+ RMISMBus + RMII2C), VoodooInput
- USB: USBToolBox + UTBMap
- Bluetooth/Wi‑Fi Intel: IntelBluetoothFirmware, IntelBTPatcher, itlwm/AirportItlwm (OpenIntelWireless)
- Lainnya: ECEnabler, BrightnessKeys, HibernationFixup, RadeonSensor, RealtekRTL8111, ThunderboltReset
- Dokumentasi: Dortania OpenCore Install Guide

Lisensi & Disclaimer
- Semua kext/komponen mengikuti lisensi masing‑masing proyek pemiliknya.
- Repositori ini hanya menyediakan konfigurasi EFI yang telah diuji pada perangkat terkait.
- Gunakan atas tanggung jawab pengguna. Penulis tidak bertanggung jawab atas kerusakan data/perangkat.

Catatan Perubahan Singkat
- Konfigurasi saat ini disesuaikan untuk macOS Ventura dengan AMD patches dan NootedRed terpasang.
- UTBMap khusus ThinkPad L14 sudah disertakan.

Tips
- Simpan cadangan (backup) EFI sebelum melakukan perubahan.
- Saat update kext, update Lilu terlebih dahulu beserta semua pluginnya (AppleALC, BlueToolFixup, NootedRed, dsb).
- Aktifkan kembali verbose (-v) hanya saat debugging.
