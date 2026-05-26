cmake_minimum_required(VERSION 3.20)
project(labmaze LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)
set(CMAKE_CXX_VISIBILITY_PRESET hidden)
set(CMAKE_VISIBILITY_INLINES_HIDDEN ON)

find_package(Python REQUIRED COMPONENTS Interpreter Development.Module)
find_package(pybind11 CONFIG REQUIRED)

include(FetchContent)
set(ABSL_PROPAGATE_CXX_STD ON  CACHE BOOL "" FORCE)
set(ABSL_ENABLE_INSTALL    OFF CACHE BOOL "" FORCE)
set(BUILD_TESTING          OFF CACHE BOOL "" FORCE)
FetchContent_Declare(
  absl
  URL      https://github.com/abseil/abseil-cpp/archive/refs/tags/20260107.1.tar.gz
  URL_HASH SHA256=4314e2a7cbac89cac25a2f2322870f343d81579756ceff7f431803c2c9090195
)
FetchContent_MakeAvailable(absl)

add_library(labmaze_cc STATIC
  labmaze/cc/algorithm.cc
  labmaze/cc/char_grid.cc
  labmaze/cc/flood_fill.cc
  labmaze/cc/random_maze.cc
  labmaze/cc/text_maze.cc
)
target_include_directories(labmaze_cc PUBLIC ${CMAKE_SOURCE_DIR})
target_link_libraries(labmaze_cc PUBLIC absl::strings)

pybind11_add_module(_defaults MODULE labmaze/cc/python/_defaults.cc)
target_include_directories(_defaults PRIVATE ${CMAKE_SOURCE_DIR})

pybind11_add_module(_random_maze MODULE labmaze/cc/python/_random_maze.cc)
target_link_libraries(_random_maze PRIVATE labmaze_cc)

install(TARGETS _defaults
        LIBRARY DESTINATION labmaze/cc/python
        RUNTIME DESTINATION labmaze/cc/python)
install(TARGETS _random_maze
        LIBRARY DESTINATION labmaze/cc/python
        RUNTIME DESTINATION labmaze/cc/python)
