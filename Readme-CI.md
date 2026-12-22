# Build Otomatis 86hm-gs101 + DroidSpaces via GitHub Actions

Cara paling gampang dan praktis buat build kernel ini adalah lewat **GitHub Actions** — gratis, tidak makan ruang penyimpanan lokal, dan tidak perlu repot install toolchain. Build lokal tetap bisa dilakukan, tapi makan sekitar ±40 GB disk dan waktu berjam-jam.

## 1. Struktur Folder

```text
.
├── .github/workflows/build-kernel.yml   # workflow CI
├── patches/
│   ├── 9001-GKI-below-6.12-fix_sysvipc_kabi_6_7_8.patch   (kABI slot 6–8)
│   ├── 9002-DroidSpaces-raviole_defconfig.patch           (config namespace + IPC)
│   └── 9003-exempt-droidspacesd-susfs.patch               (opsional: pengecualian susfs)
└── README-CI.md