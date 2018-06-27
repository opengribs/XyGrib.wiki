As a native application available on multiple platforms, XyGrib makes extensive use of the Qt framework. 



### Linux
* Prerequisite tools:
----------------------------
- gnu build tools: g++, make, build-essential etc.
- cmake (needed to build libopenjpeg provided in this package)

* Prerequisite libraries:
--------------------------------
The following libraries need to be installed first
(If your Linux system is not one of the three below then other naming
conventions for these packages may apply)

------------------------------------------------------------------------
Ubuntu 18.04        Fedora 28        openSUSE**
------------------------------------------------------------------------
- libbz2-dev        bzip2-devel      libbz2-devel
- zlib1g-dev        zlib-devel       zlib-devel
- libpng-dev *      libpng-devel *   libpng-devel *
- libproj-dev       proj-devel       libproj-devel
- libnova-dev       libnova-devel    libnova-devel
- qtbase5-dev       qt5-devel        libqt5-qtbase-devel
-------------------------------------------------------------------------

* Get the source

      git clone https://github.com/opengribs/XyGrib.git

* Build

      cd XyGrib
      mkdir build
      cd build
      cmake ..
      make

* Install

      cmake -DCMAKE_INSTALL_PREFIX=/wherever ..
      ( as it do not respect rules of most linux distro suggestion is :
      cmake -DCMAKE_INSTALL_PREFIX=/opt .. )
      sudo make install

### MacOS

* Install Qt framework

* Install build dependencies (via MacPorts)

      sudo port install jasper libpng

* Build dependencies

      cd src/g2clib
      make -f makefile.osx

    Note: enc_jpeg2000.c includes a line that breaks on lib jasper > 1.9, comment out the offending line and the build should complete.

* Reset project environment and build

      qmake -r
      make

### Windows
