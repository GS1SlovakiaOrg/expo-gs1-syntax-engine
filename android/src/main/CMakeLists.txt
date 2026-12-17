cmake_minimum_required(VERSION 3.22)

project(gs1encoders LANGUAGES C)

# This CMakeLists.txt lives in src/main (not src/main/cpp) on purpose:
# it keeps c-lib/ inside the CMake source tree, so object file paths stay
# relative (CMakeFiles/gs1encoders.dir/c-lib/...) instead of embedding the
# absolute source path. Absolute paths can exceed Windows MAX_PATH when the
# package is installed in a deep node_modules directory.
set(GS1_SOURCE_DIR "${CMAKE_CURRENT_LIST_DIR}/c-lib")
set(GS1_WRAPPER_DIR "${CMAKE_CURRENT_LIST_DIR}/cpp")

# Collect GS1 syntax lint source files
file(GLOB GS1_LINT_SOURCES CONFIGURE_DEPENDS
    "${GS1_SOURCE_DIR}/syntax/lint_*.c"
)

# Main GS1 source files
set(GS1_SOURCES
    "${GS1_SOURCE_DIR}/ai.c"
    "${GS1_SOURCE_DIR}/dl.c"
    "${GS1_SOURCE_DIR}/scandata.c"
    "${GS1_SOURCE_DIR}/syn.c"
    "${GS1_SOURCE_DIR}/gs1encoders.c"
    "${GS1_SOURCE_DIR}/syntax/gs1syntaxdictionary.c"
    ${GS1_LINT_SOURCES}
)

# Build shared native library
add_library(gs1encoders SHARED
    ${GS1_SOURCES}
    "${GS1_WRAPPER_DIR}/gs1encoders_wrap.c"
)

# Include directories
target_include_directories(gs1encoders PRIVATE
    "${GS1_SOURCE_DIR}"
    "${GS1_WRAPPER_DIR}"
)

# Compile definitions
target_compile_definitions(gs1encoders PRIVATE
    GS1_LINTER_ERR_STR_EN
)
