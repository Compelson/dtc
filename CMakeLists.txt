cmake_minimum_required(VERSION 3.10)
project(dtc_package C)

# Only the libfdt folder is under the BSD-2 license. We should not use anything else
add_subdirectory(libfdt)
