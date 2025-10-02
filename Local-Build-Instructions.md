## Building a Local Copy of this package from source code

A local copy of this package may be necessary if you are doing development work to extend or debug an element of the package.  If you are only aiming to use the package for creating 3D, converted wave images with pwmig you should use the docker container.  The process of building this package is not trivial. 

### Step 1:  install local copy of MsPASS

This package is entirely dependent upon the much larger MsPASS framework.   Consequently, the first thing you will need to do is follow the instructions in the wiki for the GitHub site for MsPASS found [here](https://github.com/mspass-team/mspass/wiki/Compiling-MsPASS-from-source-code).  Make sure you have set a value of `CMAKE_INSTALL_PREFIX` as described there and used this command to install the include files and compiled shared objects of the C++ code base of MsPASS:
```
make install
```

### Step 2:  Compile C++ code in this package

1. You should then set an environment variable called `MSPASS_HOME` in the shell you are using to the value you set previously for `CMAKE_INSTALL_PREFIX`.  If you fail to do that the C++ components of this package will not compile failing with file not found errors for include files in MsPASS. 

2.  Use the cd command to an appropriate directory (a reasonable choice is the same directory where you pulled the MsPASS package) an pull the package code base from GitHub with `git clone` using either the https or git options in the GitHub pulldown.

3.  Create a build directory and run cmake with the following sequence run from the directory you pulled the package:
```
cd parallel_mspass/cxx
mkdir build
cd build
cmake ..
```
You may need to do some hacking to the CMakeLists.txt file if cmake files.   

4. Once cmake is successful run make:
```
make
```
### Possible issues
1.  Make sure you build mspass and parallel_pwmig with the same python environment.  Environments are an important tool for maintaining a local code base, but it is easy to make the mistake of using an existing, compiled copy of MsPASS that was built with a different environment than the one you are trying to build parallel_pwmig with. 
2.  More subtle is the fact that parallel_pwmig and mspass share some common, open source libraries.   The standard cmake configuration will create duplicate copies of some compiled libraries (e.g. boost and gsl) that may cause linking problems.   cmake has an elaborate system for finding packages.  So hacking may be required to get all the components to link and run together.
3.  A corollary of 3 for mspass-team members is that the files in cxx and cxx/cmake need to be consistent with files of the same name in mspass/cxx and mspass/cxx/cmake.  I've had compile and linking errors from having them download different releases of packages like pybind11.   

### Install as a python package

If and when that succeeds you will need to create the python package.  cd to the top level directory of the package (the same as you did with MsPASS).  If you aren't using an environment manager like conda or pyenv, I recommend you install the package with the "--user" option as follows:
```
pip install --user ./
```
which is identical to the comparable procedure for MsPASS described on the wiki page with the link above.  


