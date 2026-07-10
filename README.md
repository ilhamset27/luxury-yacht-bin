# luxury-yacht-bin

PKGBUILD (Arch Linux) untuk [Luxury Yacht](https://luxury-yacht.app/), GUI
desktop untuk mengelola cluster Kubernetes.

Package ini repackage dari rilis `.deb` resmi (Linux amd64/arm64) menjadi
paket Arch, dengan penyesuaian:
- Binary dipindah dari `/usr/local/bin/` ke `/usr/bin/`
- Desktop entry (`luxury-yacht.desktop`) di-patch mengikuti path binary baru
- Dependency GTK3 + WebKitGTK dideklarasikan lewat `depends`

## Build & Install

```bash
makepkg -si
```

Belum disubmit ke AUR resmi.
