There are three options to install `riaps-core`: (1) from apt repository, (2) from [deb package](https://github.com/RIAPS/riaps-core/releases), (3) 

## Install from apt repository

The simplest way to set up the RIAPS C++ framework is to install it from our [apt repository](https://github.com/RIAPS/riaps.github.io/blob/develop/distro.md).

## Install the `riaps-core` from `.deb` package

Alternatively, you can install it from the provided `.deb` package. Download it from [here](https://github.com/RIAPS/riaps-core/releases) and install with the following command:

```sh
sudo dpkg -i ./riaps-core-amd64.deb
```

## Build `riaps-core`

Of course the `riaps-core` can be built from source:

```sh
git clone https://github.com/RIAPS/riaps-core
mkdir riaps-core/build && cd riaps-core/build
cmake -Darch=amd64 ../
make
make install
```