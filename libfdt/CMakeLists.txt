# Define the sources (no 'libfdt/' prefix needed here because we are in the folder)
set(LIBFDT_SRCS
    fdt.c
    fdt_ro.c
    fdt_wip.c
    fdt_sw.c
    fdt_rw.c
    fdt_strerror.c
    fdt_empty_tree.c
    fdt_addresses.c
    fdt_overlay.c
)

add_library(fdt STATIC ${LIBFDT_SRCS})
target_include_directories(fdt PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
set_target_properties(fdt PROPERTIES COMPILE_PDB_NAME fdt COMPILE_PDB_OUTPUT_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR})

if(MSVC)
    target_compile_definitions(fdt PRIVATE _CRT_SECURE_NO_WARNINGS)
endif()

# Installation logic (so you can export the .lib and .h files)
install(TARGETS fdt ARCHIVE DESTINATION lib)
install(FILES libfdt.h fdt.h libfdt_env.h DESTINATION include/libfdt)
install(FILES "${CMAKE_CURRENT_BINARY_DIR}/fdt.pdb" DESTINATION lib CONFIGURATIONS Debug RelWithDebInfo OPTIONAL)
