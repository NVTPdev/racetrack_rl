cmake_minimum_required(VERSION 3.20)
project(racetrack LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_executable(racetrack src/main.cpp)

target_compile_options(racetrack PRIVATE
  -Wall -Wextra -Wpedantic -Wshadow -Wconversion
  "$<$<CONFIG:Debug>:-fsanitize=address,undefined;-fno-omit-frame-pointer>")
target_link_options(racetrack PRIVATE
  "$<$<CONFIG:Debug>:-fsanitize=address,undefined>")
target_compile_definitions(racetrack PRIVATE
  "$<$<CONFIG:Debug>:_GLIBCXX_ASSERTIONS>")
