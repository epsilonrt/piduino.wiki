## Installation from [piduino.org](http://apt.piduino.org) debian repository

    wget -O- http://www.piduino.org/piduino-key.asc | sudo apt-key add -
    sudo add-apt-repository 'deb http://apt.piduino.org stretch piduino'
    sudo apt update
    sudo apt install libpiduino-dev piduino-utils

## Build

The compilation requires a compiler [g ++](https://gcc.gnu.org) managing [C++11](https://en.wikipedia.org/wiki/C%2B%2B11), the compilation has been made with gcc version 6.3.0 20170516. This compiler is usually installed with a complete tool chain on Linux systems used on Pi boards.

The dependencies are as follows:

* libcppdb-dev which provides [CppDB](http://cppcms.com/sql/cppdb/) for access to the database  
* libudev-dev which provides [libudev](https://www.freedesktop.org/software/systemd/man/libudev.html) for enumerate devices  
* Qt if you want to compile the database management tool [pidbman](https://github.com/epsilonrt/piduino/tree/dev-pidbman/database/pidbman).

    sudo apt update
    sudo apt install libcppdb-dev pkg-config cmake libudev-dev
    git clone https://github.com/epsilonrt/piduino.git
    cd piduino
    mkdir cmake-build-Release
    cd cmake-build-Release
    cmake ..
    make 
    sudo make install
    sudo ldconfig

To uninstall:

     cd cmake-build-Release
     sudo make uninstall

### Build debian packages

You can also generate Debian packages with:

     cd cmake-build-Release
     rm -fr *
     cmake -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_BUILD_TYPE=Release ..
     sudo apt-get install fakeroot
     fakeroot make package

then install them:

     sudo apt install ./*.deb

### Build full doxygen documentation

To generate documentation in HTML format, you must install the pre-requisites:

    sudo apt-get install doxygen doxygen-latex doxygen-doc doxygen-gui graphviz
    make doc
