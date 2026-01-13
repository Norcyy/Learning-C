cmake_minimum_required(VERSION 4.0)

project(Something)

#find openGL Package
find_package(OpenGL REQUIRED)

#GLFW
add_subdirectory(thirdparty/glfw-3.3)
include_directories(thirdparty/glfw-3.3/include)

#Glad
add_library(glad thirdparty/glad/src/glad.c "src/main.c")
target_include_directories(glad PUBLIC thirdparty/glad/include)

#myproject executable
add_executable(debugexe "src/main.c")

include_directories("${CMAKE_CURRENT_SOURCE_DIR}/include")

#link libraries
target_link_libraries(debugexe glfw ${OPENGL_gl_LIBRARY} glad)