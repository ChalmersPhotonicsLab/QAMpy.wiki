## Installation on Windows 

On Windows we recommend to use the [Anaconda](https://www.anaconda.com/) which makes dealing with installing modules much easier. The following instructions were contributed by user @bbgra and assume you are using Windows 7 (but should work on other versions).

### Conda environment
The first thing is to create a conda environment for a reasonably recent python 3 distribution (here assumed to be 3.6, but also has been tested with 3.5)

```
conda create --name myenv python=3.6
conda activate myenv
```

After that you will have to install the dependencies for building and running qampy:
```conda install numpy scipy cython bitarray numba matplotlib hdf5```

Note that matplotlib and hdf5 are not listed as requirements but needed for running the examples. Missing hdf5 will give you a very cryptic error about missing dlls on windows. The requirement for hdf5 will go away in the near future.

Now we need to install the same Visual Studio version as python was compiled with. In this case, it is Visual Studio 2015 Community Edition. You can download it [here](https://visualstudio.microsoft.com/downloads/).
When installing it, make sure to select custom installation and enable the C++ language.

You should be ready to now build and install QAMPy:
```
python setup.py build
python setup.py install
```
Test if everything works by running a script in the scripts-subfolder.