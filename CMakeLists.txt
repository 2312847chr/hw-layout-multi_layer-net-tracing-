cmake_minimum_required(VERSION 3.16)
project(net_trace_cpp_nolib LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE Release)
endif()

add_executable(trace
  trace.cpp
  src/cli.cpp
  src/rule_parser.cpp
  src/layout_reader.cpp
  src/geom_ortho.cpp
  src/spatial_index.cpp
  src/ortho_rect.cpp
  src/engine.cpp
  src/writer.cpp
)

target_include_directories(trace PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/src)

if (MSVC)
  target_compile_options(trace PRIVATE
    $<$<CONFIG:Release>:/O2>
    $<$<CONFIG:RelWithDebInfo>:/O2>
  )
  target_compile_definitions(trace PRIVATE
    $<$<CONFIG:Release>:NDEBUG>
    $<$<CONFIG:RelWithDebInfo>:NDEBUG>
  )
endif()

