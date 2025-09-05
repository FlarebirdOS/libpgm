pkgname=libpgm
pkgver=5.3.128
pkgrel=1
pkgdesc="Library implementing the Pragmatic General Multicast (PGM, RFC3208) reliable transport protocol (OpenPGM)"
arch=('x86_64')
url="https://github.com/steve-o/openpgm"
license=('LGPL-2.1-or-later')
depends=('glibc')
makedepends=('python')
source=(https://github.com/steve-o/openpgm/archive/refs/tags/release-${pkgver//./-}/openpgm-release-${pkgver//./-}.tar.gz)
sha256sums=(8d707ef8dda45f4a7bc91016d7f2fed6a418637185d76c7ab30b306499c6d393)

prepare() {
    cd openpgm-release-${pkgver//./-}/openpgm/pgm

    autoreconf -fi

    mv openpgm-5.2.pc.in openpgm-5.3.pc.in
}

build() {
    cd openpgm-release-${pkgver//./-}/openpgm/pgm

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd openpgm-release-${pkgver//./-}/openpgm/pgm

    make DESTDIR=${pkgdir} install
}
