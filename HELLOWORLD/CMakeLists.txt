cmake_minimum_required(VERSION 3.28)
project(CMakeProject LANGUAGES CXX)
set(CMAKW_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)

option(BUILD_SHARED_LIBS "Build libraries as shared" OFF)

add_executable(main src/main.cpp)
target_compile_features(main PRIVATE cxx_std_17)

target_link_libraries(main
    PUBLIC
        GameLib
)

if (WIN32 AND (CMAKE_CXX_COMPILER_ID STREQUAL "GNU" OR (CMAKE_CXX_COMPILER_ID STREQUAL "Clang")))
    target_link_libraries(main PRIVATE
        -static-libgcc
        -static-libstdc++
    )
endif()

add_custom_command(TARGET main POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_directory
    ${CMAKE_SOURCE_DIR}/data
    COMMENT "Copying data directory to output directory"
)

enable_testing()

add_test(NAME SmokeTest
         COMMAND main
         WORKING_DIRECTORY ${CMAKE_RUNTIME_OUTPUT_DIRECTORY}
)

install(DIRECTORY "data/"
        DESTINATION "data"
        FILES_MATCHING PATTERN "*"
)

set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -m64")
set(CPACK_PACKING_NAME "HelloWorld")
set(CPACK_PACKING_VERSION "1.0.0")
set(CPACK_PACKING_VENDOR "HDU")
set(CPACK_PACKING_DESCRIPTION_SUMMARY "Hello-World")
set(CPACK_PACKING_CONTACT "contact@example.com")
include(CPack)