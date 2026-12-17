# Maintainer: adttsonaisse <adttsonaisse@users.noreply.github.com>
# Repack dari .deb resmi upstream (doop-design/doop). Tidak memakai debtap dan tidak build dari source.

pkgname=doop-design-bin
pkgver=0.17.1
pkgrel=1
pkgdesc='Doop — open-source multiplayer AI design canvas (repack dari .deb resmi doop.design)'
arch=('x86_64')
url='https://doop.design'
license=('AGPL-3.0-only')
provides=('doop' 'doop-desktop' 'doop-design')
conflicts=('doop' 'doop-bin' 'doop-desktop' 'doop-desktop-bin' 'doop-design' 'doop-appimage' 'doop-design-appimage')
depends=(
  'alsa-lib'
  'at-spi2-core'
  'cairo'
  'dbus'
  'gcc-libs'
  'gdk-pixbuf2'
  'glib2'
  'glibc'
  'gtk3'
  'gtk4'
  'hicolor-icon-theme'
  'libcups'
  'libdrm'
  'libxkbcommon'
  'mesa'
  'nss'
  'pango'
  'xdg-utils'
)
optdepends=(
  'gstreamer: dukungan media/asset tambahan untuk Tauri'
  'libsecret: penyimpanan kredensial melalui Secret Service'
)
options=('!strip' '!debug')
_deb="doop_${pkgver}_amd64.deb"
noextract=("${_deb}")
source=(
  "${_deb}::https://github.com/doop-design/doop/releases/download/desktop-v0.17.1/doop_0.17.1_amd64.deb"
  "${pkgname}-${pkgver}-LICENSE::https://raw.githubusercontent.com/doop-design/doop/desktop-v0.17.1/LICENSE"
)
sha256sums=(
  '832c083339fae32c29ce795796b0124fdf26ef860d0fd0c466ef1926f7f9aa98'
  '0d96a4ff68ad6d4b6f1f30f713b18d5184912ba8dd389f86aa7710db079abcb0'
)

prepare() {
  cd "$srcdir"

  # File .deb adalah arsip ar. Keluarkan control.tar.* dan data.tar.*
  bsdtar -xf "$_deb"
}

package() {
  cd "$srcdir"

  if ! compgen -G 'data.tar.*' > /dev/null; then
    echo 'data.tar.* tidak ditemukan setelah ekstraksi .deb' >&2
    return 1
  fi

  # Isi data.tar.* langsung diekstrak ke pkgdir dengan ownership root:root
  bsdtar --no-same-owner -xf data.tar.* -C "$pkgdir"
  chown -Rh 0:0 "$pkgdir"

  if [[ ! -f "$pkgdir/usr/share/doop/doop-desktop" ]]; then
    echo 'Binary /usr/share/doop/doop-desktop tidak ditemukan setelah ekstraksi .deb' >&2
    return 1
  fi

  # Normalisasi izin direktori & file tanpa mengikuti symlink
  find "$pkgdir" -type d -exec chmod 755 {} +
  find "$pkgdir" -type f -perm /111 -exec chmod a+x {} +
  find "$pkgdir" -type f \( -name '*.so' -o -name '*.so.*' \) -exec chmod a+x {} +
  find "$pkgdir" -type f \( -name '*.desktop' -o -name '*.png' -o -name '*.svg' -o -name '*.json' -o -name '*.ico' -o -name '*.xml' -o -name '*.md' -o -name '*.pak' -o -name '*.dat' -o -name '*.bin' \) -exec chmod 644 {} +

  chmod 755 "$pkgdir/usr/share/doop/doop-desktop"

  # Arch Linux mendukung unprivileged user namespaces secara default,
  # jadi chrome-sandbox cukup 0755 (tanpa SUID).
  if [[ -f "$pkgdir/usr/share/doop/chrome-sandbox" ]]; then
    chmod 755 "$pkgdir/usr/share/doop/chrome-sandbox"
  fi

  # Pastikan symlink /usr/bin/doop-desktop ada + tambahkan alias doop & doop-design
  install -d "$pkgdir/usr/bin"
  if [[ ! -e "$pkgdir/usr/bin/doop-desktop" ]]; then
    ln -sfn /usr/share/doop/doop-desktop "$pkgdir/usr/bin/doop-desktop"
  fi
  ln -sfn doop-desktop "$pkgdir/usr/bin/doop"
  ln -sfn doop-desktop "$pkgdir/usr/bin/doop-design"

  # Pastikan nilai MimeType di .desktop diakhiri ';' sesuai standar FreeDesktop
  if [[ -f "$pkgdir/usr/share/applications/doop.desktop" ]]; then
    sed -i -E 's/^(MimeType=.*[^;])$/\1;/' "$pkgdir/usr/share/applications/doop.desktop"
  fi

  # Pastikan semua file tidak world/group writable
  find "$pkgdir" ! -type l -exec chmod go-w {} +

  # Pasang lisensi AGPL-3.0 upstream
  install -Dm644 "${pkgname}-${pkgver}-LICENSE" "$pkgdir/usr/share/licenses/${pkgname}/LICENSE"
}
