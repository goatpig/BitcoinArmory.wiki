The latest stable version of Armory is available in precompiled, GPG-signed binaries for Windows, Ubuntu/Debian, and Mac. You can download them from the [releases](https://btcarmory.com/releases) page. Non-Debian-based Linux users will have to compile from source.

# Building on Linux

Compiling in Linux has proven to be quite easy. There are only a couple of dependencies, and they're all versionless, so there are no games you have to play with system library versions in order to get it to work.

1. Install dependencies:
```
$ sudo apt-get install git build-essential automake autotools-dev autoconf pkg-config python-psutil libtool protobuf-compiler libprotobuf-dev swig python3-dev python3-pip libtool-bin
$ pip install psutil, protobuf, cffi
```
2. Clone the following libraries and build them:
    - [libbtc](https://github.com/libbtc/libbtc.git)
    - [libwebsockets](https://github.com/warmcat/libwebsockets.git) (disable SSL or use system library)
3. Update and start submodules (`git submodule update --init --recursive`)
4. In the root folder, start the build process. Replace `/path/to/libwebsockets` and `/path/to/libbtc` with the path to the folders you built each library in:
```
$ ./autogen.sh
$ ./configure --with-own-lws=/path/to/libwebsockets --with-own-libbtc=/path/to/libbtc
$ mkdir build & cd build
$ make -j4
```
5. Build required python module:
```
$ cd c20p1305_cffi
$ python3 c20p1305_cffi.py --libbtc_path=path/to/libbtc
```

# Building on Windows

## 1. Installing pre-requisites
- MSVC (Visual Studio Community): https://visualstudio.microsoft.com/downloads/
- MSYS2: https://www.msys2.org/
- Python 3.
- Git for Windows: https://gitforwindows.org/

## 2. Installing build tools
As you will be exclusively using **MSYS2 MINGW64**, make sure you have opened that and not the UCRT/MSYS/CLANG terminal.
```
pacman -Syu
pacman -S autoconf automake libtoolize mingw-w64-x86_64-gcc mingw-w64-x86_64-libevent mingw-w64-x86_64-make mingw-w64-x86_64-cmake mingw-w64-x86_64-ninja git
```
Next, create a symlink for the cmake binary in order to use the `cmake` command in MinGW64:
1.  Open command prompt and navigate to `<your MSYS2 installation path>\mingw64\bin`
2.  Run `mklink make mingw32-make.exe`

## 3. Installing Python dependencies
```
python -m venv .venv
.venv\Scripts\activate.bat
pip install pyside6 qtpy cffi
```

## 4. Building dependencies
Pick a single folder in which you will download all dependencies as well as BitcoinArmory's source. From there, clone and build the dependencies using MinGW64:
1. [libbtc](https://github.com/libbtc/libbtc):
```
git clone https://github.com/libbtc/libbtc.git
cd libbtc
sh autogen.sh
./configure --disable-wallet --disable-tools --disable-net
make
```
2. [libwebsockets](https://github.com/warmcat/libwebsockets):
```
git clone https://github.com/warmcat/libwebsockets.git
cd libwebsockets
git checkout v4.3.3
mkdir build & cd build
cmake -G Ninja -DLWS_WITH_SSL=OFF ..
ninja
```
3. [LMDB](https://github.com/LMDB/lmdb):
```
git clone https://github.com/LMDB/lmdb.git
cd libraries/liblmdb
make
```
4. [Cap'n Proto](https://github.com/capnproto/capnproto):
```
git clone https://github.com/capnproto/capnproto.git
cd capnproto
git checkout v1.0.2
mkdir build & cd build
cmake -G Ninja ..
ninja
```

## 5. Building Armory
```
git clone https://github.com/goatpig/BitcoinArmory
cd BitcoinArmory
mkdir build & cd build
cmake -G Ninja ..
ninja
```
> [!WARNING]
> If you have cloned and built the dependencies to a folder that is **NOT** shared with BitcoinArmory, this will fail! In order to make it work, you must execute `cmake` using `cmake -G Ninja .. -DTHIRD_PARTY_PATH=path/to/dependencies`.

## 6. Building `c20p1305_cffi`

Clone the [c20p1305_cffi](https://github.com/goatpig/c20p1305_cffi.git) repository and follow the build instructions under https://github.com/goatpig/c20p1305_cffi.

# Building on MacOS X

> [!WARNING]  
> The instructions below may be outdated and will be updated in time.

To build Armory on Mac OS X, you can follow the instructions found here: https://github.com/goatpig/BitcoinArmory/blob/master/osxbuild/OSX_build_notes.md