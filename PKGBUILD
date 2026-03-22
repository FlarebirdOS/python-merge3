pkgname=python-merge3
pkgver=0.0.16
pkgrel=1
pkgdesc="Python implementation of 3-way merge"
arch=('x86_64')
url="https://github.com/breezy-team/merge3"
license=('GPL-2.0-or-later')
depends=('python')
makedepends=(
    'python-build'
    'python-installer'
    'python-setuptools'
    'python-wheel'
)
source=(https://github.com/breezy-team/merge3/archive/v${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(bfaab019ab2ea4e93550f6150c0a49fe8590b2505cb9bd09793ff3aa894ffe20)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
