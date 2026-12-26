cmake_minimum_required(VERSION 3.22)
project(cutecosmic VERSION 0.3.0 LANGUAGES CXX)

option(CUTECOSMIC_UNION "Build Union (KDE) integration" OFF)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# That's the whole point...
set(QT_NO_PRIVATE_MODULE_WARNING ON)

find_package(Qt6 REQUIRED COMPONENTS Core)
qt_standard_project_setup(REQUIRES 6.8)

# In case something lower than 6.5.0 is used, the qt_standard_project_setup call
# won't detect it.
if(Qt6_VERSION VERSION_LESS 6.5.0)
    message(FATAL_ERROR "Qt6 version is too low! you have ${Qt6_VERSION}, at least 6.8.0 is required")
endif()

# Find out installation locations
find_package(Qt6 COMPONENTS CoreTools QUIET CONFIG)

if(NOT TARGET Qt6::qtpaths)
    message(SEND_ERROR "Could not find qtpaths tool, plugins won't be installed!")
else()
    get_target_property(qtpaths_executable Qt6::qtpaths LOCATION)

    execute_process(
        COMMAND ${qtpaths_executable} -qt-query QT_INSTALL_LIBS
        OUTPUT_VARIABLE QT_INSTALL_LIBS
        OUTPUT_STRIP_TRAILING_WHITESPACE
    )

    set(CUTECOSMIC_PRIVATE_LIBDIR "${QT_INSTALL_LIBS}/cutecosmic" CACHE PATH "Private lib install dir")
    message(STATUS "Installing libraries to ${CUTECOSMIC_PRIVATE_LIBDIR}")

    execute_process(
        COMMAND ${qtpaths_executable} -qt-query QT_INSTALL_PLUGINS
        OUTPUT_VARIABLE QT_INSTALL_PLUGINS
        OUTPUT_STRIP_TRAILING_WHITESPACE
    )

    set(CUTECOSMIC_PLUGIN_DIR "${QT_INSTALL_PLUGINS}" CACHE PATH "Qt plugin install dir")
    message(STATUS "Installing plugins to ${CUTECOSMIC_PLUGIN_DIR}")

    if(IS_ABSOLUTE "${CUTECOSMIC_PRIVATE_LIBDIR}")
        set(CUTECOSMIC_PRIVATE_RPATH "${CUTECOSMIC_PRIVATE_LIBDIR}")
    else()
        set(CUTECOSMIC_PRIVATE_RPATH "${CMAKE_INSTALL_PREFIX}/${CUTECOSMIC_PRIVATE_LIBDIR}")
    endif()
endif()

add_subdirectory(bindings)
add_subdirectory(common)
add_subdirectory(platformtheme)

if(CUTECOSMIC_UNION)
    add_subdirectory(union/platform)
endif()
