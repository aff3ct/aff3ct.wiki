This project use `cmake` in order to generate any type of projects (Makefile, Visual Studio projects, Eclipse projects, etc.).

## Install cmake and clone AFF3CT

Open a shell and type:

    $ sudo apt-get install git cmake
    $ git clone https://github.com/aff3ct/aff3ct.git
    $ cd aff3ct
    $ git submodule update --init --recursive

## Makefile project generation (with the C++ GNU compiler)

Open a shell and type (from the `AFF3CT` root folder):

    $ mkdir build
    $ cd build
    $ cmake .. -G"Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_FLAGS="-funroll-loops -march=native -DMULTI_PREC -DENABLE_COOL_BASH"

## Compile the code with the Makefile

    $ make -j4

This command will use the generated Makefile.