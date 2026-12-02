cmake_minimum_required(VERSION 3.28)

project(
  cxx_cmake_template
  VERSION 0.1.0
  DESCRIPTION "CXX CMake Template"
  LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_executable(${PROJECT_NAME} src/main.cpp)
