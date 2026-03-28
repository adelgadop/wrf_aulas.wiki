- **mozbc**: Creates lateral boundary and initial conditions from global chemistry model output
- **anthro_emiss**: Creates anthropogenic emission files from global emission inventories
- **epa_anthro_emiss**: Creates anthropogenic emission files from Sparse Matrix Operator Kernel (SMOKE) Modeling System netcdf output
- **bio_emiss**: Creates biogenic emission input files for use with MEGAN online emissions
- **fire_emiss**: Creates fire emissions from Fire INventory from NCAR (FINN) input
- **wesely**: Creates netcdf files needed for calculating dry deposition rates (needed when running WRF-Chem with MOZART schemes)
- **exo_coldens**: Creates netcdf files containing overhead O2 and O3 column densities (needed when running WRF-Chem with MOZART schemes)

# anthro_emiss
Steps to install the anthro_emiss in the Fenix server. Previously, verify if your system is set up with `gcc/11.4.0` by writing in the Terminal `module avail`. To set up `gcc/11.4.0`, please write `module load gcc/11.4.0`.

- Untar the `ANTHRO.tar` from `/scr1/alejandro/tars` into your directory called `util`. You can create this directory in the terminal using a command such as `mkdir util`. Once located in this directory, please write `tar xf /scr1/alejandro/tars/ANTHRO.tar`. You will see the ANTHRO directory created, go within `src`.
- Open the Makefile file by using the `vi` command and adding `FC = gfortran` (line 3) and `-fallow-argument-mismatch -w` (line 19). You need to edit it to obtain something like this:

```csh
.SUFFIXES: .o .f90                                                    

FC     = gfortran     
F90    = $(FC)     
LIBS   = -L$(NETCDF_DIR)/lib $(AR_LIBS)     
INCLUDE_MODULES = -I$(NETCDF_DIR)/include    
    
ifeq ($(FC),lf95)    
  FFLAGS = --g    
else    
  FFLAGS = -g    
endif    
    
ifeq ($(FC),pgf90)    
  FFLAGS += -Mnosave -Ktrap=fp    
endif    
    
ifeq ($(FC),gfortran)    
  FFLAGS += -ffree-line-length-none -fallow-argument-mismatch -w 
endif    
    
ifeq ($(FC),lf95)    
  FFLAGS += --nap --chk --pca --nsav --trace --trap --wide    
endif    
    
ifeq ($(FC),ifort)    
  FFLAGS += -fpe0 -ftrapuv    
endif    
    
EXEC = anthro_emis    
    
OBJS = misc_definitions_module.o constants_module.o mo_calendar.o anth
    
##dependencies    
#$(OBJECTS) : makefile    
    
${EXEC} :       ${OBJS}     
        ${F90} -o $@ ${OBJS} ${LIBS}     
    
.f90.o:     
        ${F90} ${FFLAGS} -c ${INCLUDE_MODULES} $<     
    
cleanup:     
        rm -f ${OBJS} *.mod 
```

- To install, please write in the terminal `./make_anthro`, you will see a final message of successful installation:
```csh
++++++++++++++++++++
anthro_emis build Ok
++++++++++++++++++++
```

# MEGAN biogenic preprocessor
- Untar the `megan_bio_emiss.tar` from `/scr1/alejandro/tars` into your directory called `util`. Once located in this directory, please write `mkdir -p megan && tar -xvf /scr1/alejandro/tars/megan_bio_emiss.tar -C megan`. You will see the `megan` directory created. Please go within it.
- Change permissions for `make_util` writing this `chmod 755 make_util`. 
- Open the Makefile file by using the `vi` command and adding `FC = gfortran` (line 3) and `-fallow-argument-mismatch -w` (line 19). You need to edit it to obtain something like this:

```csh
.SUFFIXES: .o .f90                                                    
                                                                      
FC     = gfortran                                                     
F90    = $(FC)                                                        
LIBS   = -L$(NETCDF_DIR)/lib $(AR_LIBS)                               
INCLUDE_MODULES = -I$(NETCDF_DIR)/include                             
                                                                      
ifeq ($(FC),lf95)                                                     
  FFLAGS = --g                                                        
else                                                                  
  FFLAGS = -g                                                         
endif                                                                 
                                                                      
ifeq ($(FC),pgf90)                                                    
  FFLAGS += -Mnosave -Ktrap=fp                                        
endif                                                                 
                                                                      
ifeq ($(FC),gfortran)                                                 
  FFLAGS += -ffree-line-length-none -fallow-argument-mismatch -w      
endif                                                                 
                                                                      
ifeq ($(FC),lf95)                                                     
  FFLAGS += --nap --nchk --pca --nsav --trace --trap --wide           
endif                                                                 
                                                                      
ifeq ($(FC),ifort)                                                    
  FFLAGS += -fpe0 -ftrapuv                                            
endif                                                                 
                                                                      
OBJS_BIO_EMISS = misc_definitions_module.o\                           
       constants_module.o\                                            
       bio_types.o\                                                   
       area_mapper.o\                                                 
       bio_emiss.o                                                    
                                                                      
OBJS_SURF_XFORM = surfdata_xform.o                                    
                                                                      
OBJS_MEGAN_XFORM = megan_xform.o                                      
                                                                      
.f90.o:                                                               
        ${F90} ${FFLAGS} -c ${INCLUDE_MODULES} $<                     
                                                                      
##dependencies                              
                                                                      
megan_bio_emiss: ${OBJS_BIO_EMISS}                                    
         ${F90} -o $@ ${OBJS_BIO_EMISS} ${LIBS}                       
                                                                      
surfdata_xform: ${OBJS_SURF_XFORM}                                    
        ${F90} -o $@ ${OBJS_SURF_XFORM} ${LIBS}                       
                                                                      
megan_xform:    ${OBJS_MEGAN_XFORM}                                   
        ${F90} -o $@ ${OBJS_MEGAN_XFORM} ${LIBS}                      
                                                                      
cleanup:                                                              
        rm -f *.o *.mod                                               
                                                                      
clean:                                                                
        rm -f core *.o *.mod 
```

- To install, please write in the terminal `./make_util megan_bio_emiss`, you will see a final message of successful installation:
```csh
++++++++++++++++++++
megan_bio_emiss build Ok
++++++++++++++++++++
```