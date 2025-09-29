pkgname=(
    ruff
    python-ruff
)
pkgbase=ruff
pkgver=0.13.2
pkgrel=1
pkgdesc="An extremely fast Python linter, written in Rust"
arch=('x86_64')
url="https://github.com/astral-sh/ruff"
license=('MIT')
depends=(
    'gcc-libs'
    'glibc'
)
makedepends=(
    'rust'
    'python-maturin'
    'python-installer'
)
options=('!lto')
source=(https://github.com/astral-sh/ruff/archive/${pkgver}/${pkgbase}-${pkgver}.tar.gz)
sha256sums=(008287603094fd8ddb98bcc7dec91300a7067f1967d6e757758f3da0a83fbb5c)

prepare() {
    cd ${pkgbase}-${pkgver}

    cargo fetch --locked --target "$(rustc -vV | sed -n 's/host: //p')"
}

build() {
    cd ${pkgbase}-${pkgver}

    local target=$(rustc -vV | sed -n 's/host: //p')
    local target_binary=target/${target}/release/ruff

    maturin build --locked --release --all-features --target ${target} --strip

    for completion in bash elvish fish nushell zsh; do
        ${target_binary} generate-shell-completion ${completion} > ${completion}-completions
    done
}

package_ruff() {
    cd ${pkgbase}-${pkgver}

    install -Dm0755 -t ${pkgdir}/usr/bin/ target/$(rustc -vV | sed -n 's/host: //p')/release/ruff
    install -Dm0644 bash-completions ${pkgdir}/usr/share/bash-completion/completions/ruff.bash
    install -Dm0644 elvish-completions ${pkgdir}/usr/share/elvish/lib/ruff.elv
    install -Dm0644 fish-completions ${pkgdir}/usr/share/fish/vendor_completions.d/ruff.fish
    install -Dm0644 nushell-completions ${pkgdir}/usr/share/nushell/vendor/autoload/ruff.nu
    install -Dm0644 zsh-completions ${pkgdir}/usr/share/zsh/site-functions/_ruff
}

package_python-ruff() {
    depends=(
        'ruff'
        'python'
    )

    cd ${pkgbase}-${pkgver}

    python3 -m installer -d ${pkgdir} target/wheels/*.whl

    rm -r ${pkgdir}/usr/bin
}
