# Requirements to install WPS and WRF-Chem on Fenix server

Add the following lines to your `.bashrc` and locate your user where the `WRFChem` directory will be:
```bash
source ~/bashrc.opt-gfortran

# WRF-Chem variables
export WRF_EM_CORE=1     # WRF-Chem only works with ARW                                                                                       
export WRF_NMM_CORE=0                                                           
export WRF_CHEM=1        # to install with chemistry = 1                        
export WRFIO_NCD_LARGE_FILE_SUPPORT=1                                           
export WRF_SRC_ROOT_DIR=/scr1/alejandro/WRFChem                                 
                                                                                
# with KPP                                                                      
export KPP_HOME=/scr1/alejandro/WRFChem/chem/KPP/kpp/kpp-2.1                    
export WRF_KPP=1                # To install with KPP=1                         
export FLEX=/usr/bin/flex                                                       
export FLEX_LIB_DIR=/usr/lib/x86_64-linux-gnu/
export YACC='/usr/bin/yacc -d'
export PATH=$KPP_HOME/bin:$PATH 
ulimit -s unlimited 

conda deactivate
#module load gcc/13.4.0         # Uncomment this line after the WRF-Chem and WPS compilation to use ncview
```

Previously, you must create the `~/bashrc.opt-gfortran` by using the `vi` command on the terminal:

```bash
# Endereço das Libs (compiladas com gcc e gfortran)                                                                                           
                                                                                
module load gcc/11.4.0                                                          
export BUILD_LIBS="/opt/wrf_libs/gcc/11.4.0"                                    
export DIR="$HOME/BLDLIB"                                                       
                                                                                
# Export dos compiladores                                                       
export CC=gcc                                                                   
export CXX=g++                                                                  
export F77=gfortran                                                             
export FC=gfortran                                                              
export FCFLAGS="-m64 -fallow-argument-mismatch"                                 
export FFLAGS="-m64 -fallow-argument-mismatch"                                  
export LDFLAGS=-L$BUILD_LIBS/lib                                                
export CPPFLAGS=-I$BUILD_LIBS/include                                           
export LD_LIBRARY_PATH="/usr/local/lib:/usr/lib:/usr/lib64:/usr/lib32:/lib:/lib64:/lib32:$LD_LIBRARY_PATH"
unset CFLAGS
                                                                                
# Netcdf                                                                        
export NETCDF="$BUILD_LIBS/netcdf"                                              
export NETCDF_DIR="$NETCDF"                                                     
export NETCDF_INCDIR="$NETCDF/include"                                          
export NETCDF_INC="$NETCDF_INCDIR"                                              
export NETCDF_LIBDIR="$NETCDF/lib"                                                                                                            
export NETCDF_LIB="$NETCDF_LIBDIR"                                              
export PATH="$NETCDF/bin:$PATH"                                                 
export LD_LIBRARY_PATH="$NETCDF_LIBDIR:$NETCDF_INCDIR:$LD_LIBRARY_PATH"         
                                                                                
## MPICH                                                                        
export PATH="$BUILD_LIBS/mpich/bin:$PATH"                                       
export LD_LIBRARY_PATH="$BUILD_LIBS/mpich/lib:$LD_LIBRARY_PATH"                 
#export OMP_NUM_THREADS=1                                                       
unset OMP_NUM_THREADS                                                           
unset LDFLAGS                                                                   
                                                                                
# Livrarias                                                                     
export JASPERLIB="$BUILD_LIBS/lib"                                                                                                            
export JASPERINC="$BUILD_LIBS/include"                                          
export libpng="$BUILD_LIBS/lib"                                                 
export zlib="$BUILD_LIBS/lib"                                                   
export LD_LIBRARY_PATH="$JASPERLIB:$libpng:$zlib:$LD_LIBRARY_PATH"              
                                                                                
# IOAPI                                                                         
BASEDIR="$DIR/ioapi-3.2"                                                        
INSTALL_DIR="$BASEDIR/ioapi" 

export SED=/usr/bin/sed                                                                                                                       
                                                                                
ulimit -s unlimited                                                             
ulimit -v unlimited                                                                                                                                     
                                                                                
# Binários                                                                      
export PATH="$BUILD_LIBS/bin:$PATH"    
```

To exit and save the file, push `Esc` and `:wq`.

# Installation of WRF-Chem
Please go to your working directory. Mine is `/scr1/alejandro/`. On the terminal, write this GitHub command to download WRF version 4.5.2:

```bash
git clone --branch v4.5.2 https://github.com/wrf-model/WRF.git WRFChem
```

Unfortunately, the Fenix server only works well with this version, not the latest version 4.7.1. On the terminal, please follow line by line the Linux commands:

```bash
cd WRFChem
./configure
```
Select 34 (dmpar) for GNU (gfortran/gcc), compile for basic=1. If a warning is reported something like this:

```
************************** W A R N I N G ************************************
 
The moving nest option is not available due to missing rpc/types.h file.
Copy landread.c.dist to landread.c in share directory to bypass compile error.
 
*****************************************************************************
*****************************************************************************
This build of WRF will use NETCDF4 with HDF5 compression
*****************************************************************************
```
Write the following line command on the Terminal:

```bash
cp share/landread.c.dist share/landread.c
```
After that, compile the WRF model by writing the following in the terminal:

```bash
./compile em_real >& log.compile &
```

If you need to see how the WRF installation is going, you can write in the terminal `tail -f log.compile` (`Ctrl + c` to go out). About 50 min later, you can check whether your WRF installation was successful by looking for the *.exe files created during compilation. For example, in my case, the final successful message about the compilation was as follows:

```bash
==========================================================================
build started:   Fri Feb 13 10:30:29 PM UTC 2026
build completed: Fri Feb 13 11:48:44 PM UTC 2026
 
--->                  Executables successfully built                  <---
 
-rwxrwxr-x 1 alejandro alejandro 71982680 Feb 13 23:48 main/ndown.exe
-rwxrwxr-x 1 alejandro alejandro 72105800 Feb 13 23:48 main/real.exe
-rwxrwxr-x 1 alejandro alejandro 71022128 Feb 13 23:48 main/tc.exe
-rwxrwxr-x 1 alejandro alejandro 94112680 Feb 13 23:43 main/wrf.exe
 
==========================================================================
```

If something went wrong, check the `log.compile` by using `vi` in the terminal. To restart the compilation, please write in the terminal `./clean` and `./clean -a`. With this, try recompiling WRF, repeating the previous steps.

# Compiling the WPS
Go to your working directory, mine is `scr1/alejandro` in the Fenix server, and write the GitHub command with the following lines in the Terminal:

```bash
git clone --branch v4.5 https://github.com/wrf-model/WPS.git WPS
cd WPS
export WRF_DIR=/scr1/alejandro/WRFChem     # this is the path where the WRFChem directory is located, installed as shown in the previous section.
./configure      # select option 3 -> Linux x86_64, gfortran (dmpar)
./compile
```

Similarly, with the WRF compilation, check whether the *.exe programs were compiled by looking for `geogrid.exe`, `ungrib.exe`, and `metgrid.exe`.
