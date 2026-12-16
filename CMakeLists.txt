cmake_minimum_required(VERSION 3.21)
project(EdsanArmController VERSION 2.2.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)

find_package(Qt6 REQUIRED COMPONENTS Widgets SerialPort OpenGLWidgets)
find_package(Eigen3 REQUIRED NO_MODULE)
# GoogleTest is optional: the application builds without it, tests only if it is installed.
find_package(GTest QUIET)

add_library(arm_core STATIC
    src/core/RobotConfig.cpp
    src/core/Kinematics.cpp
    src/core/SerialLink.cpp
    src/core/MockGrbl.cpp
    src/core/JobRunner.cpp
    src/core/StlLoader.cpp
    src/core/GcodeGenerator.cpp
)

target_include_directories(arm_core PUBLIC src)
target_link_libraries(arm_core PUBLIC
    Qt6::Core
    Qt6::SerialPort
    Eigen3::Eigen
)

add_executable(EdsanArmController
    src/main.cpp
    src/ui/ArmViewerWidget.cpp
    src/ui/MainWindow.cpp
)

target_link_libraries(EdsanArmController PRIVATE
    arm_core
    Qt6::Widgets
    Qt6::OpenGLWidgets
)

if(MSVC)
    # Source files are UTF-8. Without /utf-8 MSVC reads them as Windows-1252 and every
    # degree sign shows up as "Â°".
    target_compile_options(arm_core PUBLIC /utf-8)
    target_compile_options(EdsanArmController PRIVATE /utf-8)
endif()

if(WIN32)
    target_compile_definitions(arm_core PUBLIC NOMINMAX WIN32_LEAN_AND_MEAN)
    target_compile_definitions(EdsanArmController PRIVATE NOMINMAX WIN32_LEAN_AND_MEAN)
    target_link_libraries(EdsanArmController PRIVATE opengl32 glu32)
else()
    find_package(OpenGL REQUIRED)
    target_link_libraries(EdsanArmController PRIVATE OpenGL::GL OpenGL::GLU)
endif()

add_custom_command(TARGET EdsanArmController POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E make_directory "$<TARGET_FILE_DIR:EdsanArmController>/config"
    COMMAND ${CMAKE_COMMAND} -E copy_if_different
        "${CMAKE_SOURCE_DIR}/config/robot_config.json"
        "$<TARGET_FILE_DIR:EdsanArmController>/config/robot_config.json"
)

if(GTest_FOUND)
    enable_testing()
    include(GoogleTest)

    add_executable(arm_tests tests/test_robot.cpp)
    target_link_libraries(arm_tests PRIVATE arm_core GTest::gtest GTest::gtest_main)
    gtest_discover_tests(arm_tests)

    # End-to-end tests: SerialLink <-> MockGrbl <-> MainWindow jog logic (needs a Qt event loop)
    add_executable(arm_link_tests tests/test_link.cpp src/ui/ArmViewerWidget.cpp src/ui/MainWindow.cpp)
    target_include_directories(arm_link_tests PRIVATE src)
    target_link_libraries(arm_link_tests PRIVATE arm_core Qt6::Widgets Qt6::OpenGLWidgets GTest::gtest)
    if(WIN32)
        target_link_libraries(arm_link_tests PRIVATE opengl32 glu32)
    else()
        target_link_libraries(arm_link_tests PRIVATE OpenGL::GL OpenGL::GLU)
    endif()
    add_test(NAME arm_link_tests COMMAND arm_link_tests)
    set_tests_properties(arm_link_tests PROPERTIES ENVIRONMENT "QT_QPA_PLATFORM=offscreen")
else()
    message(STATUS "GoogleTest not found - building the application only (tests skipped)")
endif()
