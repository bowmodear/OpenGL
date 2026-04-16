cmake_minimum_required(VERSION 4.2)
project(OpenGL)
cmake_policy(SET CMP0072 NEW)

set(CMAKE_MODULE_PATH ${CMAKE_MODULE_PATH} ${CMAKE_CURRENT_SOURCE_DIR}/cmake)

find_package(OpenGL REQUIRED)
find_package(glfw3 REQUIRED)

add_executable(OpenGL
        src/Application.cpp
        dependencies/GLAD/src/glad.c
)

target_include_directories(OpenGL PRIVATE dependencies/GLAD/include ${GLFW3_INCLUDE_DIR})

target_link_libraries(OpenGL ${GLFW3_LIBRARY} OpenGL::GL)
