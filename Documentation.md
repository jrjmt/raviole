# DOKUMENTASI LENGKAP — Nusantara Kernel (gs101 / Pixel 6)

> **NUSANTARA KERNEL • by jrjmt**
> Kernel android14-6.1 device-matched untuk Pixel 6 / 6 Pro (raviole; 6a/bluejay juga dilindungi device-check AK3),
> driver root **KernelSU fork** + integrasi **SUSFS**, dibangun otomatis oleh CI dengan sumber upstream yang selalu segar.

---

## 0. KREDIT & ATRIBUSI — wajib dibaca

Nusantara adalah *rebrand* di atas kerja komunitas. **Tidak ada satu komponen upstream yang semantiknya diubah.**
Kredit tangan-pertama (paling berpengaruh teratas):

| Pihak | Karya | Peran di Nusantara |
|---|---|---|
| **Reinazhard** | `guacamole_sickness` (branch `staging`) | Sumber tree kernel utama (android14-6.1, tuning Pixel 6, slot kABI) |
| **Reinazhard** | `KernelSU` (branch `fork`) | Driver root bawaan Nusantara — sudah mengandung integrasi KernelSU × SUSFS matang |
| **Reinazhard** | `scripts/raviole/build.sh` + `AnyKernel3` | Logika build device-matched + pack zip flashable |
| **simonpunk** | `susfs4ksu` (GitLab) | SUSFS — lapisan root-hiding (keluarga ABI v2.3) |
| **tiann (Weishu)** | `KernelSU` | Proyek induk driver root & manager resmi `me.weishu.kernelsu` |
| **osm0sis dkk** | AnyKernel3 upstream | Kerangka flashable zip (AK3) universal yang ditopang seluruh ekosistem |
| **Tim DroidSpaces** | aplikasi & spesifikasi config | Tujuan kompatibilitas patch 9002/9003 (namespace/IPC/exempt daemon susfs) |
| **AOSP / Google** | prebuilt clang | Toolchain build (`CLANG_SOURCE=aosp`) |
| **jrjmt** | repo `raviole` ini | Resep CI, patch 9004–9005 (identitas Nusantara), dokumentasi & rilis |

Lisensi keseluruhan: **GPL-2.0** (pewarisan upstream). Kredit ini juga tercantum di `README-CI.md`
dan di body setiap rilis otomatis.

### Apa persisnya yang Nusantara ubah dari upstream (transparansi mutlak)

1. `9004` → `CONFIG_LOCALVERSION="-Nusantara"` (1 baris defconfig — nama kernel).
2. `9005` → banner dmesg `Nusantara Kernel by jrjmt || welcome to KernelSU …` (1 baris string `pr_info`).
3. `kernel.string` di `anykernel.sh` → `Nusantara Kernel by jrjmt` (sed di CI, bukan patch source).
4. Nama zip/artifact/workflow → *Nusantara*.

**Yang TIDAK pernah disentuh:** `KSU_VERSION` (gating fitur manager), `KSU_PACKAGE_NAME`
(deteksi manager APK), kode driver root, struct selinux/susfs, tuning defconfig — semuanya
milik upstream utuh.

---

## 1. Identitas kernel — di mana apa muncul

| Permukaan | Nilai di Nusantara |
|---|---|
| `uname -r` / `/proc/version` | memuat `-Nusantara` |
| `dmesg` saat boot | `Nusantara Kernel by jrjmt \|\| welcome to KernelSU version ..., package name me.weishu.kernelsu` |
| Layar flash (ui_print AK3) | `kernel.string=Nusantara Kernel by jrjmt` |
| Nama zip | `Nusantara-gs101-ksu-release.zip` |
| Nama artifact Actions | `nusantara-gs101-ksu-release-droidspaces` |
| Nama release otomatis | `Nusantara gs101 r<N>` (tag `nusantara-gs101-r<N>`) |
| Nama repo / workflow | `jrjmt/raviole` / `build-nusantara-droidspaces` |

## 2. Arsitektur build (pola "resep", bukan fork)

```text
jrjmt/raviole  (±60 KB — resep)
 ├── .github/workflows/build-kernel.yml   ← otak CI
 ├── patches/9001…9005                    ← lapisan kompos
 └── README-CI.md + DOKUMENTASI.md        ← dokumentasi

          └── saat CI jalan, runner meng-clone segar:
                ├─ [https://github.com/Reinazhard/guacamole_sickness](https://github.com/Reinazhard/guacamole_sickness)  @staging  → tree kernel utama
                ├─ [https://github.com/Reinazhard/scripts](https://github.com/Reinazhard/scripts)                       → build.sh raviole
                ├─ [https://github.com/Reinazhard/KernelSU](https://github.com/Reinazhard/KernelSU)            @fork     → kernel/KernelSU (driver root)
                └─ [https://github.com/Reinazhard/AnyKernel3](https://github.com/Reinazhard/AnyKernel3)                    → kernel/AnyKernel3 (pembungkus zip)