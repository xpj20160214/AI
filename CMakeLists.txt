cmake_minimum_required(VERSION 3.16)
project(ai_cpp VERSION 0.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_executable(ai_cpp
    src/main.cpp
)

target_include_directories(ai_cpp PRIVATE include)
