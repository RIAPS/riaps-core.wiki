## Install the `riaps-core` from `.deb` package

The simplest way to set up the RIAPS C++ framework is to install it from the provided `.deb` package. Download it from [here](https://github.com/RIAPS/riaps-core/releases) and install it on the development machine:

```sh
sudo dpkg -i ./riaps-core-amd64.deb
```

## Install from apt repository

You can install all the RIAPS packages from our [apt repository].(https://github.com/RIAPS/riaps.github.io/blob/develop/distro.md).

## Build `riaps-core`

Alternatively the `riaps-core` can be compiled on the development machine:

```sh
git clone https://github.com/RIAPS/riaps-core
mkdir riaps-core/build && cd riaps-core/build
cmake -Darch=amd64 ../
make -j4
make install
```