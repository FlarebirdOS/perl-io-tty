pkgname=perl-io-tty
pkgver=1.20
pkgrel=1
pkgdesc="Provide an interface to TTYs and PTYs"
arch=('x86_64')
url="https://search.cpan.org/dist/IO-Tty/"
license=('(GPL-1.0-or-later OR Artistic-1.0-Perl) AND BSD-2-Clause')
depends=('glibc')
options=('!emptydirs')
source=(https://search.cpan.org/CPAN/authors/id/T/TO/TODDR/IO-Tty-${pkgver}.tar.gz)
sha256sums=(b15309fc85623893289cb9b2b88dfa9ed1e69156b75f29938553a45be6d730af)

build() {
    cd IO-Tty-${pkgver}

    perl Makefile.PL

    make
}

package() {
    cd IO-Tty-${pkgver}

    make DESTDIR=${pkgdir} install
}
