# Maintainer: Marcel Röthke <marcel.roethke@haw-hamburg.de>

pkgname=rtrlib-git
pkgver=0.8.0.r59.g03a6dd7
pkgrel=1
pkgdesc="RPKI-RTR client library"
arch=(x86_64 i686 aarch64 armv7h)
url="https://github.com/rtrlib/rtrlib"
license=('MIT')
depends=(libssh)
makedepends=(cmake doxygen)
checkdepends=(cmocka)
options=(strip)
conflicts=(rtrlib-git)
provides=(rtrlib-git)
source=("git+https://gitea.classfun.cn:4443/mirrors/rtrlib")
md5sums=('SKIP')

pkgver() {
    cd "${srcdir}/rtrlib"
    git describe --long --tags | sed 's/^[vV]//;s/\([^-]*-g\)/r\1/;s/-/./g'
}

build() {
    cmake \
        -DCMAKE_POLICY_VERSION_MINIMUM=3.5 \
        -DCMAKE_C_FLAGS:STRING="${CFLAGS}" \
        -DCMAKE_CXX_FLAGS:STRING="${CXXFLAGS}" \
        -DCMAKE_EXE_LINKER_FLAGS:STRING="${LDFLAGS}" \
        -DCMAKE_SHARED_LINKER_FLAGS:STRING="${LDFLAGS}" \
        -DCMAKE_INSTALL_PREFIX=/usr \
        -DCMAKE_INSTALL_LIBDIR:STRING=lib \
        -S "${srcdir}/rtrlib" \
        -B "${srcdir}/build"
    make -C "${srcdir}/build"
}

package() {
    cd "${srcdir}/rtrlib"
    make -C "${srcdir}/build" DESTDIR="${pkgdir}" install
    find "${pkgdir}/usr/share/doc" -type f | xargs sed -i \
	-e "s,${srcdir}/rtrlib/rtrlib/,rtrlib/,g" \
	-e "s,${srcdir}/rtrlib ,rtrlib ,g" \
	-e "s,${srcdir},,g"
    install -D -m644 LICENSE "${pkgdir}/usr/share/licenses/rtrlib/LICENSE"
}
