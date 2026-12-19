cmake_minimum_required(VERSION 3.25)
project(JobIO
    VERSION 0.0.1
    LANGUAGES CXX
)

option(BUILD_SHARED_LIBS "Build shared libraries" ON)
option(BUILD_TESTS "Build Job IO Tests" ON)
# option(JOB_CI_BUILD "Build for continuous integration" OFF)

include(CheckCXXCompilerFlag)
include(CheckSourceCompiles)
include(GenerateExportHeader)
include(GNUInstallDirs)
include(CheckIPOSupported)
include(CMakePackageConfigHelpers)

set(CMAKE_CXX_STANDARD 26)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_INCLUDE_CURRENT_DIR ON)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

check_ipo_supported(RESULT has_ipo OUTPUT output)
if(has_ipo)
    message(STATUS "IPO/LTO is supported: enabling")
    set(CMAKE_INTERPROCEDURAL_OPTIMIZATION ON)
else()
    message(WARNING "IPO/LTO is not supported: ${output}")
endif()

# [dependencies]
if(NOT TARGET Job::Core)
    find_package(JobCore CONFIG REQUIRED)
endif()

if(NOT TARGET Job::Threads)
    find_package(JobThreads CONFIG REQUIRED)
endif()

if(NOT TARGET Job::Crypto)
    find_package(JobCrypto CONFIG REQUIRED)
endif()

add_subdirectory(libs)

if(BUILD_TESTS)
    find_package(Threads REQUIRED)
    find_package(Catch2 3 CONFIG REQUIRED)
    enable_testing()
    add_subdirectory(tests)
endif()