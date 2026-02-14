# disk-spinner AUR Package

This is the AUR (Arch User Repository) package for [disk-spinner](https://github.com/boinkor-net/disk-spinner).

## Installation

You can install this package using an AUR helper like `yay` or `paru`:

```bash
yay -S disk-spinner
```

Or build it manually:

```bash
git clone https://github.com/IlyaP358/disk-spinner-aur.git
cd disk-spinner-aur
makepkg -si
```

## Maintenance

To update the package:
1.  Update `pkgver` in `PKGBUILD`.
2.  Run `updpkgsums` (requires `pacman-contrib`) or manually update `sha256sums`.
3.  Run `makepkg --printsrcinfo > .SRCINFO`.
4.  Commit changes.
