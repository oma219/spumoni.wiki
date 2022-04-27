### Overview

There are two main ways to use SPUMONI: (1) using statically pre-build binaries, and (2) building it from source. I would **highly recommend using the pre-built binaries**, however if you would like to build from source, please see the section below to understand the dependencies you need in order to build.

***

### Pre-built Binaries

I would generally recommend this approach since it is much easier, and faster. There are Linux and MacOS binaries that are available on the release page. Once you have downloaded the zip file, you can unzip it and follow the commands below to start using SPUMONI.

```sh
tar -xvf spumoni_binaries.tar.gz # name will be based on version
cd spumoni_binaries
export SPUMONI_BUILD_DIR=$(pwd)

# use spumoni ...
```
Once you look into the `spumoni_binaries`, you will see a `spumoni` executable along with a `bin` folder that has multiple helper programs in it. To use `spumoni`, you need to specify the environment variable `SPUMONI_BUILD_DIR` which tells `spumoni` where it can find the folder of helper programs. It should be at the level that has the `bin` folder in it, as the commands above show.

***

### Build from Source

On the releases page, you can also download and unzip a copy of the source code. In order to build `spumoni`, there are a couple of dependencies that you would need to have on your machine as shown below.

`spumoni` dependencies/build tools:
- `zlib` library (version>=1.1.12) [GitHub Link](https://github.com/madler/zlib)
- `cmake` tool (version>=3.15.3) [Website Link](https://cmake.org/install/)
- `gcc` tool (version 9.3/9.4) [Homebrew Link for Macs](https://formulae.brew.sh/formula/gcc@9)

The commands below show how to build from the source code after downloading it, and unzipping it. Then, you want to make sure you specify the `SPUMONI_BUILD_DIR` variable in the correct folder (`build` folder). 

```sh
tar -xvf source.tar.gz
cd source
mkdir build && cd build
cmake ..
make install

export SPUMONI_BUILD_DIR=$(pwd)
# use spumoni ...
```

**Important Note for Mac Users:**
- For building `spumoni` on Mac, you want to use the GNU `gcc` compiler instead of `clang` on Mac. That can be accomplished by following the commands below.

```sh
brew install gcc@9
export CC=/usr/local/Cellar/gcc@9/9.4.0/bin/gcc-9
export CXX=/usr/local/Cellar/gcc@9/9.4.0/bin/g++-9
```
- The commands above will tell `cmake` to use the GNU `gcc` that you just installed instead of `clang` that comes with Macs.


