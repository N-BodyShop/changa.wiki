<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
# Table of Contents

- [Tutorials](#tutorials)
    - [How to add compile flags](#how-to-add-compile-flags)
- [General notes](#general-notes)
    - [Implementing new modules](#implementing-new-modules)
    - [Debugging](#debugging)
    - [Compatibility](#compatibility)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Tutorials

### How to add compile flags

Goal: add a compiler flag to toggle #defining DUSTYGAS.  At compile time, we'll
have the option to do:
>  `./configure --enable-dustygas=yes`

Then the macro DUSTYGAS will be defined.  Any code such as this will be included:
```c++
#ifdef DUSTYGAS
//do stuff...
#endif
```
**Steps**

1. Make sure you have autoconf installed.

2. In configure.ac add this:
```bash
# DUSTYGAS
AC_ARG_ENABLE([dustygas],
    [AS_HELP_STRING([--enable-dustygas], [Enable dusty gas (yes, no)])],
    [dustygas=$enableval], [dustygas=no])
if test "$dustygas" = "yes" ; then
    echo "DTADJUST selected"
    FLAG_DUSTYGAS="-DDUSTYGAS"
else
    FLAG_DUSTYGAS=""
fi

AC_SUBST([FLAG_DUSTYGAS])
```
    
Make sure to place this in the right section (where all the other such
definitions are placed).

3. Run autoconf to generate the new configure script by calling autoconf with no arguments.
> autoconf

4. At the beginning of Makefile.in (after the comment # Flags that can be...)
add the following line:
```bash
FLAG_DUSTYGAS = @FLAG_DUSTYGAS@
```
And at the end of the line `DEFINE_FLAGS = ...` append `$(FLAG_DUSTYGAS)`:
```bash
DEFINE_FLAGS = $(FLAG_PRINT) ... $(FLAG_DUSTYGAS)
```
These will add the DUSTYGAS flag to the automatically generated Makefile

5. Good to go!  Now re-configure/compile ChaNGa:
```bash
./configure --enable-dustygas=yes
make
```

# General notes
### Implementing new modules
Modules in ChaNGa are turned on/off at compile time.
We want to avoid adding tons of unnecessary data to particles.  For instance, 
dark matter only simulations do not need dust physics.  Therefore, if I 
implement new dust physics I need to add `#ifdef` statements to make sure 
particles only have dust attributes added if I have dust physics turned on.

### Debugging
* Turn off parallel processing by:  
 1) Use one process.  With charmrun, add a +p 1 flag.  
 2) Use one tree piece.  With ChaNGa, add -p 1 flag.  
For example: `charmrun +p 1 /path/to/ChaNGa -p 1 paramfile.param``
* Add gdb debugging.  In the Makefile add -g to the CXX flags then run make.  Note that re-running ./configure will re-make the Makefile

### Compatibility
Try to be C++03 compatible.  Many high performance computing clusters use very old compilers and may not be C++11 compatible.  Don't use lambda functions, be careful with templates, don't use auto pointers.