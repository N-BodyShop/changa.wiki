# Make a directories for codes

<pre>
    $ mkdir Codes
    $ cd Codes
</pre>

# Obtaining and Building Charm++

ChaNGa is built on the 
[Charm++](http://charm.cs.uiuc.edu/software) parallel library and runtime system. Version 7.0.0 is assumed for this workshop.  It can be downloaded directly from the Charm group's source archive using the Git version control system.

Check out the latest development version of Charm++ from the repository:
<pre>
    $ git clone https://github.com/UIUC-PPL/charm
</pre>

This will create a directory named charm. Move to this directory:
<pre>
$ cd charm
</pre>

To obtain the current stable release, 7.0.0, checkout the v7.0.0 tag:
<pre>
$ git checkout v7.0.0
</pre>

And now build Charm with the netlrts-linux machine layer:
<pre>
$ ./build ChaNGa multicore-linux-x86_64 --with-production "-j8"
</pre>
Note: the ''ChaNGa'' argument in the above build script is an instruction to build all the charm++ libraries on which ChaNGa depends.  ChaNGa itself is built in the next step.  C++ is compute intensive to compile; appending a ''-jN'' where N is the number of cores on your system can significantly speed up the build process by compiling in parallel.

# Obtaining and Building ChaNGa

ChaNGa itself can also be downloaded from the N-Body Shop source archive using ''git''.  ChaNGa depends on a utility module which also needs to be downloaded.

<pre>
git clone https://github.com/N-BodyShop/changa.git
git clone https://github.com/N-BodyShop/utility.git
</pre>

This will create a directories named changa and utility. Move to the changa directory:
<pre>
$ cd changa
</pre>

Now configure ChaNGa for the science you are simulating.  ChaNGa is always able to do simpler cases (e.g. dark matter only cosmology) based on the .param (parameter file) used to start the job.   We will additionally enable the galaxy formation code that would be suitable for cosmological galaxies and/or the AGORA isolated galaxy disk and use single executable for all tests.  We use GASOLINE2 SPH (hydrodynamics): Geometric Density Force, Diffusion, dt Adjusting and the Wendland kernel, the metal cooling module and superbubble feedback (note that Geometric Densisty Forces, Diffusion, and dt Adjusting are enabled by default, you do not need to use --enable-diffusion --enable-dtadjust --enable-gdforce )
<pre>
./configure --enable-cooling=metal --enable-superbubble --enable-wendland 

</pre>
A summary of the compile flags will be displayed when configure is finished.  Look out for ''WARNING''s which usually indicate a mis-typed option.  Now compile:
<pre>
make
</pre>
Again, a ''-j'' option will rung the compile in parallel.  The result will be two executables: ''charmrun'' and ''ChaNGa''.  ''charmrun'' is a helper program to start all parallel instances of ''ChaNGa'' and start them communicating with each other.

