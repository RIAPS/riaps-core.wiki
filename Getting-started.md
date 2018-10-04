## Prepare the development environment

Configuration of the development environment is crucial especially if you want to compile your apps targeting other architectures than the development machine. RIAPS is prepared to support multiple target architectures, but you have to carefully install the dependencies (including the libraries of the target architecture). The following steps describe how to set up your development machine to compile and crosscompile RIAPS applications for `amd64` and `armhf`.

### Where to start

This is what you need for:

* Linux. This instruction is based on Ubuntu 18.04.
* Optionally an `armhf` device (e.g.: [BeagleBone Black](https://beagleboard.org/black)), where you can try our/your applications. Of course you can test your apps on the development machine, but as you may know this framework targets rapid application development in distributed environments. It is more fun to try your applications on multiple `armhf` devices and then test RIAPS features (like fault tolerance or distributed coordination).

### Add `armhf` repositories to apt sources

RIAPS has tons of dependencies, but thanks to the multi architecture support in Ubuntu, lot of the dependencies can be installed from the apt repositories. By default, the `armhf` repositories are not in the apt source list, you have to add and tag them (with the corresponding architecture). Edit the apt source list:

```sh
sudo nano /etc/apt/sources.list
```

Make sure that the following repositories AND tags are in the list:

```sh
deb [arch=i386,amd64] http://us.archive.ubuntu.com/ubuntu/ bionic restricted main universe multiverse
deb [arch=amd64,i386] http://us.archive.ubuntu.com/ubuntu/ bionic-updates universe restricted multiverse main
deb [arch=amd64,i386] http://us.archive.ubuntu.com/ubuntu/ bionic-backports main restricted universe multiverse
deb [arch=i386,amd64] http://security.ubuntu.com/ubuntu bionic-security multiverse main restricted universe
deb [arch=armhf] http://ports.ubuntu.com/ubuntu-ports/ bionic main universe multiverse
deb [arch=armhf] http://ports.ubuntu.com/ubuntu-ports/ bionic-updates main universe multiverse
```

Add the armhf architecture to the system:

```sh
sudo dpkg --add-architecture armhf
```

Check the known architectures on the development machine:

```sh
~$ dpkg --print-foreign-architectures 
i386
armhf
```

### Install build tools

What you need for compiling and crosscompiling:

```sh
sudo apt update
sudo apt-get install crossbuild-essential-armhf gdb-multiarch build-essential cmake libtool libtool-bin autoconf autogen
```

### Install RIAPS dependencies from apt repository

```sh
sudo apt install byacc flex python3-dev pkg-config libtool libtool-bin build-essential autoconf    \
                 libboost-dev autogen libpython3-dev cython3 python3-setuptools libncurses5-dev    \
                 libreadline-dev nettle-dev libpcap-dev libpython3-dev:armhf libncurses5-dev:armhf \
                 libreadline-dev:armhf nettle-dev:armhf libgnutls28-dev:armhf libpcap-dev:armhf
```

### Install the remaining dependencies

Since not all the dependencies enjoy the multi architecture support, we pre-built and packed them in one `.deb` file. Donwload and install [riaps-externals](https://github.com/RIAPS/riaps-externals/releases).