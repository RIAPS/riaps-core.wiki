## Where to start

You have two options to try the RIAPS framework:

* Use the pre-built virtual machine, where every dependency is pre-installed: [VM instructions](https://github.com/RIAPS/riaps-integration/tree/master/riaps-x86runtime)
* Build your own development environment

## Prepare the development environment

Configuration of the development environment is crucial especially if you want to compile your apps targeting other architectures than the development machine. RIAPS is prepared to support multiple target architectures, but you have to install the dependencies (including the libraries of the target architecture) carefully. The following steps describe how to set up your development machine to compile and crosscompile RIAPS applications for `amd64` and `armhf` architectures.

### What you need to start

* Linux. This instruction is based on Ubuntu 18.04 and we recommend to use this distribution since RIAPS heavily depends on multiarch libraries from ubuntu apt repositories.
* Optionally few `armhf` devices (e.g.: [BeagleBone Black](https://beagleboard.org/black)), where you can try our/your applications. Of course you can test the apps on the development machine, but this framework targets rapid application development in distributed environments. It is more fun to try your applications on multiple `armhf` devices and then test RIAPS features (like fault tolerance or distributed coordination).

### Add `armhf` repositories to apt sources

RIAPS has tons of dependencies, but thanks to the multi architecture support in Ubuntu, lot of the dependencies can be installed from the apt repositories. By default, the `armhf` repositories are not in the apt source list, you have to add and tag them (with the corresponding architecture). Edit the apt source list:

```sh
sudo nano /etc/apt/sources.list
```

Make sure that the following repositories (with the corresponding tags) are in the list:

```sh
deb [arch=i386,amd64] http://us.archive.ubuntu.com/ubuntu/ bionic restricted main universe multiverse
deb [arch=i386,amd64] http://us.archive.ubuntu.com/ubuntu/ bionic-updates universe restricted multiverse main
deb [arch=i386,amd64] http://us.archive.ubuntu.com/ubuntu/ bionic-backports main restricted universe multiverse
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
sudo apt-get install crossbuild-essential-armhf gdb-multiarch build-essential cmake libtool libtool-bin autoconf autogen git python3-pip
```

### Install RIAPS dependencies from apt repository

`riaps-core` has the following dependencies:

* [OpenDHT](https://github.com/savoirfairelinux/opendht)
* [CZMQ](http://czmq.zeromq.org/)
* [Cap'n Proto](https://capnproto.org/)
* [LMDB](https://github.com/LMDB/lmdb)
* libpython3.6-dev (if python actor is used, not required in standalone mode)

The following libraries can be installed from the apt repositories (note that few of them install the `armhf` version too, this is for the crosscompile support):  

```sh
sudo apt install byacc flex python3-dev libboost-dev libpython3.6-dev           \
                 python3-setuptools libncurses5-dev libreadline-dev nettle-dev  \
                 libpcap-dev libzmq5 libzmq3-dev libsystemd-dev                 \
                 libpython3.6-dev:armhf libncurses5-dev:armhf libzmq3-dev:armhf \
                 libreadline-dev:armhf nettle-dev:armhf libpcap-dev:armhf       \
                 libsystemd-dev:armhf libuuid1:armhf liblz4-1:armhf
```

### Install the remaining dependencies

Since not all the dependencies enjoy the multi architecture support, we pre-built the missing libraries and packed into one `.deb` file. Download and install [riaps-externals-amd64.deb](https://github.com/RIAPS/riaps-externals/releases) on your development machine.

About the contents of the `riaps-externals`, please check the [readme](https://github.com/RIAPS/riaps-externals).

### What's next

At this point all the `riaps-core` dependencies are installed. The next step is to install (or build and install) the `riaps-core` itself.