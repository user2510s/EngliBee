cmake_minimum_required(VERSION 3.16)
project(EngliBee)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Adicionar DPP
include(FetchContent)
FetchContent_Declare(
  dpp
  GIT_REPOSITORY https://github.com/brainboxdotcc/DPP.git
  GIT_TAG master
)
FetchContent_MakeAvailable(dpp)

add_executable(EngliBee main.cpp)

target_link_libraries(EngliBee dpp)
