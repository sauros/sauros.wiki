From [Ancient Greek](https://en.wikipedia.org/wiki/Ancient_Greek) [σαῦρος](https://en.wiktionary.org/wiki/%CF%83%CE%B1%E1%BF%A6%CF%81%CE%BF%CF%82#Ancient_Greek) (saûros, “lizard, reptile”).

Welcome to the sauros wiki! Here you can find information about building, programming in, and embedding sauros. 

## Building

Building Sauros is simple - there are no external dependencies aside from he library CPPUTest for unit tests (which can be disabled).

### Installing CPPUTest:

*Ubuntu/ Mac/ etc*

`./sauros/scripts/install_cpputest.sh`

### Building Sauros

```
git clone git@github.com:bosley/sauros.git
mkdir build 
cd build
cmake ../src
make -j5
```

### Installing Sauros

Once Sauros is built, you can choose to install it with:

```
sudo make install
```

but its not required to use the application. 

Installing Sauros will add `libsauros` that can be linked to by any c++ application to easily embed it into an application, and it will install the `sauros` executable so it can be called from anywhere in the system (which can be disabled).

### Building and installing external sauros libraries:

Sauros can be linked to external libraries built to extend sauros. To see how they can be installed check out [how to install libraries](https://github.com/bosley/sauros/wiki/External-Libraries#installing)

## Embedding Sauros

Its super easy to embed Sauros to use in an existing C++ application. There is even [an example of doing so](https://github.com/bosley/sauros/tree/main/embedded_example) to get you started. 

*Using CMake:*

1) Make and install the Sauros library (as seen above)
2) Locate the sauros Libraries and add the include directories:
```
find_package(libsauros REQUIRED)
include_directories(${LIBAUROS_INCLUDE_DIRS})
```

3) Link the libraries to the application:
```
target_link_libraries(you-application-name-here
   PRIVATE
   ${LIBSAUROS_LIBRARIES})
```

4) :tada: You can now use Sauros :tada:
