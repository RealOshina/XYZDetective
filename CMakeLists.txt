cmake_minimum_required(VERSION 3.16)
project(XYZDetective)

set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/$<CONFIGURATION>")
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/$<CONFIGURATION>")

add_subdirectory(lib/SDL3-3.4.22 EXCLUDE_FROM_ALL)

add_executable(XYZDetective WIN32 src/main.c)

target_link_libraries(XYZDetective PRIVATE SDL3::SDL3)