cmake_minimum_required(VERSION 3.16)
project(pace2026_heuristic LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_library(rspr_embedded OBJECT
    third_party/rspr/rspr.cpp
)
target_compile_definitions(rspr_embedded PRIVATE main=rspr_main)
target_compile_options(rspr_embedded PRIVATE -O2 -w)
target_include_directories(rspr_embedded PRIVATE third_party/rspr)

add_executable(pace2026_heuristic
    src/pace2026_heuristic.cpp
    $<TARGET_OBJECTS:rspr_embedded>
)
target_compile_options(pace2026_heuristic PRIVATE -O2 -pipe -Wall -Wextra)
target_include_directories(pace2026_heuristic PRIVATE src third_party/rspr)

set_target_properties(pace2026_heuristic PROPERTIES
    RUNTIME_OUTPUT_DIRECTORY "${CMAKE_SOURCE_DIR}"
)
