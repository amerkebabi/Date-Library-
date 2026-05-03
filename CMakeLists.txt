cmake_minimum_required(VERSION 3.10)
project(DateLibrary)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(DateApp main.cpp src/clsDate.cpp src/clsString.cpp)

target_include_directories(DateApp PUBLIC include)