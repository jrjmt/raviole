# DOKUMENTASI LENGKAP — Nusantara Kernel (gs101 / Pixel 6)

> **NUSANTARA KERNEL • by jrjmt**
> Kernel android14-6.1 untuk Pixel 6 / 6 Pro (raviole; 6a/bluejay juga aman karena ada proteksi pengecekan perangkat di AnyKernel3). Sudah dilengkapi root **KernelSU fork** + **SUSFS**, dan dibangun otomatis lewat GitHub Actions.

---

## 0. Kredit & Sumber Asli

Nusantara adalah hasil *rebrand* dari kerja keras komunitas. **Tidak ada fungsi inti kernel yang diubah.** Berikut pihak-pihak yang berjasa:

| Pihak | Karya | Peran di Nusantara |
|---|---|---|
| **Reinazhard** | `guacamole_sickness` (branch `staging`) | Source code kernel utama (android14-6.1, tuning Pixel 6, slot kABI) |
| **Reinazhard** | `KernelSU` (branch `fork`) | Driver root bawaan — sudah menyatu dengan SUSFS |
| **Reinazhard** | `scripts/raviole/build.sh` + `AnyKernel3` | Skrip build dan pembungkus zip siap flash |
| **simonpunk** | `susfs4ksu` (GitLab) | Fitur sembunyikan root (SUSFS) |
| **tiann (Weishu)** | `KernelSU` | Proyek induk KernelSU dan aplikasi manager resmi `me.weishu.kernelsu` |
| **osm0sis dkk** | AnyKernel3 | Kerangka zip flashable yang dipakai hampir semua custom kernel |
| **ravindu644** | `droidspaces-oss` | Acuan syarat config kernel & patch kABI SYSVIPC untuk DroidSpaces |
| **AOSP / Google** | Prebuilt Clang | Compiler untuk membangun kernel (`CLANG_SOURCE=aosp`) |
| **jrjmt** | Repo `raviole` ini | Pengaturan CI otomatis, patch identitas (`9004`–`9005`), dan dokumentasi |

Lisensi mengikuti upstream (**GPL-2.0**). Kredit ini juga otomatis tercantum di setiap catatan rilis.

### Apa saja yang diubah dari upstream?

Nusantara memisahkan dua lapisan: **kompatibilitas DroidSpaces** (`9001`–`9003`, mengikuti rekomendasi resmi DroidSpaces) dan **identitas** (`9004`–`9005`).

1. Patch `9001` → kABI SYSVIPC dipindah ke slot cadangan `ANDROID_KABI_RESERVE(6..8)` (diadaptasi; lihat §3.1).
2. Patch `9002` → menambah config defconfig untuk namespace/IPC/jaringan container (0 simbol dihapus).
3. Patch `9003` → mengecualikan domain `u:r:droidspacesd:s0` dari SUSFS mount-hiding (murni penambahan).
4. Patch `9004` → `CONFIG_LOCALVERSION="-Nusantara"` (cuma 1 baris nama kernel).
5. Patch `9005` → banner log saat boot jadi `Nusantara Kernel by jrjmt || welcome to KernelSU …` (cuma 1 baris teks `pr_info`).
6. Teks `kernel.string` di `anykernel.sh` → `Nusantara Kernel by jrjmt` (diubah otomatis saat CI jalan).
7. Nama zip, artifact, tag rilis, dan workflow → **Nusantara**.

**Yang sama sekali tidak disentuh:** `KSU_VERSION`, `KSU_PACKAGE_NAME`, kode driver root, struct SELinux/SUSFS, dan tuning defconfig — semuanya tetap asli dari upstream.

---

## 1. Di Mana Nama Nusantara Muncul?

| Tempat | Tampilan |
|---|---|
| `uname -r` / `/proc/version` | Memuat `-Nusantara` |
| `dmesg` saat boot | `Nusantara Kernel by jrjmt \|\| welcome to KernelSU version ..., package name me.weishu.kernelsu` |
| Layar saat flash (Recovery) | `kernel.string=Nusantara Kernel by jrjmt` |
| Nama file zip | `Nusantara-gs101-ksu-release.zip` |
| Nama artifact Actions | `nusantara-gs101-ksu-release-droidspaces` |
| Nama rilis otomatis | `Nusantara gs101 r<N>` (tag `nusantara-gs101-r<N>`) |
| Repo / nama workflow | `jrjmt/raviole` / `build-nusantara-droidspaces` |

---

## 2. Cara Kerja Build (Model "Resep", Bukan Fork Penuh)

```text
jrjmt/raviole  (ukuran kecil ±100 KB)
 ├── .github/workflows/build-kernel.yml     ← workflow build, cek config, rilis, & changelog
 ├── .github/workflows/sync-droidspaces.yml ← workflow sinkron syarat DroidSpaces
 ├── .github/scripts/                       ← changelog, sync DroidSpaces, smoke test artifact
 ├── configs/droidspaces.requirements       ← 20 config GKI (otomatis, jangan diedit)
 ├── configs/droidspaces.source             ← catatan commit upstream DroidSpaces
 ├── patches/9001…9005                      ← patch tambahan kita
 ├── CHANGELOG.md                           ← riwayat perubahan tiap rilis (otomatis)
 └── README-CI.md + DOKUMENTASI.md          ← panduan

          └── Saat CI jalan, GitHub runner akan meng-clone source terbaru dari:
                ├─ [https://github.com/Reinazhard/guacamole_sickness](https://github.com/Reinazhard/guacamole_sickness)  @staging  → source kernel
                ├─ [https://github.com/Reinazhard/scripts](https://github.com/Reinazhard/scripts)                       → build.sh raviole
                ├─ [https://github.com/Reinazhard/KernelSU](https://github.com/Reinazhard/KernelSU)            @fork     → driver root KernelSU
                └─ [https://github.com/Reinazhard/AnyKernel3](https://github.com/Reinazhard/AnyKernel3)         @raviole  → pembungkus zip
```

Keuntungannya: repo tetap sangat ringan dan selalu ikut update terbaru dari upstream setiap minggu tanpa repot mengurus *merge conflict* pohon kernel yang besarnya ±2 GB. Kalau suatu saat butuh build ulang versi lama yang stabil, keempat repo di atas bisa dikunci (*pin*) manual lewat menu *Run workflow*.

---

## 3. Daftar Patch (`9001`–`9005`)

| # | Bagian | Fungsinya |
|---|---|---|
| `9001` | kABI `sysvipc` slot 6–8 | Menjaga kecocokan dengan modul vendor Pixel 6 agar tidak bootloop. |
| `9002` | `raviole_defconfig` | Menambah config dasar namespace/IPC untuk DroidSpaces (sekarang ikut digabung otomatis dari `configs/droidspaces.requirements` — 20 simbol). |
| `9003` | Pengecualian `droidspacesd` | Supaya daemon DroidSpaces bisa membaca mount asli, sementara root tetap tersembunyi untuk aplikasi lain. |
| `9004` | `CONFIG_LOCALVERSION` | Mengubah nama kernel menjadi `-Nusantara`. |
| `9005` | `KernelSU/kernel/core/init.c` | Menampilkan banner `Nusantara Kernel by jrjmt` di log boot (`dmesg`) tanpa mengganggu deteksi manager. |

### 3.1 Matriks Fitur — Apa yang Ditambah, Apa yang Tidak Tersedia

Pertanyaan yang sering muncul: *"katanya kernel ini tidak bisa DroidSpaces karena tabrakan fitur — jadi fitur apa yang dibuang?"* Jawabannya: **tidak ada fitur yang dibuang.** Perubahan `raviole_defconfig` stok vs Nusantara = **0 baris dihapus**, kecuali teks `LOCALVERSION` dan mengubah `UTS_NS`/`PID_NS` dari `not set` → `=y`.

| Metrik | Stok (`staging` 6.1.177) | Nusantara (`9002`+`9004`) | Saat build (+ merge requirement) |
|---|---|---|---|
| Baris `CONFIG_` di `raviole_defconfig` | 723 | 739 | 744 |
| Baris dihapus | — | **0** | **0** |
| File kode sumber yang disentuh | — | 5 file | — |

Detail kelima patch (hasil hitung `+`/`-` langsung dari file patch):

| Patch | File | +/− | Sifat perubahan |
|---|---|---|---|
| `9001` | `include/linux/sched.h` | +10 / −5 | Memindahkan `sysvsem`/`sysvshm` ke slot `ANDROID_KABI_RESERVE(6..8)` — **ukuran `task_struct` tidak berubah** |
| `9002` | `raviole_defconfig` | +20 / −2 | Menambah config; "−2" = `LOCALVERSION` + flip `UTS_NS`/`PID_NS` |
| `9003` | `fs/namespace.c`, `KernelSU/kernel/selinux/selinux.c` | +28 / −0 | Murni penambahan (pengecualian `droidspacesd`) |
| `9004` | `raviole_defconfig` | +2 / −2 | Hanya teks `LOCALVERSION` |
| `9005` | `KernelSU/kernel/core/init.c` | +1 / −1 | Hanya teks banner log |

#### Config yang dihidupkan Nusantara (di defconfig stok mati)

| Simbol | Stok | Nusantara | Gunanya untuk DroidSpaces |
|---|---|---|---|
| `CONFIG_UTS_NS` | `# not set` | `=y` | Hostname container |
| `CONFIG_PID_NS` | `# not set` | `=y` | PID namespace (init container = PID 1) |
| `CONFIG_SYSVIPC` + `CONFIG_POSIX_MQUEUE` | tidak ada | `=y` | SysV/POSIX IPC (wajib patch `9001`) |
| `CONFIG_IPC_NS` + `CONFIG_USER_NS` | tidak ada | `=y` | IPC & user namespace |
| `CONFIG_DEVTMPFS` | tidak ada | `=y` | `/dev` di dalam container |
| `CONFIG_NETFILTER_ADVANCED` | tidak ada | `=y` | Membuka opsi XT (syarat NAT/UFW) |
| `CONFIG_NETFILTER_XT_MATCH_ADDRTYPE` | tidak ada | `=y` | NAT keluar |
| `CONFIG_IP6_NF_NAT`, `CONFIG_IP6_NF_TARGET_MASQUERADE` | tidak ada | `=y` | NAT IPv6 |
| `CONFIG_IP_NF_TARGET_REJECT` + `CONFIG_IP6_NF_TARGET_REJECT` | `=y` (sudah ada) | `=y` | REJECT v4/v6 — pengganti nama lama `NETFILTER_XT_TARGET_REJECT` (tidak ada di 6.1) |
| `CONFIG_NETFILTER_XT_TARGET_LOG`, `MATCH_RECENT` | tidak ada | `=y` | UFW + fail2ban |
| `CONFIG_TMPFS_XATTR`, `CONFIG_TMPFS_POSIX_ACL` | tidak ada | `=y` | xattr/ACL di tmpfs (rootfs NixOS) |
| `CONFIG_MACVLAN`, `CONFIG_IP_SET*`, `CONFIG_NETFILTER_XT_SET` | tidak ada | `=y` (via `configs/droidspaces.requirements`) | Jaringan container, UFW, fail2ban |

#### Yang tetap TIDAK tersedia — batas GKI, bukan keputusan Nusantara

| Simbol | Fitur DroidSpaces yang hilang | Status di defconfig **stok** | Alasan tetap mati |
|---|---|---|---|
| `CONFIG_CFS_BANDWIDTH` | `droidspaces --cpus`, batas CPU | **tidak ada** | Mengubah ukuran struct scheduler → CRC ekspor bergeser (±4.000 simbol pada 5.15 menurut dokumen DroidSpaces) → modul vendor gagal dimuat → bootloop |
| `CONFIG_CGROUP_PIDS` | `--pids-limit` | **tidak ada** | Sama (mengubah struct cgroup) |
| `CONFIG_MEMCG` + `MEMCG_SWAP` | Limit memori, `memory.current` | **tidak ada** (walau `gki_defconfig` punya `MEMCG=y`) | Bawaan defconfig Pixel 6 yang dibuat ramping, bukan akibat patch Nusantara |

Praktiknya: container tetap berjalan penuh, tetapi tiga jenis **pembatasan** (CPU / memori / jumlah PID) dilewati. Hal ini juga sudah dicatat di dokumen resmi DroidSpaces (`Documentation/Kernel-Configuration.md`).

> **Kesimpulan:** Nusantara bukan kernel "tanpa fitur". Ia adalah kernel stok + namespace/IPC/jaringan container, minus tiga limit yang memang tidak mungkin diaktifkan di GKI tanpa merusak kecocokan modul vendor.

### 3.2 "Tabrakan" yang Dimaksud Developer = SUSFS Mount-Hiding

Satu-satunya konflik yang tertulis resmi ada di `droidspaces-oss/Documentation/Installation-Android.md:25`:

> *"SuSFS is not supported. If you use it anyway, turn off **'Hide sus mounts for all processes'** in its settings or containers will not boot, and do not report bugs seen with it enabled."*

Cara kerjanya: SUSFS menyembunyikan mount milik proses non-su, sedangkan container butuh melihat **mount tree asli**. Kalau disembunyikan, rootfs tidak ketemu dan container gagal boot. Jadi ini konflik *perilaku*, bukan fitur kernel yang dihapus.

Patch `9003` mengecualikan domain `u:r:droidspacesd:s0` dari `susfs_get_non_sus_mnt_id`/`_mnt` (`fs/namespace.c`) dan mendaftarkan SID-nya (`KernelSU/kernel/selinux/selinux.c`). Hasilnya:

- Daemon/container DroidSpaces tetap melihat mount tree asli;
- Root-hiding untuk aplikasi lain tetap berjalan normal;
- Default yang paling aman tetap: toggle SUSFS *"Hide sus mounts for all processes"* **OFF**.

> Catatan: pengecualian ini terikat pada **nama domain**. Kalau suatu saat upstream mengganti nama `droidspacesd`, patch tetap terpasang rapi tapi tidak mengenai sasaran. Jika container gagal boot saat toggle menyala, matikan toggle tersebut dan cek `configs/droidspaces.source`.

### 3.3 Cara Mengecek Sendiri

```bash
# 1. Tidak ada fitur yang dibuang: cek baris '-' pada defconfig hasil patch
git -C kernel diff --stat -- arch/arm64/configs/raviole_defconfig

# 2. Config yang dibutuhkan benar-benar aktif di build
grep -E '^CONFIG_(SYSVIPC|IPC_NS|PID_NS|UTS_NS|MACVLAN|IP_SET)=' kernel/out/.config

# 3. Batas ABI tetap terjaga (output harus kosong)
grep -E '^CONFIG_(CFS_BANDWIDTH|CGROUP_PIDS)=y' kernel/out/.config

# 4. Ukuran struct task_struct tidak berubah (sysvsem/sysvshm memakai slot padding)
grep -n 'ANDROID_KABI_USE(6' kernel/include/linux/sched.h
```

---

## 4. Urutan Proses di GitHub Actions

1. **Bersihkan disk** — Hapus paket bawaan runner yang tidak dipakai (menghemat ±25 GB).
2. **Install paket** — Pasang compiler pendukung (`bc`, `bison`, `flex`, `cpio`, `dwarves`, `kmod`, `libssl-dev`, `libncurses-dev`, `rsync`, `wget`, `zip`, `python3`).
3. **Clone source** — Ambil source kernel, scripts, KernelSU, dan AnyKernel3 (bisa di-pin manual).
4. **Pasang patch** — Terapkan `9001` sampai `9005` secara berurutan (`patch -p1 --batch --forward -F 3`).
5. **Gabung config DroidSpaces** — Masukkan 20 config dari `configs/droidspaces.requirements`. Jika ada config terlarang (`CFS_BANDWIDTH`/`CGROUP_PIDS`), build langsung dibatalkan.
6. **Branding & cek keamanan AK3** — Set `kernel.string` lalu cek `device.name` (`oriole`/`raven`/`bluejay`), `do.devicecheck=1`, `do.modules=0`, dan `flash_generic dtbo`.
7. **Build kernel** — Compile dengan `CLANG_SOURCE=aosp IS_RELEASE=1 KSU=1 ZIPNAME=Nusantara`.
8. **Quality gate** — Cek ulang `out/.config` untuk memastikan semua syarat config DroidSpaces aktif (`=y`).
9. **Kemas file** — Simpan zip, `checksums.txt`, dan `meta.json` sebagai paket output.
10. **Smoke test artifact** — `.github/scripts/smoke_test.py` (stdlib, ±9 detik): CRC seluruh entri zip, `kernel.string` + device-check AK3, banner `Linux version …-Nusantara` **di dalam** Image (LZ4 legacy didekode tanpa tool eksternal), magic `dtb`/`dtbo.img`, dan sha256 zip vs `checksums.txt`. Gagal di sini = build merah → zip rusak tidak pernah terbit.
11. **Upload artifact** — Retensi 14 hari; `build-log-failed` 3 hari hanya bila merah.
12. **Job rilis (terpisah, satu-satunya pemegang `contents: write`)** — Susun changelog lengkap, cek duplikat sha256 terhadap rilis terakhir, buat tag `nusantara-gs101-r<N>` + zip + `checksums.txt`.
13. **Update `CHANGELOG.md` + `.upstream-state.json`** — Commit oleh `github-actions[bot]` (`[skip ci]`), sehingga riwayat changelog menumpuk di repo, bukan hanya di halaman Releases.

**Jadwal & pemicu:** push `patches/**` atau `configs/**` • manual *Run workflow* • cron mingguan `0 8 * * 0` (Minggu 08:00 UTC / ±15:00 WIB) • dispatch dari workflow `sync-droidspaces`.

### 4.1 Sinkronisasi DroidSpaces Otomatis (`sync-droidspaces.yml`)
Setiap hari jam **02:00 UTC**, workflow ini mengecek repo `ravindu644/droidspaces-oss`. Jika ada syarat config GKI baru di `Documentation/Kernel-Configuration.md`, file `configs/` otomatis di-update dan CI langsung menjalankan build baru. Jika file patch kABI upstream yang berubah, CI **tidak** akan menimpanya sembarangan, melainkan membuka **Issue** supaya bisa dicek manual dulu (karena `patches/9001` memakai slot 6–8).

**Resolusi simbol (sejak build #12).** Dua lapis penjaga mencegah "simbol hantu":

1. **Alias nama lama** — Dokumen upstream mendukung kernel 3.10+, jadi masih menulis `CONFIG_NETFILTER_XT_TARGET_REJECT`. Simbol itu **tidak ada** di 6.1 (dipecah menjadi `IP_NF_TARGET_REJECT` + `IP6_NF_TARGET_REJECT`); `droidspaces_sync.py` memetakannya otomatis lewat tabel `RENAMED`.
2. **Indeks Kconfig** — Sebelum merge, CI membangun indeks `^config`/`^menuconfig` dari seluruh `Kconfig*` di tree. Simbol yang tidak ada di indeks dilewati dengan `::warning::` dan dicatat di step summary; hanya simbol yang benar-benar ada yang masuk `requirements.resolved` dan di-gate. Tanpa ini, Kconfig membuang simbol secara diam-diam dan gate gagal tanpa sebab jelas (persis kasus build #12).

### 4.2 Changelog & Anti-Rilis-Duplikat
Setiap rilis menampilkan perubahan commit upstream (lewat GitHub Compare API), daftar commit repo, versi SUSFS/KernelSU/Clang, daftar patch, dan checksum. Jika zip yang dihasilkan sama persis (*byte-identik*) dengan rilis sebelumnya, rilis baru tidak dibuat kecuali diisi `force_release=1`.

---

## 5. Cek File Sebelum Flash (Penting!)

CI sudah menjalankan pemeriksaan isi zip secara otomatis (lihat §4 langkah 10: smoke test). Blok di bawah ini untuk verifikasi manual di sisi kamu — tetap wajib sebelum flash.

```bash
# 1. Cocokkan checksum dengan yang ada di halaman Releases
sha256sum Nusantara-gs101-ksu-release.zip

# 2. Pastikan isi zip dan namanya sudah benar
unzip -l Nusantara-gs101-ksu-release.zip
unzip -p Nusantara-gs101-ksu-release.zip anykernel.sh | grep kernel.string
# Harusnya muncul: kernel.string=Nusantara Kernel by jrjmt

# 3. Cek banner Nusantara di dalam Image kernel
python3 - <<'PY'
import zipfile, re, gzip
z = zipfile.ZipFile('Nusantara-gs101-ksu-release.zip')
img = z.read('Image')
try:
    img = gzip.decompress(img)
except OSError:
    pass
print('ksu_handle_*    :', len(set(re.findall(rb'ksu_handle_[a-z_]+', img))))
print('susfs_*         :', len(set(re.findall(rb'\bsusfs_[a-z_]+', img))))
print('banner Nusantara:', b'Nusantara Kernel by jrjmt' in img)
PY

# 4. Setelah selesai flash dan HP menyala (pakai shell root):
dmesg | grep Nusantara
cat /proc/version
```

---

## 6. Cara Flash

1. Unduh file zip dari halaman **Releases** (`nusantara-gs101-rN`), lalu cek SHA256-nya.
2. Simpan zip di `/sdcard/Download`.
3. (Opsional) Jalankan **Check Requirements** di aplikasi DroidSpaces terlebih dahulu.
4. Masuk ke Recovery (TWRP atau Lineage Recovery → *Apply update* → *Apply from SDcard*).
5. Pilih file zip dan flash. AnyKernel3 otomatis mengecek tipe HP (`oriole`/`raven`/`bluejay`).
6. Reboot ke sistem, cek banner lewat `dmesg | grep Nusantara`, lalu buka aplikasi **KernelSU Manager** (`me.weishu.kernelsu`).
7. (Opsional) Atur SUSFS lewat aplikasi pendukungnya. Jika menyalakan *"Hide sus mounts for all processes"*, container DroidSpaces tetap bisa boot berkat patch `9003` — namun default yang disarankan tetap **OFF** (§3.2).

---

## 7. Kalau Ada Masalah (Recovery)

| Masalah | Solusi |
|---|---|
| Ada bug setelah flash Nusantara | Flash kembali file zip build sebelumnya yang sudah terbukti stabil. |
| HP bootloop | Flash ulang `boot.img` bawaan via fastboot: `fastboot flash boot boot-stock-gs101.img`. |
| Artifact sudah hilang (>14 hari) | Unduh langsung dari tab **Releases** karena tersimpan permanen di sana. |

---

## 8. Troubleshooting & Catatan Penting

- **Build di GitHub Actions gagal (merah):** Unduh artifact `build-log-failed` untuk melihat baris errornya (apakah patch gagal pasang atau error compile).
- **App DroidSpaces "Check Requirements" gagal:** Baca §3.1 — `--cpus`, `--pids-limit`, dan limit memori memang **tidak akan pernah** aktif di kernel ini (batas kABI). Yang wajib hijau adalah namespace/IPC/jaringan.
- **Container gagal boot padahal namespace/IPC hijau:** Cek toggle SUSFS *"Hide sus mounts for all processes"*. Jika tetap gagal meski ada `9003`, kemungkinan nama domain `droidspacesd` berubah di upstream (§3.2) — matikan toggle lalu cek Issue dari `sync-droidspaces`.
- **Rilis tidak muncul padahal build hijau:** Zip yang dihasilkan identik dengan rilis terakhir (anti-duplikat, §4.2). Jalankan manual dengan `force_release=1` jika tetap ingin menerbitkan rilis baru.
- **Gate `MISSING: CONFIG_…`:** Simbol diminta tapi tidak muncul di `out/.config`. Unduh artifact `build-log-failed` (kini memuat `build.log` + `out/.config` + `requirements.resolved`), lalu cek apakah simbol benar-benar ada di tree: `grep -rn '^config SYMBOL' kernel --include='Kconfig*'`. Bila nama sudah berubah di kernel baru, tambahkan pemetaannya ke `RENAMED` di `.github/scripts/droidspaces_sync.py`.
- **`sync-droidspaces` merah:** Biasanya format dokumen upstream berubah (heading `## GKI kernels` / `### Step 2` hilang). Skrip sengaja berhenti agar tidak menulis file config yang kosong.

---

## 9. Kamus Istilah Singkat

* **GKI (Generic Kernel Image):** Inti kernel Android standar; driver khusus bawaan pabrik ada di modul vendor.
* **KMI (Kernel Module Interface):** Aturan kecocokan antara kernel inti dan modul vendor (contoh: `android14-6.1`).
* **kABI padding:** Slot cadangan (`ANDROID_KABI_RESERVE`) di struct inti yang disediakan Google; patch `9001` memakainya agar `CONFIG_SYSVIPC` aktif tanpa menggeser offset yang dibaca modul vendor.
* **DroidSpaces:** Runtime container Android (app + CLI + daemon `droidspacesd`); butuh namespace, IPC, devtmpfs, dan aturan SELinux — bukan source kernel terpisah.
* **SUSFS:** Lapisan tambahan buatan simonpunk untuk menyembunyikan jejak root dari aplikasi.
* **AnyKernel3 (AK3):** Sistem zip universal yang bertugas membongkar dan memasang ulang `boot.img` langsung di recovery.
* **Artifact vs Release:** Artifact itu tempat simpan sementara (14 hari), sedangkan Release tersimpan permanen di halaman publik GitHub.

---

*Repo: `jrjmt/raviole` — Nusantara Kernel by jrjmt.*