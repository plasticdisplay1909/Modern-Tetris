# Set the minimum required CMake version.
cmake_minimum_required(VERSION 3.20)

# Define the project name and enable C++ as the programming language.
project(ModernTetris LANGUAGES CXX)

# Set C++20 as the required language standard.
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Create a static library containing the core Tetris game logic.
# No SDL dependency, so the game logic can be tested independently.
add_library(tetris_core STATIC
    src/gameplay/Piece.cpp
    src/gameplay/Board.cpp
    src/gameplay/Collision.cpp
)

# Make the gameplay directory available for header file inclusion.
target_include_directories(tetris_core PUBLIC src/gameplay)

# Configure compiler warning options based on the compiler.
if(MSVC)
    # Enable high-level warnings and strict language conformance for MSVC.
    target_compile_options(tetris_core PRIVATE /W4 /permissive-)
else()
    # Enable common warnings and extra strict checks for GCC and Clang.
    target_compile_options(tetris_core PRIVATE -Wall -Wextra -Wpedantic)
endif()

# Create an option to enable or disable unit tests (enabled by default).
option(TETRIS_BUILD_TESTS "Build unit tests" ON)

# Build and configure tests only when the option is enabled.
if(TETRIS_BUILD_TESTS)
    # Enable CTest for running automated tests.
    enable_testing()

    # Include the tests directory and its CMake configuration.
    add_subdirectory(tests)
endif()