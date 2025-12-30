cmake_minimum_required(VERSION 3.12)
project(MatMul C CXX)

find_package(OpenMP)

add_executable(SUMMA main.cpp)

if(OpenMP_CXX_FOUND)
    target_link_libraries(SUMMA PRIVATE OpenMP::OpenMP_CXX)
endif()

target_include_directories(SUMMA PRIVATE "C:/Program Files (x86)/Microsoft SDKs/MPI/Include")
target_link_libraries(SUMMA PRIVATE "C:/Program Files (x86)/Microsoft SDKs/MPI/Lib/x64/msmpi.lib")


# target_compile_options(MatMatMul PRIVATE )