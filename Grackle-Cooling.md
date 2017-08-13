The dependence of grackle cooling on a couple of libraries (grackle and HDF) make building this module more cumbersome.  If everything is installed correctly then
`./configure --enable-cooling=grackle` should work.  If not you will get some hints on what needs to be done.  Here are more detailed notes on what to do.
# Obtain the libraries

## Grackle
The ChaNGa grackle cooling module was developed with grackle v2.1.  There are likely API changes in the grackle library before or after this version.
See the [Grackle documentation](http://grackle.readthedocs.io) for details.

## HDF5
See the [Grackle documentation](http://grackle.readthedocs.io) for HDF requirements, download and build instructions.

# Build Grackle
This should be a straightforward `configure` in the grackle main directory and a `make` in src/clib. See the [Grackle documentation](http://grackle.readthedocs.io).

# Build ChaNGa

The configure may need environment variables set to link to the grackle and HDF libraries.  A configure line (in bash) might look like:

`CPPFLAGS="-I ../grackle/src/clib" LDFLAGS="-L$HOME/lib -L$HOME/local/lib" ./configure --enable-cooling=grackle`

where the CPPFLAGS points to the grackle source directory to find `grackle.h` and the two LDFLAGS arguments point to the directories where libhdf5.a and libgrackle.a are respectively located.

# Run ChaNGa

HDF5 and grackle may build shared libraries, in which case the runtime linker also needs to know where the libraries are located.  This is done with the LD_LIBRARY_PATH environment variable.  E.g. with the above LDFLAGS arguments, ChaNGa will need to be run with:

`LD_LIBRARY_PATH=$HOME/lib:$HOME/local/lib ./ChaNGa`

to link in the HDF5 and grackle libraries.  Be aware that setting this up in a batch submission script can require some care.