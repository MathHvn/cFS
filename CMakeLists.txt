cmake_minimum_required(VERSION 3.10)
project(cFS C)

file(GLOB_RECURSE SOURCES "apps/*.c" "libs/*.c" "osal/*.c" "psp/*.c" "tools/*.c")
add_executable(cFS_dummy ${SOURCES})
