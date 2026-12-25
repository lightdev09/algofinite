cmake_minimum_required(VERSION 3.21)

project(algofinite
    VERSION 1.0.0
    LANGUAGES CXX
)

# -----------------------------------------------------------------------------
# Project Options (override via -D or CMakePresets.json when reusing)
# -----------------------------------------------------------------------------
set(ALGO_SRC_DIR "${CMAKE_CURRENT_SOURCE_DIR}/src" CACHE PATH "Directory containing algorithm .cpp files")
set(ALGO_INCLUDE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/include" CACHE PATH "Directory containing shared header files")
option(ALGO_ENABLE_WARNINGS "Enable recommended compiler warnings" ON)
option(ALGO_WARNINGS_AS_ERRORS "Treat compiler warnings as errors" OFF)

# -----------------------------------------------------------------------------
# Global C++ Configuration
# -----------------------------------------------------------------------------
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Default to Debug for single-config generators if no build type was specified
if(NOT CMAKE_CONFIGURATION_TYPES AND NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Debug CACHE STRING "Build type (Debug, Release, RelWithDebInfo, MinSizeRel)" FORCE)
endif()

# -----------------------------------------------------------------------------
# Shared Interface Target (inherited by every algorithm executable)
# -----------------------------------------------------------------------------
add_library(algo_defaults INTERFACE)
target_compile_features(algo_defaults INTERFACE cxx_std_20)

target_include_directories(algo_defaults INTERFACE "${ALGO_INCLUDE_DIR}")

if(ALGO_ENABLE_WARNINGS)
    if(MSVC)
        target_compile_options(algo_defaults INTERFACE /W4 /permissive-)
        if(ALGO_WARNINGS_AS_ERRORS)
            target_compile_options(algo_defaults INTERFACE /WX)
        endif()
    else()
        target_compile_options(algo_defaults INTERFACE -Wall -Wextra -Wpedantic)
        if(ALGO_WARNINGS_AS_ERRORS)
            target_compile_options(algo_defaults INTERFACE -Werror)
        endif()
    endif()
endif()

# -----------------------------------------------------------------------------
# Reusable Function: Register a single-file algorithm as an executable target
#   src/sorting/merge_sort.cpp ->
#     target: sorting_merge_sort
#     binary: <build>/bin/sorting/merge_sort(.exe)
# -----------------------------------------------------------------------------
function(add_algorithm_target source_file)
    file(RELATIVE_PATH rel_path "${ALGO_SRC_DIR}" "${source_file}")
    get_filename_component(rel_dir "${rel_path}" DIRECTORY)
    get_filename_component(file_stem "${rel_path}" NAME_WLE)

    if(rel_dir)
        set(raw_target "${rel_dir}_${file_stem}")
        set(output_dir "${CMAKE_BINARY_DIR}/bin/${rel_dir}")
    else()
        set(raw_target "${file_stem}")
        set(output_dir "${CMAKE_BINARY_DIR}/bin")
    endif()

    # Sanitize path separators, spaces, or special characters into valid CMake target names
    string(REGEX REPLACE "[^A-Za-z0-9_]+" "_" target_name "${raw_target}")

    add_executable("${target_name}" "${source_file}")
    target_link_libraries("${target_name}" PRIVATE algo_defaults)

    set_target_properties("${target_name}" PROPERTIES
        OUTPUT_NAME "${file_stem}"
        RUNTIME_OUTPUT_DIRECTORY "${output_dir}"
    )

    # Keep binaries organized cleanly for multi-config generators (e.g., Visual Studio)
    foreach(cfg IN ITEMS DEBUG RELEASE RELWITHDEBINFO MINSIZEREL)
        set_target_properties("${target_name}" PROPERTIES
            "RUNTIME_OUTPUT_DIRECTORY_${cfg}" "${output_dir}"
        )
    endforeach()
endfunction()

# -----------------------------------------------------------------------------
# Auto-discover all .cpp files under ALGO_SRC_DIR
# CONFIGURE_DEPENDS automatically re-runs CMake when files are added/removed
# -----------------------------------------------------------------------------
file(GLOB_RECURSE ALGO_SOURCES CONFIGURE_DEPENDS "${ALGO_SRC_DIR}/*.cpp")

list(LENGTH ALGO_SOURCES ALGO_COUNT)
if(ALGO_COUNT EQUAL 0)
    message(STATUS "[${PROJECT_NAME}] No .cpp files found under '${ALGO_SRC_DIR}'. Add a .cpp file there and rebuild.")
else()
    message(STATUS "[${PROJECT_NAME}] Discovered ${ALGO_COUNT} algorithm target(s):")
    foreach(algo_src IN LISTS ALGO_SOURCES)
        file(RELATIVE_PATH rel_display "${ALGO_SRC_DIR}" "${algo_src}")
        message(STATUS "  - ${rel_display}")
        add_algorithm_target("${algo_src}")
    endforeach()
endif()
