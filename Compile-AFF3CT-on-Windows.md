## Download & install Git

Download and install this file: [https://git-scm.com/download/win](https://git-scm.com/download/win)

Next next next... Install!

## Download & install MinGW64

Download this file: [https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win64/Personal%20Builds/mingw-builds/6.2.0/threads-posix/seh/x86_64-6.2.0-release-posix-seh-rt_v5-rev1.7z](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win64/Personal%20Builds/mingw-builds/6.2.0/threads-posix/seh/x86_64-6.2.0-release-posix-seh-rt_v5-rev1.7z)

Unzip the archive.
Copy the extracted `mingw64` folder in the `C:\Programs\Git\` folder (erase all the duplicated files).

## Download & install CMake

Download and install this file: [https://cmake.org/files/v3.7/cmake-3.7.1-win64-x64.msi](https://cmake.org/files/v3.7/cmake-3.7.1-win64-x64.msi)

Next next next... Install!

Launch `Git Bash` (from the `Start Menu -> Git -> Git Bash` link).
Add cmake to the PATH:

	$ echo '#!/bin/bash' >> ~/.bashrc
	$ echo 'export PATH=$PATH:"C:\Program Files\CMake\bin"' >> ~/.bashrc
	$ source ~/.bashrc

## Compile AFF3CT

	$ cd ~/
	$ git clone https://github.com/aff3ct/aff3ct.git
	$ cd aff3ct
	$ git submodule update --init --recursive
	$ mkdir build
	$ cd build
	$ cmake .. -G"MinGW Makefiles"

This last command line (`cmake .. -G"MinGW Makefiles"`) should fail but this is not important, go to the next one.

	$ cmake .. -DCMAKE_CXX_COMPILER=g++.exe -DCMAKE_CC_COMPILER=gcc.exe -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_FLAGS="-Wall -funroll-loops -DMULTI_PREC -march=native"
	$ mingw32-make -j2

## Bonus

### Install Python 3

Download and install this file: [https://repo.continuum.io/archive/Anaconda3-4.2.0-Windows-x86_64.exe](https://repo.continuum.io/archive/Anaconda3-4.2.0-Windows-x86_64.exe)
	
Next next next... Install!
Take care to add `Python` to the `PATH` when installing it.

### Run PyBER

Launch or re-launch (it is important to re-launch) `Git Bash` and type:

	$ cd ~/aff3ct/plotter/PyBER/
	$ python pyBER.py &