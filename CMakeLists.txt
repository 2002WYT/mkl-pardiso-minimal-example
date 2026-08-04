cmake_minimum_required(VERSION 3.18)

project(MKLPardisoMinimalExample VERSION 1.0.0 LANGUAGES CXX)

set(MKL_INTERFACE "lp64" CACHE STRING "oneMKL integer interface: lp64 or ilp64")
set_property(CACHE MKL_INTERFACE PROPERTY STRINGS lp64 ilp64)
set(MKL_THREADING "sequential" CACHE STRING
    "oneMKL threading layer: sequential, intel_thread, gnu_thread, or tbb_thread")

find_package(MKL CONFIG REQUIRED)

add_executable(mkl_pardiso_example main.cpp)
target_compile_features(mkl_pardiso_example PRIVATE cxx_std_17)
target_link_libraries(mkl_pardiso_example PRIVATE MKL::MKL)

include(CTest)
if(BUILD_TESTING)
    add_test(NAME pardiso_smoke COMMAND mkl_pardiso_example)
endif()
