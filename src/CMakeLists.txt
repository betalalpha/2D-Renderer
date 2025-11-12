cmake_minimum_required(VERSION 3.10)
project(Renderer2D)

set(CMAKE_CXX_STANDARD 17)

# GLFW
add_subdirectory(external/glfw)

# Include directories
include_directories(external/glfw/include)
include_directories(external/glad/include)

# Source files
file(GLOB SOURCES src/*.cpp)

add_executable(Renderer2D ${SOURCES})

# Link GLFW + OpenGL
target_link_libraries(Renderer2D glfw opengl32)

