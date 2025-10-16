pkgname=(
    bootconfig
    bpf
    cpupower
    hyperv
    intel-speed-select
    kcpuid
    linux-tools-meta
    perf
    tmon
    turbostat
    usbip
    x86_energy_perf_policy
)
pkgbase=linux-tools
pkgver=6.17
pkgrel=1
arch=('x86_64')
url="https://www.kernel.org"
license=('GPL-2.0-only')
groups=("${pkgbase}")
makedepends=('git')
# split packages need all package dependencies set manually in makedepends
# kernel source deps
makedepends+=(
    'python-asciidoc'
    'xmlto'
)
# perf deps
makedepends+=(
    'audit'
    'clang'
    'elfutils'
    'libcap'
    'libpfm'
    'libtraceevent'
    'libunwind'
    'llvm-libs'
    'numactl'
    'openssl'
    'perl'
    'python'
    'python-setuptools'
    'slang'
    'zstd'
)
# cpupower deps
makedepends+=('pciutils')
# usbip deps
makedepends+=(
    'glib2'
    'sysfsutils'
    'systemd'
)
# tmon deps
makedepends+=('ncurses')
# bpf deps
makedepends+=(
    'libcap'
    'libelf'
    'python-docutils'
    'readline'
    'zlib'
)
# turbostat deps
makedepends+=('libcap')
# bpftool
makedepends+=(
    'clang'
    'llvm'
)
# intel-speed-select
makedepends+=('libnl')
options=('!strip' '!lto')
source=(git+https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git#tag=v${pkgver//_/-}
    cpupower.default
    cpupower.systemd
    cpupower.service
    usbipd.service
    hv_kvp_daemon.service
    hv_vss_daemon.service)
sha256sums=(36f75bf7406db7455b64ea442251f231502c21d3a2b1abd7be2faef83a767a29
    cb76b645b2db3853aeb67855b461234af629ae89d2e2e6bcea9c422071d6279b
    06b385b9b1cfc4eb47b6a610d21174b216194b02a85be970ed2261e211fd51fb
    42d2ec9f1d9cc255ee7945a27301478364ef482f5a6ddfc960189f03725ccec2
    8053a6bcd0776a7fefccc5012f93a1710653529e0eab59afcc39f24361c64869
    88d9b51def62b7e41bcf5adbe64ec2738711b8a67b19c8894d3d93d5bfb1cf5c
    05b3d9c1e69059d941052ca36636dd84a99998a32655a8da6f6952580283ab60)

prepare() {
  cd linux

    # force our perf version
    cat > tools/perf/util/PERF-VERSION-GEN << EOF
#!/bin/sh
echo '#define PERF_VERSION "$pkgver-$pkgrel"' > "\${1:-.}"/PERF-VERSION-FILE
EOF
}

build() {
    echo ':: perf'
    pushd linux/tools/perf
        make CC="${CHOST}-gcc"               \
             -f Makefile.perf                \
                prefix=/usr                  \
                lib=lib64/perf               \
                WERROR=0                     \
                NO_SDT=1                     \
                BUILD_BPF_SKEL=1             \
                PYTHON=python3               \
                NO_LIBLLVM=1                 \
                PYTHON_CONFIG=python3-config \
                LIBPFM4=1                    \
                DESTDIR=${pkgdir}
    popd

    echo ':: cpupower'
    pushd linux/tools/power/cpupower
        make CC="${CHOST}-gcc" VERSION=${pkgver}-${pkgrel}
    popd

    echo ':: x86_energy_perf_policy'
    pushd linux/tools/power/x86/x86_energy_perf_policy
        make CC="${CHOST}-gcc"
    popd

    echo ':: usbip'
    pushd linux/tools/usb/usbip

        local configure_args=(
            ${configure_options}
        )

        # Fix gcc compilation
        sed -i 's,-Wall -Werror -Wextra,-fcommon,' configure.ac
        ./autogen.sh
        ./configure "${configure_args[@]}"
        make
    popd

    echo ':: tmon'
    pushd linux/tools/thermal/tmon
        make CC="${CHOST}-gcc"
    popd

    echo ':: turbostat'
    pushd linux/tools/power/x86/turbostat
        make CC="${CHOST}-gcc"
    popd

    echo ':: hv'
    pushd linux/tools/hv
        CFLAGS+=' -DKVP_SCRIPTS_PATH=\"/usr/lib64/hypervkvpd/\"' make CC="${CHOST}-gcc"
    popd

    echo ':: bpf'
    pushd linux/tools/bpf
        # doesn't compile when we don't first compile bpftool in its own directory and
        # man pages require to be also launch from the subdirectory
        make CC="${CHOST}-gcc" -C bpftool all doc

        # runqslower, require kernel binary path to build, skip it
        make CC="${CHOST}-gcc" -W runqslower
    popd

    echo ':: bootconfig'
    pushd linux/tools/bootconfig
        make CC="${CHOST}-gcc"
    popd

    echo ':: intel-speed-select'
    pushd linux/tools/power/x86/intel-speed-select
        make CC="${CHOST}-gcc"
    popd

    echo ':: kcpuid'
    pushd linux/tools/arch/x86/kcpuid
        make CC="${CHOST}-gcc"
    popd
}

package_linux-tools-meta() {
    pkgdesc="Linux kernel tools meta package"
    groups=()
    depends=(
        'bootconfig'
        'bpf'
        'cpupower'
        'hyperv'
        'intel-speed-select'
        'kcpuid'
        'perf'
        'tmon'
        'turbostat'
        'usbip'
        'x86_energy_perf_policy'
    )
}

package_perf() {
    pkgdesc="Linux kernel performance auditing tool"
    depends=(
        'audit'
        'bash'
        'binutils'
        'coreutils'
        'elfutils'
        'glib2'
        'glibc'
        'libcap'
        'libelf'
        'libpfm'
        'libtraceevent'
        'libunwind'
        'llvm-libs'
        'numactl'
        'openssl'
        'perl'
        'python'
        'slang'
        'xz'
        'zlib'
        'zstd'
    )

    cd linux/tools/perf

    make -f Makefile.perf                 \
            prefix=/usr                   \
            lib=lib64/perf                \
            EXTRA_CFLAGS=' -Wno-error=bad-function-cast -Wno-error=declaration-after-statement -Wno-error=switch-enum' \
            NO_SDT=1                      \
            BUILD_BPF_SKEL=1              \
            PYTHON=python3                \
            NO_LIBLLVM=1                  \
            PYTHON_CONFIG=python3-config  \
            DESTDIR=${pkgdir}             \
            LIBPFM4=1                     \
            install install-python_ext
}

package_cpupower() {
    pkgdesc="Linux kernel tool to examine and tune power saving related features of your processor"
    depends=(
        'bash'
        'glibc'
        'pciutils'
    )
    backup=(etc/default/cpupower)

    pushd linux/tools/power/cpupower
        make DESTDIR=${pkgdir}               \
             libdir=/usr/lib64               \
             mandir=/usr/share/man           \
             docdir=/usr/share/doc/cpupower  \
             install install-man
    popd

    # install startup scripts
    install -Dm 644 ${pkgname}.default ${pkgdir}/etc/default/${pkgname}
    install -Dm 644 ${pkgname}.service ${pkgdir}/usr/lib/systemd/system/${pkgname}.service
    install -Dm 755 ${pkgname}.systemd ${pkgdir}/usr/lib/systemd/scripts/${pkgname}
}

package_x86_energy_perf_policy() {
    pkgdesc="Read or write MSR_IA32_ENERGY_PERF_BIAS"
    depends=('glibc')

    cd linux/tools/power/x86/x86_energy_perf_policy

    install -Dm 755 x86_energy_perf_policy ${pkgdir}/usr/bin/x86_energy_perf_policy
    install -Dm 644 x86_energy_perf_policy.8 ${pkgdir}/usr/share/man/man8/x86_energy_perf_policy.8
}

package_usbip() {
    pkgdesc="An USB device sharing system over IP network"
    depends=(
        'glib2'
        'glibc'
        'sysfsutils'
        'systemd-libs'
    )

    pushd linux/tools/usb/usbip
        make install DESTDIR=${pkgdir}
    popd

    # module loading
    install -Dm 644 /dev/null ${pkgdir}/usr/lib/modules-load.d/${pkgname}.conf
    printf 'usbip-core\nusbip-host\n' > ${pkgdir}/usr/lib/modules-load.d/${pkgname}.conf

    # systemd
    install -Dm 644 usbipd.service ${pkgdir}/usr/lib/systemd/system/usbipd.service
}

package_tmon() {
    pkgdesc="Monitoring and Testing Tool for Linux kernel thermal subsystem"
    depends=(
        'glibc'
        'ncurses'
    )

    cd linux/tools/thermal/tmon

    make install INSTALL_ROOT=${pkgdir}
}

package_turbostat() {
    pkgdesc="Report processor frequency and idle statistics"
    depends=(
        'glibc'
        'libcap'
    )

    cd linux/tools/power/x86/turbostat

    make install DESTDIR=${pkgdir}
}

package_hyperv() {
    pkgdesc="Hyper-V tools"
    depends=('glibc')

    cd linux/tools/hv
    make install DESTDIR=${pkgdir}

    for _p in hv_kvp_daemon hv_vss_daemon; do
        install -Dm644 ${srcdir}/${_p}.service ${pkgdir}/usr/lib/systemd/system/${_p}.service
    done
}

package_bpf() {
    pkgdesc="BPF tools"
    depends=(
        'binutils'
        'glibc'
        'libcap'
        'libelf'
        'llvm-libs'
        'readline'
        'zlib'
        'zstd'
    )

    cd linux/tools/bpf

    # skip runsqlower until disabled in build
    make -W runqslower_install install prefix=/usr DESTDIR=${pkgdir}

    # install man pages
    make -C bpftool doc-install prefix=/usr/share DESTDIR=${pkgdir}
}

package_bootconfig() {
  pkgdesc="Apply, delete or show boot config to initrd"
  depends=('glibc')

  cd linux/tools/bootconfig

  install -dm755 ${pkgdir}/usr/bin

  make install DESTDIR=${pkgdir}
}

package_intel-speed-select() {
    pkgdesc="Intel Speed Select"
    depends=('libnl')

    cd linux/tools/power/x86/intel-speed-select

    make install DESTDIR=${pkgdir}
}

package_kcpuid() {
    pkgdesc="Kernel tool for various cpu debug outputs"
    depends=('glibc')

    make HWDATADIR=/usr/share/misc DESTDIR=${pkgdir} -C linux/tools/arch/x86/kcpuid install
}
