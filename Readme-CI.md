# Build Otomatis Nusantara Kernel (gs101) + DroidSpaces via GitHub Actions

> Jawaban singkat: **Tidak perlu build dari terminal HP.** Cara paling praktis adalah pakai **GitHub Actions** (gratis, tidak makan memori HP, dan tidak perlu install toolchain). Build dari terminal (proot Android) tetap *bisa*, tapi butuh ±40 GB disk, waktu berjam-jam, dan rawan error — jadi tidak disarankan.

**Nusantara Kernel by jrjmt** — *rebrand* penuh dari komponen komunitas yang kreditnya tetap kami jaga: kernel staging Reinazhard (`guacamole_sickness`/`staging`), driver root KernelSU fork Reinazhard (branch `fork`, sudah menyatu dengan SUSFS), skrip build + AnyKernel3 milik Reinazhard, serta Clang prebuilt AOSP. Identitas hasil build: `uname -r` memuat `-Nusantara`, `kernel.string=Nusantara Kernel by jrjmt`, nama zip `Nusantara-gs101-ksu-release.zip`.

---

## 1. Struktur Repo

```text
raviole/
├── .github/
│   ├── workflows/
│   │   ├── build-kernel.yml         ← workflow CI utama (build + quality gate + job rilis terpisah)
│   │   └── sync-droidspaces.yml     ← sinkron syarat DroidSpaces (harian 02:00 UTC)
│   └── scripts/
│       ├── release_notes.py         ← generator changelog + deteksi rilis duplikat
│       ├── droidspaces_sync.py      ← ekstraktor requirement GKI + hash patch kABI
│       └── smoke_test.py            ← uji isi zip sebelum artifact diunggah
├── configs/
│   ├── droidspaces.requirements     ← 20 simbol GKI (auto-generated, jangan edit)
│   └── droidspaces.source           ← pin SHA upstream + hash dokumen & patch kABI
├── patches/
│   ├── 9001-GKI-below-6.12-fix_sysvipc_kabi_6_7_8.patch   (kABI slot 6–8)
│   ├── 9002-DroidSpaces-raviole_defconfig.patch           (config namespace + IPC)
│   ├── 9003-exempt-droidspacesd-susfs.patch               (pengecualian domain droidspacesd)
│   ├── 9004-nusantara-rebrand.patch                       (rebrand: LOCALVERSION "-Nusantara")
│   └── 9005-nusantara-ksu-brand.patch                     (branding dalam: banner dmesg boot Nusantara)
├── CHANGELOG.md                     ← dibuat otomatis oleh job rilis (jangan edit manual)
├── DOKUMENTASI.md                   ← panduan lengkap + matriks fitur
└── README-CI.md                     ← file ini
```

Setelah repo aktif, CI juga menulis dua file status: `CHANGELOG.md` dan `.upstream-state.json` (keduanya di-commit oleh `github-actions[bot]` dengan `[skip ci]`).

Catatan: `9001b` (cadangan slot 1–3) sengaja TIDAK disertakan — itu hanya untuk tree GKI standar, di tree staging ini dijamin gagal diterapkan.

## 2. Langkah Setup (tanpa terminal, ±5 menit)

1. **Buat repo baru** di GitHub, mis. `raviole` (repo public lebih lega kuota Actions gratis; repo private tetap dapat 2.000 menit/bulan).
2. **Upload semua file** ke repo tersebut, jaga struktur foldernya:
   - Via web: *Add file → Upload files* → seret folder `configs/`, `patches/`, `DOKUMENTASI.md`, dan `README-CI.md`.
     > GitHub web tidak mengizinkan seret folder `.github` (diawali titik) — solusinya upload lewat *Add file → Create new file*, ketik path `.github/workflows/build-kernel.yml`, lalu paste isinya. Lakukan hal yang sama untuk `sync-droidspaces.yml` dan ketiga skrip di `.github/scripts/`.
   - Atau via git biasa: `git init; git add .; git commit; git push`.
   - **Wajib**: folder `configs/` harus ikut ter-upload. Tanpanya job build akan berhenti di gate requirement (`configs/droidspaces.requirements tidak ada`).
3. Buka tab **Actions** → pilih *build-nusantara-droidspaces* → aktifkan jika diminta → klik **Run workflow** → Run.
4. Tunggu ±1,5–4 jam (build pertama paling lama).
5. Unduh file **`Nusantara-gs101-ksu-release.zip`** dari tab **Releases** (atau artifact `nusantara-gs101-ksu-release-droidspaces`) → flash via Recovery/TWRP.

## 3. Apa Saja yang Dikerjakan Workflow

| Tahap | Detail |
|---|---|
| Bersihkan disk | Hapus SDK Android/.NET/CodeQL bawaan runner (menghemat ±25 GB) |
| Install paket | `bc bison flex cpio dwarves(pahole) libssl-dev kmod rsync zip python3` |
| Clone source | Kernel `staging` + `scripts` (`build.sh`) + KernelSU `fork` + `AnyKernel3`. Bisa di-pin per-run lewat input `kernel_ref`/`ksu_ref`/`scripts_ref`/`ak3_ref` |
| Pasang patch | `patch -p1 --batch --forward -F 3` untuk kelima patch secara berurutan |
| Config DroidSpaces | `configs/droidspaces.requirements` (20 simbol GKI dari dokumen resmi DroidSpaces) di-merge ke `raviole_defconfig`; config terlarang (`CFS_BANDWIDTH`/`CGROUP_PIDS`) otomatis ditolak |
| Brand + guard AK3 | Ubah `kernel.string=Nusantara Kernel by jrjmt`, lalu cek `device.name*=oriole/raven/bluejay`, `do.devicecheck=1`, `do.modules=0`, `flash_generic dtbo` |
| Banner dmesg | Patch `9005`: saat boot, `dmesg` menampilkan `Nusantara Kernel by jrjmt \|\| welcome to KernelSU version …` — string log saja, tidak menyentuh `KSU_VERSION`/`KSU_PACKAGE_NAME` (aman untuk deteksi manager) |
| Build kernel | `CLANG_SOURCE=aosp`, `ZIPNAME=Nusantara`, `KSU=1`, `IS_RELEASE=1` → zip final di `kernel/AnyKernel3/*.zip` |
| Quality gate | Semua simbol di `configs/droidspaces.requirements` wajib `=y` di `out/.config`, dan `CFS_BANDWIDTH`/`CGROUP_PIDS` wajib tetap mati |
| Smoke test | Sebelum upload: CRC seluruh entri, `kernel.string` + device AK3, banner `-Nusantara` di dalam Image (LZ4 legacy didekode stdlib), magic `dtb`/`dtbo.img`, sha256 vs `checksums.txt` — gagal = build merah, zip tidak terbit |
| Artifact | Zip + `checksums.txt` + `meta.json` (14 hari) + log gagal (3 hari) |
| Rilis | Job terpisah (`contents: write`): changelog lengkap, cek duplikat sha256, tag `nusantara-gs101-r<N>`, update `CHANGELOG.md` + `.upstream-state.json` |

## 4. Fitur Otomatis yang Sudah Aktif

- **Build otomatis tiap patch berubah:** Sudah aktif (trigger `push` pada `patches/**` dan `configs/**`). Edit file workflow/README sengaja tidak memicu build supaya kuota lebih hemat.
- **Rebuild mingguan:** Sudah aktif — cron `0 8 * * 0` (Minggu 08:00 UTC / ±15:00 WIB), selalu mengambil commit terbaru dari upstream.
- **Build reproducible / rollback:** Sudah aktif — input `kernel_ref`, `ksu_ref`, `scripts_ref`, `ak3_ref` saat *Run workflow* (kosong = HEAD upstream).
- **Sinkronisasi DroidSpaces harian:** Sudah aktif — workflow `sync-droidspaces.yml` (harian 02:00 UTC) mengecek `ravindu644/droidspaces-oss`, mengekstrak requirement GKI dari `Documentation/Kernel-Configuration.md`, dan langsung build ulang bila daftarnya berubah. Kalau patch kABI upstream yang berubah → buka **Issue** untuk dicek manual (patch `9001` kita pakai slot padding 6–8).
- **Release otomatis + changelog:** Sudah aktif — setiap build yang menghasilkan biner berbeda otomatis membuat tag `nusantara-gs101-r<N>`, zip + `checksums.txt` + changelog lengkap. Zip yang *byte-identik* dengan rilis terakhir tidak dibuatkan rilis baru (override: `force_release=1`). Panduan lengkap: **DOKUMENTASI.md**.

## 5. Kalau Tetap Mau Build dari Terminal (proot Android)

Mungkin, dengan syarat keras:
1. Disk bebas ≥ 40 GB (`df -h` dulu; toolchain AOSP Clang ±1,2 GB + folder out 10–25 GB).
2. Paket: `build-essential bc bison flex libssl-dev cpio dwarves rsync zip python3`.
3. Clone + patch persis seperti workflow, lalu dari folder kernel:
   ```bash
   CLANG_SOURCE=aosp IS_RELEASE=1 KSU=1 ZIPNAME=Nusantara bash ../scripts/raviole/build.sh
   ```
4. Ekspektasi: jauh lebih lambat dari runner CI dan proot bisa rewel soal memori saat LTO (butuh swap besar, ±6–12 jam).

## 6. Jaga-Jaga

- Jika `9001` memicu bootloop (offset kABI) → ganti patch `9001` dengan paket cadangan `3_4_5`, commit, push → CI rebuild otomatis.
- Jika `Check Requirements` di app DroidSpaces masih menolak → kirim `build.log` + `out/.config` (dari artifact) untuk dicek lebih lanjut.

## 7. Batasan yang Diketahui (dan Kenapa)

**Tidak ada fitur kernel upstream yang dibuang.** Perubahan `raviole_defconfig` stok vs Nusantara = **0 baris dihapus** (hanya `LOCALVERSION` yang diganti dan `UTS_NS`/`PID_NS` dinaikkan dari `not set` → `=y`). Yang tidak tersedia hanyalah tiga **limit**, dan itu memang batas GKI + defconfig Pixel 6 — bukan akibat patch Nusantara:

| Fitur DroidSpaces | Simbol | Status | Sebab |
|---|---|---|---|
| `--cpus` (batas CPU) | `CONFIG_CFS_BANDWIDTH` | tidak tersedia | Menggeser ±4.000 CRC simbol ekspor → modul vendor gagal dimuat → bootloop |
| `--pids-limit` | `CONFIG_CGROUP_PIDS` | tidak tersedia | Sama (mengubah struct cgroup) |
| Limit memori / `memory.current` | `CONFIG_MEMCG` + `MEMCG_SWAP` | tidak tersedia | Memang tidak ada di `raviole_defconfig` stok (walau `gki_defconfig` punya `MEMCG=y`) |

Namespace, IPC, devtmpfs, NAT/NAT66, UFW, fail2ban, dan overlay/tmpfs xattr **semua aktif**. Rincian bukti + cara cek sendiri: `DOKUMENTASI.md` §3.1–§3.3.

Konflik SUSFS: dokumen DroidSpaces menyebut *"hide sus mounts for all processes"* membuat container gagal boot. Nusantara mengatasinya lewat patch `9003` (pengecualian domain `u:r:droidspacesd:s0`); namun toggle tetap disarankan **OFF**.