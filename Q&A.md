**Question**: On a new build of Sauros I am getting an error about shared libraries. What is causing this error (listed below)? 
```
sauros: error while loading shared libraries: libsauros.so: cannot open shared object file: No such file or directory
```
**Answer (ubuntu)**: Ensure that libsauros is being built as a shared library (check with `ccmake`) and try running `sudo ldconfig`

**Ansert (fedora)**: Add `/usr/local/lib` to `/etc/ld.so.conf` and then run `sudo ldconfig`, or change the install location of the `.so`

***
 