cmake_minimum_required(VERSION 3.16)
project(data-tools LANGUAGES CXX)
add_executable(data-tools src/main.cpp)
set_target_properties(${PROJECT_NAME} PROPERTIES CXX_STANDARD 17)
