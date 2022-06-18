# Arch Linux (AUR)

Install using your favourite AUR helper (like [paru](https://github.com/Morganamilo/paru)). The package name is `kherson` (https://aur.archlinux.org/packages/kherson).

# Prebuild release (all distros, binary only)

Download the binary from https://github.com/alexcoder04/kherson/releases/latest and copy it to a place in your `$PATH`.

# Arch Linux (PKGBUILD)

```sh
git clone "https://aur.archlinux.org/kherson.git"
cd kherson
makepkg -si
```

# Other Distros (Make)

```sh
git clone "https://github.com/alexcoder04/kherson.git"
cd kherson
make
sudo make install
```

# -> *proceed here* -> [set up](https://github.com/alexcoder04/kherson/wiki/Setting-Up)