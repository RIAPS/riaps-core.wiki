## Install the `riaps-core` from `.deb` package

The simplest way to set up the RIAPS C++ framework is to install it from the provided `.deb` package. Download it from [here](https://github.com/RIAPS/riaps-core/releases) and install it on the development machine:

```sh
sudo dpkg -i ./riaps-core-amd64.deb
```

## Build `riaps-core`

Alterenatively the `riaps-core` can be compiled on the development machine:

```sh
git clone https://github.com/RIAPS/riaps-core
mkdir riaps-core/build && cd riaps-core/build
cmake -Darch=amd64 ../
make -j4
make install
```