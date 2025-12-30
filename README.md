### Build instructions
1. cd into the build folder
2. cmake ..
3.  cmake --build . --config Release   



run using:
mpiexec -n 16 .\Release\SUMMA.exe 3000

### NOTE:
Varun you might need to modify the CMake to make it work with the AMD build system and compiler. All the relevant code right now is in main.cpp