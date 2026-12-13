cmake_minimum_required(VERSION 3.20)

project(DistributedKV LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_executable(distributed_kv src/main.cpp)

target_compile_options(distributed_kv PRIVATE
    -Wall
    -Wextra
    -Wpedantic
)