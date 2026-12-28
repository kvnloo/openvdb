# Copyright Contributors to the OpenVDB Project
# SPDX-License-Identifier: Apache-2.0
#
#[=======================================================================[

  CMake Configuration for NanoVDB Command Line Tools

#]=======================================================================]

cmake_minimum_required(VERSION 3.24)
project(NanoVDBTests LANGUAGES CXX)

include(GNUInstallDirs)

###############################################################################

message(STATUS "----------------------------------------------------")
message(STATUS "--------- Configuring NanoVDB Unit Test ------------")
message(STATUS "----------------------------------------------------")

###############################################################################
# -----------------------------------------------------------------------------
# workaround for win32 bug when nvcc "--keep" is used.
if(WIN32 AND NANOVDB_CUDA_KEEP_PTX)
  file(MAKE_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}/x64/Release")
endif()

file(MAKE_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}/data")

if (MSVC)
  set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} /bigobj")
  # /Zc:preprocessor fixes aligned_alloc issues with CCCL on MSVC
  set(CMAKE_CUDA_FLAGS "${CMAKE_CUDA_FLAGS} -Xcompiler \"/bigobj /Zc:preprocessor\"")
endif()

# -----------------------------------------------------------------------------
# Compiles each installed C++ header, except the deprecated forwarding headers
# and the removed headers kept as #error tombstones,
# as the first include of its own CUDA translation unit, so a header that does
# not compile on its own under nvcc (a missing or cyclic include) fails the
# build. The C headers are skipped, and tools/NanoToOpenVDB.h needs OpenVDB.

if(NANOVDB_USE_CUDA)
  set(NANOVDB_HEADER_CHECK_SKIP CNanoVDB.h PNanoVDB.h math/CSampleFromVoxels.h)
  if(NOT NANOVDB_USE_OPENVDB)
    list(APPEND NANOVDB_HEADER_CHECK_SKIP tools/NanoToOpenVDB.h)
  endif()
  set(NANOVDB_HEADER_CHECK_SOURCES)
  foreach(header ${NANOVDB_INCLUDE_FILES} ${NANOVDB_INCLUDE_IO_FILES} ${NANOVDB_INCLUDE_MATH_FILES}
                 ${NANOVDB_INCLUDE_TOOLS_FILES} ${NANOVDB_INCLUDE_UTIL_FILES} ${NANOVDB_INCLUDE_CUDA_FILES}
                 ${NANOVDB_INCLUDE_TOOLS_CUDA_FILES} ${NANOVDB_INCLUDE_UTIL_CUDA_FILES})
    if(header IN_LIST NANOVDB_HEADER_CHECK_SKIP)
      continue()
    endif()
    file(STRINGS "${CMAKE_CURRENT_SOURCE_DIR}/../${header}" deprecated REGEX "NANOVDB_DEPRECATED_HEADER|NANOVDB_REMOVED_HEADER")
    if(deprecated)
      continue()
    endif()
    string(MAKE_C_IDENTIFIER "${header}" name)
    set(source "${CMAKE_CURRENT_BINARY_DIR}/header_check/${name}.cu")
    file(CONFIGURE OUTPUT "${source}" CONTENT "#include <nanovdb/${header}>\n")
    list(APPEND NANOVDB_HEADER_CHECK_SOURCES "${source}")
  endforeach()
  add_library(nanovdb_cuda_header_check OBJECT ${NANOVDB_HEADER_CHECK_SOURCES})
  target_link_libraries(nanovdb_cuda_header_check PRIVATE nanovdb)
endif()

# Verify that every PNanoVDB lookup table sized [PNANOVDB_GRID_TYPE_CAP]
# explicitly initializes all PNANOVDB_GRID_TYPE_CAP entries. C and C++ accept
# short array initializers and zero-fill the tail, whereas HLSL and GLSL
# require the full element count; dropping the explicit bound in a generated
# copy lets the C++ compiler check every table's initializer count.
set(NANOVDB_PNANOVDB_CHECK_DIR "${CMAKE_CURRENT_BINARY_DIR}/pnanovdb_table_check")
set(NANOVDB_PNANOVDB_CHECK_HEADER "${NANOVDB_PNANOVDB_CHECK_DIR}/PNanoVDB.h")
set(NANOVDB_PNANOVDB_CHECK_GEN "${NANOVDB_PNANOVDB_CHECK_DIR}/gen.cmake")
set(NANOVDB_PNANOVDB_CHECK_SRC "${NANOVDB_PNANOVDB_CHECK_DIR}/check.cc")
file(MAKE_DIRECTORY "${NANOVDB_PNANOVDB_CHECK_DIR}")
file(CONFIGURE OUTPUT "${NANOVDB_PNANOVDB_CHECK_GEN}" CONTENT [=[
file(READ "@CMAKE_CURRENT_SOURCE_DIR@/../PNanoVDB.h" _content)
string(REPLACE "[PNANOVDB_GRID_TYPE_CAP]" "[]" _patched "${_content}")
if(_content STREQUAL _patched)
  message(FATAL_ERROR "No [PNANOVDB_GRID_TYPE_CAP] tables found in PNanoVDB.h")
endif()
file(WRITE "@NANOVDB_PNANOVDB_CHECK_HEADER@" "${_patched}")
]=] @ONLY)
add_custom_command(
  OUTPUT "${NANOVDB_PNANOVDB_CHECK_HEADER}"
  COMMAND "${CMAKE_COMMAND}" -P "${NANOVDB_PNANOVDB_CHECK_GEN}"
  DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/../PNanoVDB.h" "${NANOVDB_PNANOVDB_CHECK_GEN}"
  COMMENT "Generating unsized-table PNanoVDB.h for initializer count check"
  VERBATIM)
file(CONFIGURE OUTPUT "${NANOVDB_PNANOVDB_CHECK_SRC}" CONTENT [=[
#define PNANOVDB_C
#include "PNanoVDB.h"

#define NANOVDB_CHECK_TABLE_COUNT(tbl) \
    static_assert(sizeof(tbl) / sizeof((tbl)[0]) == PNANOVDB_GRID_TYPE_CAP, \
        #tbl " must explicitly initialize PNANOVDB_GRID_TYPE_CAP entries")

NANOVDB_CHECK_TABLE_COUNT(pnanovdb_grid_type_value_strides_bits);
NANOVDB_CHECK_TABLE_COUNT(pnanovdb_grid_type_table_strides_bits);
NANOVDB_CHECK_TABLE_COUNT(pnanovdb_grid_type_minmax_strides_bits);
NANOVDB_CHECK_TABLE_COUNT(pnanovdb_grid_type_minmax_aligns_bits);
NANOVDB_CHECK_TABLE_COUNT(pnanovdb_grid_type_stat_strides_bits);
NANOVDB_CHECK_TABLE_COUNT(pnanovdb_grid_type_leaf_type);
NANOVDB_CHECK_TABLE_COUNT(pnanovdb_grid_type_constants);
]=] @ONLY)
add_library(nanovdb_pnanovdb_table_check OBJECT
  "${NANOVDB_PNANOVDB_CHECK_SRC}"
  "${NANOVDB_PNANOVDB_CHECK_HEADER}")
target_include_directories(nanovdb_pnanovdb_table_check PRIVATE "${NANOVDB_PNANOVDB_CHECK_DIR}")
target_link_libraries(nanovdb_pnanovdb_table_check PRIVATE nanovdb)

# TODO: Benchmark should probably not require gtest.
if(NOT TARGET GTest::GTest)
  message(WARNING " - GTest required to build unittests. Skipping.")
  return()
endif()

# -----------------------------------------------------------------------------

add_executable(nanovdb_test_nanovdb "TestNanoVDB.cc")
target_link_libraries(nanovdb_test_nanovdb PRIVATE nanovdb GTest::GTest GTest::Main)
# Layout tests use offsetof on compressed leaf types that are not standard-layout.
target_compile_options(nanovdb_test_nanovdb PRIVATE
  "$<$<COMPILE_LANG_AND_ID:CXX,Clang,AppleClang>:-Wno-invalid-offsetof>")
add_dependencies(nanovdb_test_nanovdb nanovdb_pnanovdb_table_check)
add_test(nanovdb_unit_test nanovdb_test_nanovdb)

if(NANOVDB_USE_BLOSC)
  add_executable(nanovdb_test_blosc "TestBlosc.cc")
  target_link_libraries(nanovdb_test_blosc PRIVATE nanovdb GTest::GTest GTest::Main)
  add_test(nanovdb_blosc_unit_test nanovdb_test_blosc)
endif()

# -----------------------------------------------------------------------------

if(NANOVDB_USE_CUDA)
  add_executable(nanovdb_test_cuda "TestNanoVDB.cu")
  target_link_libraries(nanovdb_test_cuda PRIVATE nanovdb GTest::GTest GTest::Main)
  set_target_properties(nanovdb_test_cuda PROPERTIES CUDA_SEPARABLE_COMPILATION ON)
  add_test(nanovdb_cuda_unit_test nanovdb_test_cuda)

  add_executable(nanovdb_test_mgpu "TestMultiGPU.cu")
  target_link_libraries(nanovdb_test_mgpu PRIVATE nanovdb GTest::GTest GTest::Main)
  set_target_properties(nanovdb_test_mgpu PROPERTIES CUDA_SEPARABLE_COMPILATION ON)
  add_test(nanovdb_mgpu_unit_test nanovdb_test_mgpu)

  add_executable(nanovdb_test_cuda_memory_resource "TestMemoryResource.cu")
  target_link_libraries(nanovdb_test_cuda_memory_resource PRIVATE nanovdb GTest::GTest GTest::Main)
  set_target_properties(nanovdb_test_cuda_memory_resource PROPERTIES CUDA_SEPARABLE_COMPILATION ON)
  add_test(nanovdb_cuda_memory_resource_unit_test nanovdb_test_cuda_memory_resource)

  add_executable(nanovdb_test_cuda_util "TestUtilCuda.cu")
  target_link_libraries(nanovdb_test_cuda_util PRIVATE nanovdb GTest::GTest GTest::Main)
  set_target_properties(nanovdb_test_cuda_util PROPERTIES CUDA_SEPARABLE_COMPILATION ON)
  add_test(nanovdb_cuda_util_unit_test nanovdb_test_cuda_util)

  # Same tests with every allocation forced through cudaMalloc/cudaFree --
  # the configuration a pool-less vGPU relies on.
  add_executable(nanovdb_test_cuda_util_sync "TestUtilCuda.cu")
  target_compile_definitions(nanovdb_test_cuda_util_sync PRIVATE NANOVDB_USE_SYNC_CUDA_MALLOC)
  target_link_libraries(nanovdb_test_cuda_util_sync PRIVATE nanovdb GTest::GTest GTest::Main)
  set_target_properties(nanovdb_test_cuda_util_sync PROPERTIES CUDA_SEPARABLE_COMPILATION ON)
  add_test(nanovdb_cuda_util_sync_unit_test nanovdb_test_cuda_util_sync)
  add_executable(nanovdb_test_cuda_buffer "TestBuffer.cu")
  target_link_libraries(nanovdb_test_cuda_buffer PRIVATE nanovdb GTest::GTest GTest::Main)
  set_target_properties(nanovdb_test_cuda_buffer PROPERTIES CUDA_SEPARABLE_COMPILATION ON)
  add_test(nanovdb_cuda_buffer_unit_test nanovdb_test_cuda_buffer)
endif()

# -----------------------------------------------------------------------------

if(NOT (NANOVDB_USE_TBB AND NANOVDB_USE_OPENVDB))
  message(WARNING " - OpenVDB required to build OpenVDB unit tests. Skipping.")
  return()
endif()

add_executable(nanovdb_test_openvdb "TestOpenVDB.cc")
target_link_libraries(nanovdb_test_openvdb PRIVATE nanovdb GTest::GTest GTest::Main)
add_test(nanovdb_openvdb_unit_test nanovdb_test_openvdb)
