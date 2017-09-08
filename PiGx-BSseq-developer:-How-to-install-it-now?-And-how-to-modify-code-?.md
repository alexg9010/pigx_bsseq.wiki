# As PiGx-BSseq developer: How to install it now? And how to modify code ?


## Download

First clone the directory from the GitHub repository:

```
git clone https://github.com/BIMSBbioinfo/pigx_bsseq.git
```

## Configure

In order to check for all dependencies, first bootstrap and configure:

```
./bootstrap & ./configure 
```

IMPORTANT: The default prefix (path to where tools are installed to) for installation will `/usr/local/`, so if you do not have permissions to write to this location (i.e. do not have sudo rights) then just use a differnt location like $HOME (has to be absolute path).
```
./configure --prefix=$HOME
```  

NOTE: The configure can have multiple arguments like:

```
./configure --disable-r-packages-check  R=$HOME/programs/R-3.4.1/bin/R RSCRIPT=$HOME/programs/R-3.4.1/bin/Rscript SAMTOOLS=$HOME/.guix-profile/bin/samtools --prefix=$PWD
```
but be aware that with `--disable-r-packages-check`, you cannot be sure to have all R packages available on runtime. 

## Install

Then we have to type in order to properly set up the packages structure under the prefix location.

```
make install
```

Now finally we can call: 

```
./bin/pigx_bs test/Tablesheet.txt 

```

and we should see the flying pig. :)


## Releases

Before releasing anything make sure that our test works fine:

```
make check
```

NOTE: You will find the output of the check in the installation directory ($PREFIX ) under `pigx_bsseq-0.0.1/_build/test-suite.log` .

If this passes without any complains feel free to create a tarball for releasing our package:

```
make dist
```


