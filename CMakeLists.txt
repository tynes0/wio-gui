cmake_minimum_required(VERSION 3.24)
project(WioGUI LANGUAGES NONE)

set(WIO_ROOT "$ENV{WIO_ROOT}" CACHE PATH "Optional Wio distribution root")
find_program(WIO_EXECUTABLE NAMES wio HINTS "${WIO_ROOT}/bin" REQUIRED)
set(WIO_BACKEND "native" CACHE STRING "Wio backend")
set_property(CACHE WIO_BACKEND PROPERTY STRINGS native vm)
set(WIO_CONFIG "Debug" CACHE STRING "Wio build configuration")
set_property(CACHE WIO_CONFIG PROPERTY STRINGS Debug Release)

if(NOT WIO_BACKEND MATCHES "^(native|vm)$")
    message(FATAL_ERROR "WIO_BACKEND must be native or vm.")
endif()

# Invoke the installed CLI directly; do not bootstrap the compiler from CMake.
add_custom_target(WioGUI_check
    COMMAND "${WIO_EXECUTABLE}" project check --project "${CMAKE_CURRENT_SOURCE_DIR}"
    WORKING_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}"
    VERBATIM USES_TERMINAL
)

add_custom_target(WioGUI_build
    COMMAND "${WIO_EXECUTABLE}" project build --project "${CMAKE_CURRENT_SOURCE_DIR}"
        --backend "${WIO_BACKEND}" --config "${WIO_CONFIG}"
    WORKING_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}"
    SOURCES wio/WioGUI.wio wio.makewio
    VERBATIM USES_TERMINAL
)
