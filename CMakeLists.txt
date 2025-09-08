cmake_minimum_required(VERSION 4.0)
project(ElecSim VERSION 1.0.0)

# Set C++ standard
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# ---------------
# Dependencies
# ---------------
set(CMAKE_PREFIX_PATH "C:/Users/jbordas/ForestEngine")
find_package(ForestEngine REQUIRED)


# ---------------
# ElecSim
# ---------------
# Define engine source files
set(ELECSIM_SOURCES
        src/main.cpp
)

set(ELECSIM_HEADERS
)

# Create executable
add_executable(ElecSim ${ELECSIM_SOURCES} ${ELECSIM_HEADERS})

# Set target properties
set_target_properties(ElecSim PROPERTIES
        OUTPUT_NAME "ElecSim"
        RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin
)

# Include directories
target_include_directories(ElecSim
        PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/include
        ${CMAKE_CURRENT_SOURCE_DIR}/src
)

# Link with ForestEngine
target_link_libraries(ElecSim PRIVATE ForestEngine::ForestEngine)

# Compiler-specific options
target_compile_features(ElecSim PRIVATE cxx_std_20)

if (MSVC)
    target_compile_options(ElecSim PRIVATE /W4)
    # Set ElecSim as startup project in Visual Studio
    set_property(DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR} PROPERTY VS_STARTUP_PROJECT ElecSim)
else ()
    target_compile_options(ElecSim PRIVATE -Wall -Wextra -Wpedantic)
endif ()

# Copy resources/assets to build directory
file(COPY ${CMAKE_CURRENT_SOURCE_DIR}/assets DESTINATION ${CMAKE_BINARY_DIR}/bin)

# Installation
install(TARGETS ElecSim
        RUNTIME DESTINATION bin
)

# Install assets
install(DIRECTORY assets/
        DESTINATION bin/assets
)

# Development helper: create symbolic link to source directory for easier debugging
if (CMAKE_BUILD_TYPE STREQUAL "Debug")
    if (WIN32)
        # On Windows, create a copy instead of symlink (requires admin rights)
        add_custom_command(TARGET ElecSim POST_BUILD
                COMMAND ${CMAKE_COMMAND} -E copy_directory
                ${CMAKE_CURRENT_SOURCE_DIR}/assets
                ${CMAKE_BINARY_DIR}/bin/assets
        )
    else ()
        # On Unix-like systems, create symlink
        add_custom_command(TARGET ElecSim POST_BUILD
                COMMAND ${CMAKE_COMMAND} -E create_symlink
                ${CMAKE_CURRENT_SOURCE_DIR}/assets
                ${CMAKE_BINARY_DIR}/bin/assets
        )
    endif ()
endif ()