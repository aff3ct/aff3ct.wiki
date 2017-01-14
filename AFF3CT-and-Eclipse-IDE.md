You may encounter an issue with Eclipse IDE, which doesn't handle C++11 as a default behaviour. To solve it you have to add the following:

- add `GXX_EXPERIMENTAL_CXX0X` (or `__GXX_EXPERIMENTAL_CXX0X__`) in Eclipse's symbols (C/C++ General > Path and Symbols > Symbols),
- add `-std=c++11` (or `-std=c++1y`) in Compiler Options (C/C++ General > Preprocessor Include Paths, Macros etc. > Providers  > DCT GCC Built-in Compiler Settings >  Commands to get compiler specs). You have to uncheck "Use global provider shared between projects".