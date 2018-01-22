This project use `cmake` in order to generate any type of projects (Makefile, Visual Studio projects, Eclipse projects, etc.).

## Install cmake

Open a shell and type:

    $ sudo apt-get install git cmake

## Makefile project generation (with the C++ GNU compiler)

Open a shell and type (from the `AFF3CT` root folder):

    $ git submodule update --init --recursive
    $ mkdir build
    $ cd build
    $ cmake .. -G"Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_FLAGS="-funroll-loops -march=native -DMULTI_PREC -DENABLE_COOL_BASH"

## Compile the code with the Makefile

    $ make -j4

This command will use the generated Makefile.