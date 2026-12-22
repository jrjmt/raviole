# Build Otomatis Nusantara Kernel (gs101) + DroidSpaces via GitHub Actions

> Cara paling gampang dan praktis buat build kernel ini adalah lewat **GitHub Actions** — gratis, tidak makan ruang penyimpanan lokal, dan tidak perlu repot install toolchain. Build lokal (misalnya lewat proot Android) tetap *bisa*, tapi butuh sekitar ±40 GB disk dan waktu berjam-jam.

**Nusantara Kernel by jrjmt** — rebrand penuh dari komponen upstream yang kreditnya tetap utuh: kernel staging Reinazhard (`guacamole_sickness`/`staging`), driver root KernelSU fork Reinazhard (branch `fork` dengan integrasi SUSFS bawaan), build scripts + AnyKernel3 milik Reinazhard, serta Clang prebuilt AOSP.

Identitas hasil build:
- `uname -r` memuat `-Nusantara`
- `kernel.string=Nusantara Kernel by jrjmt` *(tampil saat flash di Recovery)*
- Banner `dmesg` saat boot: `Nusantara Kernel by jrjmt || welcome to KernelSU version ...`
- Nama file zip: `Nusantara-gs101-ksu-release.zip`

---

## 1. Struktur Folder

```text
.
├── .github/workflows/build-kernel.yml   # workflow CI
├── patches/
│   ├── 9001-GKI-below-6.12-fix_sysvipc_kabi_6_7_8.patch   (kABI slot 6–8)
│   ├── 9002-DroidSpaces-raviole_defconfig.patch           (config namespace + IPC)
│   ├── 9003-exempt-droidspacesd-susfs.patch               (opsional: pengecualian susfs)
│   ├── 9004-nusantara-rebrand.patch                       (rebrand: LOCALVERSION "-Nusantara")
│   └── 9005-nusantara-ksu-brand.patch                     (branding dalam: banner dmesg boot Nusantara)
├── README-CI.md                         # file ini
└── DOKUMENTASI.md                       # dokumentasi lengkap & panduan verifikasi