# build rkt
**NOTE:** rkt version 0.7.0 has a bug which does not allow the --local-network flag to work.  To get this to work we need to build rkt from git master.
### Build-time requirements
* Linux 3.8+
  * make
  * gcc
  * glibc development and static pieces (on Fedora/RHEL/Centos: glibc-devel and glibc-static packages, on Debian/Ubuntu libc6-dev package)
  * cpio
  * squashfs-tools
  * realpath
  * gpg
* Go 1.4+
```
git clone https://github.com/coreos/rkt.git
cd rkt
./autogen.sh && ./configure && make
```
when build completes you will find what you need in build-rkt-${VERSION}/bin

# install rkt
commands assume your using coreos
```
sudo groupadd rkt
sudo rkt install
```

* ~$ sudo rkt run --insecure-skip-verify docker://monsantoco/min-jessie #bring in jessie min container
* ~$ sudo rkt image extract sha512-d417c38ec490276b1c797d42e410fcba4a1a33a210647a058cb764bad28185b2 jessie-min