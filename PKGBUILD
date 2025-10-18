pkgname=(
    libblockdev
    libblockdev-btrfs
    libblockdev-crypto
    libblockdev-dm
    libblockdev-fs
    libblockdev-loop
    libblockdev-lvm
    libblockdev-mdraid
    libblockdev-mpath
    libblockdev-nvdimm
    libblockdev-nvme
    libblockdev-part
    libblockdev-smart
    libblockdev-swap
    python-libblockdev
)
pkgbase=libblockdev
pkgver=3.4.0
pkgrel=1
pkgdesc="A library for manipulating block devices"
arch=('x86_64')
url="https://github.com/storaged-project/libblockdev"
license=('LGPL-2.1-or-later')
makedepends=(
    'autoconf-archive'
    'btrfs-progs'
    'cryptsetup'
    'device-mapper'
    'dosfstools'
    'e2fsprogs'
    'exfatprogs'
    'gcc-libs'
    'glib2'
    'glibc'
    'gobject-introspection'
    'gtk-doc'
    'json-glib'
    'kmod'
    'keyutils'
    'libatasmart'
    'libbytesize'
    'libnvme'
    'libyaml'
    'lvm2'
    'mdadm'
    'ndctl'
    'nss'
    'parted'
    'python'
    'systemd-libs'
    'util-linux'
    'util-linux-libs'
    'volume_key'
)
source=(https://github.com/storaged-project/libblockdev/releases/download/${pkgver}/${pkgbase}-${pkgver}.tar.gz)
sha256sums=(65ef9a37babd44b85b8ff9b273f90f9f7d5f8ff7b0c76a8edb69240325fd83f4)

build() {
    cd ${pkgbase}-${pkgver}

    local configure_args=(
        --sysconfdir=/etc
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package_libblockdev() {
    depends=(
        'glib2'
        'glibc'
        'kmod'
        'systemd-libs'
    )

    cd ${pkgbase}-${pkgver}

    make DESTDIR=${pkgdir} install

    _pick ${pkgbase}-btrfs ${pkgdir}/usr/include/blockdev/btrfs.h
    _pick ${pkgbase}-btrfs ${pkgdir}/usr/lib64/libbd_btrfs.*

    _pick ${pkgbase}-crypto ${pkgdir}/usr/include/blockdev/crypto.h
    _pick ${pkgbase}-crypto ${pkgdir}/usr/lib64/libbd_crypto.*

    _pick ${pkgbase}-dm ${pkgdir}/usr/include/blockdev/dm.h
    _pick ${pkgbase}-dm ${pkgdir}/usr/lib64/libbd_dm.*

    _pick ${pkgbase}-fs ${pkgdir}/usr/bin/vfat-resize  # the libbd_fs.so library calls this executable
    _pick ${pkgbase}-fs ${pkgdir}/usr/include/blockdev/fs.h
    _pick ${pkgbase}-fs ${pkgdir}/usr/include/blockdev/fs/*.h
    _pick ${pkgbase}-fs ${pkgdir}/usr/lib64/libbd_fs.*

    _pick ${pkgbase}-loop ${pkgdir}/usr/include/blockdev/loop.h
    _pick ${pkgbase}-loop ${pkgdir}/usr/lib64/libbd_loop.*

    _pick ${pkgbase}-lvm ${pkgdir}/etc/libblockdev/3/conf.d/10-lvm-dbus.cfg
    _pick ${pkgbase}-lvm ${pkgdir}/usr/bin/lvm-cache-stats
    _pick ${pkgbase}-lvm ${pkgdir}/usr/include/blockdev/lvm.h
    _pick ${pkgbase}-lvm ${pkgdir}/usr/lib64/libbd_lvm.*
    _pick ${pkgbase}-lvm ${pkgdir}/usr/lib64/libbd_lvm-dbus.*

    _pick ${pkgbase}-mdraid ${pkgdir}/usr/include/blockdev/mdraid.h
    _pick ${pkgbase}-mdraid ${pkgdir}/usr/lib64/libbd_mdraid.*

    _pick ${pkgbase}-mpath ${pkgdir}/usr/include/blockdev/mpath.h
    _pick ${pkgbase}-mpath ${pkgdir}/usr/lib64/libbd_mpath.*

    _pick ${pkgbase}-nvdimm ${pkgdir}/usr/include/blockdev/nvdimm.h
    _pick ${pkgbase}-nvdimm ${pkgdir}/usr/lib64/libbd_nvdimm.*

    _pick ${pkgbase}-nvme ${pkgdir}/usr/include/blockdev/nvme.h
    _pick ${pkgbase}-nvme ${pkgdir}/usr/lib64/libbd_nvme.*

    _pick ${pkgbase}-part ${pkgdir}/usr/include/blockdev/part.h
    _pick ${pkgbase}-part ${pkgdir}/usr/lib64/libbd_part.*

    _pick ${pkgbase}-smart ${pkgdir}/usr/include/blockdev/smart.h
    _pick ${pkgbase}-smart ${pkgdir}/usr/lib64/libbd_smart*

    _pick ${pkgbase}-swap ${pkgdir}/usr/include/blockdev/swap.h
    _pick ${pkgbase}-swap ${pkgdir}/usr/lib64/libbd_swap.*

    _pick python-${pkgbase} ${pkgdir}/usr/lib64/python*
}

package_libblockdev-btrfs() {
    pkgdesc+=" - BTRFS support"
    depends=(
        'btrfs-progs'
        'glib2'
        'glibc'
        "libblockdev=${pkgver}"
        'libbytesize'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_libblockdev-crypto() {
    pkgdesc+=" - crypto support"
    depends=(
        'cryptsetup'
        'gcc-libs'
        'glib2'
        'glibc'
        'keyutils'
        "libblockdev=${pkgver}"
        'nss'
        'util-linux-libs'
        'volume_key'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_libblockdev-dm() {
    pkgdesc+=" - device mapper support"
    depends=(
        'device-mapper'
        'glib2'
        'glibc'
        "libblockdev=${pkgver}"
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_libblockdev-fs() {
    pkgdesc+=" - filesystem support"
    depends=(
        'e2fsprogs'
        'gcc-libs'
        'glib2'
        'glibc'
        "libblockdev=${pkgver}"
        'libbytesize'
        'parted'
        'util-linux-libs'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_libblockdev-loop() {
    pkgdesc+=" - loop device support"
    depends=(
        'gcc-libs'
        'glib2'
        'glibc'
        "libblockdev=${pkgver}"
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_libblockdev-lvm() {
    pkgdesc+=" - LVM support"
    depends=(
        'device-mapper'
        'gcc-libs'
        'glib2'
        'glibc'
        "libblockdev=${pkgver}"
        'libyaml'
        'libbytesize'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_libblockdev-mdraid() {
    pkgdesc+=" - MDRAID support"
    depends=(
        'gcc-libs'
        'glib2'
        'glibc'
        "libblockdev=${pkgver}"
        'libbytesize'
        'mdadm'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_libblockdev-mpath() {
    pkgdesc+=" - multipath device support"
    depends=(
        'device-mapper'
        'glib2'
        'glibc'
        "libblockdev=${pkgver}"
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_libblockdev-nvdimm() {
    pkgdesc+=" - NVDIMM support"
    depends=(
        'glib2'
        'glibc'
        "libblockdev=${pkgver}"
        'ndctl'
        'util-linux-libs'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_libblockdev-nvme() {
    pkgdesc+=" - NVME support"
    depends=(
        'glib2'
        'glibc'
        "libblockdev=${pkgver}"
        'libnvme'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_libblockdev-part() {
    pkgdesc+=" - partitioning support"
    depends=(
        'glib2'
        'glibc'
        "libblockdev=${pkgver}"
        'util-linux-libs'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_libblockdev-smart() {
    pkgdesc+=" - S.M.A.R.T. support"
    depends=(
        'glib2'
        'glibc'
        'json-glib'
        'libatasmart'
        "libblockdev=${pkgver}"
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_libblockdev-swap() {
    pkgdesc+=" - swap device support"
    depends=(
        'gcc-libs'
        'glib2'
        'glibc'
        "libblockdev=${pkgver}"
        'util-linux-libs'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_python-libblockdev() {
    pkgdesc+=" - Python support"
    depends=(
        'glib2'
        'libbytesize'
        'python'
        'python-gobject'
    )

    mv -v ${pkgname}/* ${pkgdir}
}
