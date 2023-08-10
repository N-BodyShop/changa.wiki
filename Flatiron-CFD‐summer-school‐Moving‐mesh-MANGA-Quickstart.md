Table of Contents
=================
* [2-D simple python code](#python)
* [Building Charm++](#Preliminaries)
* [Building ChaNGa/MANGA](#compile)
* [Running a Test Problem](#running)
* [Plotting](#plotting)



# 2-d Simple Python Code

A simple 2-d python moving-mesh code to teach you the basics.  The [template](https://colab.research.google.com/drive/1mJt519VTboxt-S1bJItKFhWWx9tphy0C?usp=sharing) is the code with the exercises that you have to implement.  It already contains all the nuts and bolt of the voronoi tessellation done.  The [solution](https://colab.research.google.com/drive/11oGLHbYtX7aWmtG5bg_NvgSU49vaRPnL?usp=sharing) contains the same code, but now solved so that you can compare your work against mine.  

[Simple 2-D Python Moving-mesh Code - template](https://colab.research.google.com/drive/1mJt519VTboxt-S1bJItKFhWWx9tphy0C?usp=sharing)

[Simple 2-D Python Moving-mesh Code - solution](https://colab.research.google.com/drive/11oGLHbYtX7aWmtG5bg_NvgSU49vaRPnL?usp=sharing)

# Building ChaNGa/MANGA from start to finish get stuff quickly running

##Make a directories for ChaNGa/MANGA codes
This step is optionally, but I do like puts all my codes in one directory off my home directory.

<pre>
    $ mkdir Codes
    $ cd Codes
</pre>

## Obtaining and Building Charm++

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

We need to use a rational compiler for this.  Sometimes you can use the default compiler, but on most hpc systems, you must run something like.
<pre>
$ module load gcc
</pre>

And now build Charm with the multicore-linux machine layer:
<pre>
$ ./build ChaNGa multicore-linux-x86_64 "-j8"
</pre>
Note: the ''ChaNGa'' argument in the above build script is an instruction to build all the charm++ libraries on which ChaNGa depends.  Please note that most machines will benefit from adding ''--with-production'' before "-j8", but it doesn't always work (cough, flatiron rusty, cough).  C++ is compute intensive to compile; appending a ''-jN'' where N is the number of cores on your system can significantly speed up the build process by compiling in parallel. Usually most machines benefit from using the ''--with-production'' flag, but for some reason this does not work on rusty.

Now be sure to specific where the charm directory is

<pre>
$ export CHARM_DIR=$HOME/Codes/charm
</pre>

## Building and Running ChaNGa

### Obtaining and Building ChaNGa

ChaNGa itself can also be downloaded from the N-Body Shop source archive using ''git''.  ChaNGa depends on a utility module which also needs to be downloaded.  This is the public branch, but you should contact the main developer to get access to the latest updates.

<pre>
git clone https://github.com/N-BodyShop/changa.git
git clone https://github.com/N-BodyShop/utility.git
</pre>

This will create a directories named changa and utility. Move to the changa directory:
<pre>
$ cd changa
</pre>

Now configure ChaNGa for the science you are simulating.  Up to now you have done everything to run ChaNGa, but to use the moving mesh version you can use the [MANGA Users Guide](https://github.com/N-BodyShop/changa/wiki/MaNGa-User-Guide). Or continue with the quickstart below.

### Compiling ChaNGa/MANGA

In the changa directory, checkout the proper branch

`git checkout moving-mesh`

Enable moving mesh with the configure command:

`./configure --enable-moving-mesh --enable-cooling=ad`

Note that cooling modules are needed to be specified.  In the above example `ad` specifies _adiabatic_ cooling.

`ad` is the usual preference and works with other modules including radiation (`--enable-radiation`) and GR (`--enable-gr`). Please note that GR is not yet publicly available. 

Now make it

`make -jN` 

where _N_ is the number of jobs will now build a moving mesh version of ChaNGa.  The first build will usually fail as there is a dependency that is not yet fixed in the Makefile.  Just do another make and you will be fine.

## Running a simple common envelope or tidal disruption problem

To generate the initial conditions for common envelope requires an installation of MESA, which is a pain.  Fortunately, we have two test cases in ''moving-mesh-ICs/test-cases'' in ''cee-test'' and ''tde-test''.  

Create a work directory somewhere 

<pre>
$ cd (scratch-directory)/(test-case)
</pre>

copy everything in ''cee-test'' or ''tde-test'' to this directory.  Create a link to or copy ChaNGa there.

<pre>
$ ln -s (changa-directory)/ChaNGa .
</pre>

Now you are ready to run.
<pre>
./ChaNGa +ppn (num_of_tasks) tde.param or cee.param
</pre>


## Erratum

For those who are running cee.param, you need to edit cee.param to disable bDoublePos and bDoubleVel if you want to use yt below

<pre>
#bDoublePos      = 1
#bDoubleVel      = 1
</pre>

## Plotting and Analysis

[YT](https://yt-project.org) has been the analysis framework that is useful for analyzing and visualizing simulation outputs. See the yt webpage for information on how to install it. For the case of flatiron rusty, loading python using
<pre>
module load python
</pre>
loads yt as well.  Both ''cee-test'' and ''tde-test'' has a file called ''plot.py'' to plot things.  Just run it using
<pre>
python plot.py
</pre>
Look in the [MANGA users guide](https://github.com/N-BodyShop/changa/wiki/MaNGa-User-Guide) for more details.