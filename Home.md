Welcome to the PLUTO Chemistry module wiki!
---
Prerequisites:

PRIZMO - https://bitbucket.org/tgrassi/prizmo_test/

for the instructions how to set it up check out:
https://bitbucket.org/tgrassi/prizmo_test/src/master/README.md

---
Steps to run a PLUTO+PRIZMO test case:
- compile PRIZMO
- copy the fortran .f90 and .f files from the main PRIZMO directory to the local directory
- copy the runtime_data directory from the main PRIZMO directory to the local directory
- add in the makefile the following line:
   - include $(SRC)/Chemistry/makefile
- add in the definitions.h the following line:
   - #define  CHEMISTRY     YES
   - #define  DISABLE_HYDRO YES (optional, only if you want to evolve the chemistry keeping fixed the hydro. It can be useful to get some initial stable condition)
- use the Darwin.mpicc.defs config file or add to your config file the following lines (if you have ifort):
   - FC       = ifort
   - FFLAGS   = -O3 -xHost
- make
- ./pluto (or mpirun -np 8 ./pluto to run it in parallel on 8 processors)