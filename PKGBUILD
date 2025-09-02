pkgname=cryptsetup
pkgver=2.8.1
pkgrel=1
pkgdesc="Userspace setup tool for transparent encryption of block devices using dm-crypt"
arch=('x86_64')
url="https://gitlab.com/cryptsetup/cryptsetup/"
license=(
    'GPL-2.0-or-later'
    'LGPL-2.1-or-later'
)
depends=(
    'device-mapper'
    'glibc'
    'json-c'
    'libpwquality'
    'openssl'
    'popt'
    'util-linux-libs'
)
makedepends=(
    'asciidoctor'
    'util-linux'
)
options=('!emptydirs')
source=(https://www.kernel.org/pub/linux/utils/cryptsetup/v${pkgver%.*}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(2c3379eb76597dcab50911449b013e2697c4bffcc716dbbf0d9b0e8fbbb46fb4)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --enable-pwquality
        --disable-ssh-token
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
