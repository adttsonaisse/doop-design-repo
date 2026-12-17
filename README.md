# doop-design-repo

Repository `pacman` custom untuk Arch Linux yang berisi paket **`doop-design-bin`** (repack dari paket `.deb` Linux `x64` resmi [doop-design/doop](https://github.com/doop-design/doop) / [doop.design](https://doop.design/download)).

Paket ini dibuat dengan membongkar langsung `.deb` resmi `doop_<ver>_amd64.deb` menjadi `.pkg.tar.zst` tanpa kompilasi ulang, lengkap dengan binary `/usr/bin/doop-desktop` beserta symlink `/usr/bin/doop` dan `/usr/bin/doop-design`, file `.desktop` (`doop://` deep-link handler), ikon `hicolor`, serta lisensi AGPL-3.0 upstream.

Satu workflow GitHub Actions berjalan setiap 4 jam (dan bisa dipicu manual lewat **Actions -> Build & publish doop-design-repo -> Run workflow**):

1. cek rilis desktop stable terbaru upstream lewat GitHub API (`doop-design/doop`);
2. kalau versi atau SHA-256 `.deb` berubah (atau asset/DB belum terbit), perbarui `pkgver`, `pkgrel`, `source`, dan `sha256sums` di `PKGBUILD`;
3. build di container `archlinux:base-devel` sebagai user non-root;
4. buat database `pacman` dengan `repo-add`;
5. ubah symlink `.db` dan `.files` jadi file biasa (GitHub Releases tidak menyimpan symlink);
6. upload paket + database ke **satu tag tetap bernama `repo`**;
7. commit `PKGBUILD` ke branch `main`.

Karena tag-nya tetap, URL di `pacman.conf` tidak pernah berubah.

## Install

### 1. Tambahkan repo ke `/etc/pacman.conf`

Taruh di bagian bawah `/etc/pacman.conf`:

```ini
[doop-design-repo]
SigLevel = Optional TrustAll
Server = https://github.com/adttsonaisse/doop-design-repo/releases/download/repo
```

`SigLevel = Optional TrustAll` diperlukan karena database dan paket di repo ini tidak ditandatangani dengan kunci PGP.

### 2. Sinkronkan database dan install

```bash
sudo pacman -Syu doop-design-bin
```

> Hindari menjalankan `pacman -Sy` diikuti `pacman -S <paket>` secara terpisah dalam jangka panjang karena berisiko menyebabkan *partial upgrade*. Memakai `pacman -Syu` sekali jalan lebih aman.

### 3. Jalankan

```bash
doop-design
```

Atau `doop` / `doop-desktop`, maupun lewat menu aplikasi (`doop`).

Paket ini hanya tersedia untuk arsitektur `x86_64`.

## Update

Workflow terjadwal otomatis mengecek rilis desktop stable baru setiap 4 jam. Untuk memperbarui paket di sistem kamu:

```bash
sudo pacman -Syu
```

## Build Lokal

Kalau ingin mencoba build paket secara manual di Arch Linux:

```bash
makepkg --noconfirm --clean --nodeps
```
