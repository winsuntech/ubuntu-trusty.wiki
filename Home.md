Welcome to the ubuntu-trusty wiki!

# Host

Host system must be Ubuntu 14.04 LTS (I use 14.04.4). Newer system will generate deb package depending on new libraries.

# Dependencies

The following package are required:

```
sudo apt-get install build-essential kernel-package kernel-wedge libncurses5-dev dpkg-dev git
```

WARNING: There is a bug in `kernel-package` in Ubuntu repo, making `make-kpkg` fails. The solution is to install a `kernel-package` package independently, which fixed the bug.

The solution is here:

https://bugs.launchpad.net/ubuntu/+source/kernel-package/+bug/1308183

See post #15.

```
wget https://launchpad.net/ubuntu/+source/kernel-package/13.003/+build/5980712/+files/kernel-package_13.003_all.deb
sudo dpkg -i kernel-package_13.003_all.deb
```

# Clone

```
git clone https://github.com/winsuntech/ubuntu-trusty.git --branch lts-backport-wily-barcelona --single-branch
```
# Configure the Kernel

```
cd ubuntu-trusty
cp nasconfig/barcelona .config
```

# Build

```
make-kpkg --rootcmd=fakeroot --initrd --jobs=10 --append-to-version=.01 --revision=01 kernel_image kernel_headers
```

bump the `--append-to-version` according to version policy.

Two deb packages will be generated.

# Installation

In chrooted Ubuntu core rootfs:

```
dpkg -i .deb
```


