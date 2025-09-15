pkgname=graphene
pkgver=1.10.8
pkgrel=1
pkgdesc="Thin layer of graphic data types"
arch=('x86_64')
url="https://ebassi.github.io/graphene/"
license=('MIT')
depends=(
    'glib2'
    'glibc'
)
makedepends=(
    'gobject-introspection'
    'meson'
)
source=(https://download.gnome.org/sources/graphene/${pkgver%.*}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(a37bb0e78a419dcbeaa9c7027bcff52f5ec2367c25ec859da31dfde2928f279a)

build() {
    cd ${pkgname}-${pkgver}

    local meson_args=(
        -D installed_tests=false
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}-${pkgver}

    ${meson_install} ${pkgdir}
}
