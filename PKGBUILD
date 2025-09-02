pkgname=linux-pam
pkgver=1.7.1
pkgrel=2
pkgdesc="PAM (Pluggable Authentication Modules) library"
arch=('x86_64')
url="http://linux-pam.org"
license=('GPL-2.0-only')
depends=(
    'gdbm'
    'glibc'
    'libnsl'
    'libtirpc'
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
    'meson'
    'swig'
    )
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
    17dbf7ec50098ad8a025a6c44ecfa7411b911027ac7b52b764bd386560db11b2
    a0f22f7075542e2b5497bd5de3772b54d7c6cce469f0b2ef3007c955671a67cf
    183ea0db8038c4c930aa3aba39402817ead6d74465b60b1e3681d4cadb4c82f5
    31764dce43c096888f8259fde9ea11b82e43524a59f5c8869647b24b08fc9f90
    1812797823f9e1e0e3d1d05d488726ebec66a100c5e8bdc1753bbd0bad276887)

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
