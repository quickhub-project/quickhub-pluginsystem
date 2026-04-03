#   2log.io
#   Copyright (C) 2025 - 2log.io | mail@2log.io,  mail@friedemann-metzger.de,
#   drook207@gmail.com
#
#   This program is free software: you can redistribute it and/or modify
#   it under the terms of the GNU Affero General Public License as published by
#   the Free Software Foundation, either version 3 of the License, or
#   (at your option) any later version.
#
#   This program is distributed in the hope that it will be useful,
#   but WITHOUT ANY WARRANTY; without even the implied warranty of
#   MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
#   GNU Affero General Public License for more details.
#
#   You should have received a copy of the GNU Affero General Public License
#   along with this program.  If not, see <http://www.gnu.org/licenses/>.
#

cmake_minimum_required(VERSION 3.26)

project(quickhub-pluginsystem VERSION 0.1.0 LANGUAGES CXX)

find_package(Qt6 REQUIRED COMPONENTS Core)

qt_standard_project_setup()

qt_add_library(QHPluginSystem SHARED
    src/IPlugin.cpp
    src/IPlugin.h
    src/PluginManager.cpp
    src/PluginManager.h
    src/QHPluginSystem_global.h
)

target_link_libraries(QHPluginSystem PRIVATE
    Qt6::Core
)

target_include_directories(QHPluginSystem PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/src>
    $<INSTALL_INTERFACE:include/quickhub-pluginsystem>
)

# Set output directory to plugins
set_target_properties(QHPluginSystem PROPERTIES
    LIBRARY_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin/plugins
    RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin/plugins
)

install(TARGETS QHPluginSystem
    EXPORT QHPluginSystemTargets
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}/plugins
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}/plugins
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}/plugins
)


install(DIRECTORY src/
    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/quickhub-pluginsystem
    FILES_MATCHING PATTERN "*.h"
)

include(CMakePackageConfigHelpers)

configure_package_config_file(
    ${CMAKE_CURRENT_SOURCE_DIR}/QHPluginSystemConfig.cmake.in
    ${CMAKE_CURRENT_BINARY_DIR}/QHPluginSystemConfig.cmake
    INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/quickhub-pluginsystem
)

write_basic_package_version_file(
    ${CMAKE_CURRENT_BINARY_DIR}/QHPluginSystemConfigVersion.cmake
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY AnyNewerVersion
)

install(FILES
    ${CMAKE_CURRENT_BINARY_DIR}/QHPluginSystemConfig.cmake
    ${CMAKE_CURRENT_BINARY_DIR}/QHPluginSystemConfigVersion.cmake
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/quickhub-pluginsystem
)

install(EXPORT QHPluginSystemTargets
    FILE QHPluginSystemTargets.cmake
    NAMESPACE quickhub::
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/quickhub-pluginsystem
)
