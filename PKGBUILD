
pkgname=first-arch-package
pkgver=1.0.0
pkgrel=1
pkgdesc="Tiny hello world script for Arch packaging demo"
arch=('any')
license=('MIT')
depends=()
source=()
sha256sums=()

package() {
  mkdir -p "$pkgdir/usr/bin"

  cat > "$pkgdir/usr/bin/first-arch-package" << 'EOF'
#!/usr/bin/env bash
echo "Hello from an Arch package!"
EOF

  chmod 755 "$pkgdir/usr/bin/first-arch-package"
}
