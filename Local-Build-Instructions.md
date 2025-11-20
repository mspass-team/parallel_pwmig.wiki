## Building a Local Copy of this package from source code

A local copy of this package may be necessary if you are doing development work to extend or debug an element of the package.  If you are only aiming to use the package for creating 3D, converted wave images with pwmig you should use the docker container.  The process of building this package is not trivial. 

### Step 1:  Install a Virtual Environment Manager
You are almost guaranteed to have confusing install issues if you do not use a virtual environment manager to build this package from source code.  There are two of them in common use today:   anaconda and pyenv.   For anaconda it is recommended you create a special virtual environment building on a simple base (i.e. freshly installed with no added packages) with this command sequence:
```
conda create --name pwmig python=python3.12
conda activate pwmig
```
where in this case the "simple base" is "python3.12".  

The comparable sequence for pyenv is:
```
pyenv virtualenv 3.12 pwmig
pyenv activate pwmig
```

### Step 2:  Build local copies of required C libraries

The pwmig package uses a mix of C++ code with python bindings and pure python code.   The same is true of MsPASS which is used as a base for both the C++ and python components.   The use of virtual environments helps assure compatibility of the MsPASS and pwmig python code base, but the same is not true of the C++ components.  Both MsPASS and pwmig lean on two common C++ libraries called `boost` and `gsl` (GNU Scientific Library).   We have found it is essential that the C++ code link against a common set of compiled libraries or pwmig will not build or produce mysterious errors.   Note that is totally expected for any compiled library, but when joined by python bindings the effects can be mysterious.  

There are two solutions to this issue for either package that are system dependent. 
 
1.  If you are working on a shared cluster of any scale, a suitable version of boost and/or gsl may already be installed.   
2.  You can install a private copy of boost and/or gsl in a directory you own.  The install instructions for boost are found [here](https://www.boost.org/doc/user-guide/getting-started.html).   Note boost installation requires building binaries that include the "serialization" library.   The install instructions for gsl are similar and are found [here](https://www.gnu.org/software/gsl/).  

In either case, you should set two environment variables for the shell you used to build mspass and pwmig:

1.  Set `CMAKE_INSTALL_PREFIX` to the install directory you created or found for boost.  That is, the directory `$CMAKE_INSTALL_PREFIX/boost` should resolve to show include and lib directories for the package. 
2.  Set `GSL_ROOT` to the top level directory where you installed or found GSL.

There are other package dependencies in building this package that enter through mspass and/or this one.  You should keep a log file of the build process with cmake below by using a log file.   A simple way to do that for any unix system is to use the script command.   e.g. 
```
script pwmigbuild.log
```
A known example of related package issues is the `openblas` package.   If you are on an hpc system using lmod (module) make sure the modules loaded remain consistent during and after the build process.   

### Step 3:  install local copy of MsPASS

This package is entirely dependent upon the much larger MsPASS framework.   Consequently, the first thing you will need to do is follow the instructions in the wiki for the GitHub site for MsPASS found [here](https://github.com/mspass-team/mspass/wiki/Compiling-MsPASS-from-source-code).  There are three important variations you should be sure are satisfied:
1.  Set `CMAKE_INSTALL_PREFIX` and `GSL_ROOT` as descibed above.
2.  You need to create an install directory for the compiled libraries of mspass.  e.g. you might create a directory `~/mspass` (noting the shell shorthand that "~" is your home directory).  Once that is created set an environment variable called `MSPASS_HOME` to that directory.
3.  The default install directory for cmake is /usr/local.   That is not recommended as it is always used for system level software and the directory is owned by root.  The easiest way to do that is when from the mspass `cxx/build` directory (see mspass build instructions) run the "ccmake" variant of cmake with 
```
ccmake ..
```
Then find the line for the install directory and change that to the value you set for MSPASS_HOME.  You can then run
```
make install
```
and the binary, C++ libraries will be installed in MSPASS_HOME.

### Step 4:  Compile C++ code in this package

1. Make sure MSPASS_HOME, CMAKE_INSTALL_PREFIX, and GSL_ROOT are all set as described above. 

2.  Use the cd command to an appropriate directory (a reasonable choice is the same directory where you pulled the MsPASS package) an pull the package code base from GitHub with `git clone` using either the https or git options in the GitHub pulldown.

3.  Create a build directory and run cmake with the following sequence run from the directory you pulled the package:
```
cd parallel_mspass/cxx
mkdir build
cd build
cmake ..
```
You may need to do some hacking to the CMakeLists.txt file if cmake fails.   

4. Once cmake is successful run make:
```
make
```   

### Step 5:  Install as a python package

If and when that succeeds you will need to create the python package.  cd to the top level directory of the package (the same as you did with MsPASS).  If you aren't using an environment manager like conda or pyenv, I recommend you install the package with the "--user" option as follows:
```
pip install --user ./
```
which is identical to the comparable procedure for MsPASS described on the wiki page with the link above.  


