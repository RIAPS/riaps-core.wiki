## Importing C++ Application into CLion

The following steps can be used to pull this application into CLion.

1. Pull the content of this repository.
2. Open the project folder.
3. Set the target architecture in: "File/Settings/Build/CMake/CMake options". The possible values are `-Darch=amd64` or `-Darch=armhf`.

![Object](fig_clion_cmake_args.png)

4. Build the project: "Build/Build ALL"