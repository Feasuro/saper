# Maintainer: Feasuro <feasuro at pm dot me>
pkgname=pysaper
pkgver=1.2
pkgrel=1
pkgdesc='Saper game python implementation.'
arch=(any)
url="https://github.com/Feasuro/saper"
license=('GPL-3.0-or-later')
depends=('python-pyqt6')
makedepends=('git' 'python-setuptools' 'python-build' 'python-installer')
source=("${pkgname}::git+${url}.git")
sha256sums=('SKIP')

pkgver() {
  cd "${pkgname}"
  ( set -o pipefail
    git describe --tags 2>/dev/null | sed 's/^v//;s/-/.r/;s/-/./' ||
    printf "0.r%s.%s" "$(git rev-list --count HEAD)" "$(git rev-parse --short=7 HEAD)"
  )
}

prepare() {
  cd "${srcdir}/${pkgname}"
  sed -i "3s/^\(Version=\).*/\1${pkgver}/" "${pkgname}.desktop"
}

build() {
  cd "${srcdir}/${pkgname}"
  python -m build --wheel --no-isolation
}

package() {
  cd "${srcdir}/${pkgname}"
  python -m installer --destdir="${pkgdir}" dist/*.whl
  install -Dm0666 /dev/null "${pkgdir}/var/games/pysaper/records.csv"
  install -Dm0644 "resources/mine.png" "${pkgdir}/usr/share/icons/hicolor/96x96/apps/${pkgname}.png"
  install -Dm0644 -t "${pkgdir}/usr/share/applications/" "${pkgname}.desktop"
}
