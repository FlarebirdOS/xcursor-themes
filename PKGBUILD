pkgname=xcursor-themes
pkgver=1.0.7
pkgrel=1
pkgdesc="X.org Cursor themes"
arch=('x86_64')
url="https://xorg.freedesktop.org/"
license=('HPND-sell-variant')
makedepends=(
    'pkgconf'
    'xorg-util-macros'
    'xorg-xcursorgen'
)
source=(https://www.x.org/pub/individual/data/${pkgname}-${pkgver}.tar.xz)
sha256sums=(95bae8f48823d894a05bf42dfbf453674ab7dbdeb11e2bc079e8525ad47378c8)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
