pkgname=linux-pam
pkgver=1.7.1
pkgrel=1
pkgdesc="PAM (Pluggable Authentication Modules) library"
arch=('x86_64')
url="http://linux-pam.org"
license=('GPL-2.0-only')
depends=(
    'gdbm'
    'glibc'
    'libxcrypt'
    'openssl'
    'systemd-libs'
)
makedepends=(
    'docbook-xml'
    'docbook5-xml'
    'docbook-xsl'
    'flex'
    'gettext'
    'libxslt'
    'lynx'
    'meson')
backup=(etc/security/{access,faillock,group,limits,namespace,pam_env,pwhistory,time}.conf
    etc/environment
    etc/pam.d/{other,system-account,system-auth,system-password,system-session})
source=(https://github.com/linux-pam/linux-pam/releases/download/v${pkgver}/Linux-PAM-${pkgver}.tar.xz
    other
    system-account
    system-auth
    system-password
    system-session)
sha256sums=(21dbcec6e01dd578f14789eac9024a18941e6f2702a05cf91b28c232eeb26ab0
    d24233adb447733d7e4c646d5bf7931f5e5c059dd371521bd731e0200eeb6c27
    3628676b2514e65687ba33e4749d13ab9605e26f5a84ad27b46d29c18eeac89f
    a13a32761685a9bd39a0a17b222b56a18e25cb475f0b582ca4f2e78e8dadc4cb
    c020b5338a944cdf48ef9d6841e4b292991334ce22b056b5e03a308aaec0df76
    a05162d8bd8eb75c5352aa3381ae9979bff5dd69a000d14d925269d1fef66c6f)

prepare() {
    cd Linux-PAM-${pkgver}

    sed -e "s/'elinks'/'lynx'/"                       \
        -e "s/'-no-numbering', '-no-references'/      \
            '-force-html', '-nonumbers', '-stdin'/"   \
        -i meson.build
}

build() {
    cd Linux-PAM-${pkgver}

    local meson_args=(
        -D docdir=/usr/share/doc/Linux-PAM-${pkgver}
        -D selinux=disabled
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd Linux-PAM-${pkgver}

    ${meson_install} ${pkgdir}

    chmod -v 4755 ${pkgdir}/usr/sbin/unix_chkpwd

    for pamfile in other system-{account,auth,password,session}
    do
        install -vDm644 ${srcdir}/${pamfile} ${pkgdir}/etc/pam.d/${pamfile}
    done
}
