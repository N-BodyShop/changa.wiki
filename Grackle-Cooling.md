The dependence of grackle cooling on a couple of libraries (grackle and HDF) make building this module more cumbersome.  If everything is installed correctly then
`./configure --enable-cooling=grackle` should work.  If not you will get some hints on what needs to be done.  Here are more detailed notes on what to do.
# Obtain the libraries

## Grackle
The version that the ChaNGa grackle cooling module is grackle v2.1.  There are likely API changes before or after this.
See the [Grackle documentation](http://grackle.readthedocs.io) for details.

## HDF5
See the [Grackle documentation](http://grackle.readthedocs.io) for HDF requirements, download and build instructions.

# Build Grackle
