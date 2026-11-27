cmake_minimum_required(VERSION 3.21)
project(Pitch432Pro LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)

find_package(Qt6 REQUIRED COMPONENTS Widgets)
find_package(SndFile CONFIG REQUIRED)

find_path(RUBBERBAND_INCLUDE_DIR rubberband/RubberBandStretcher.h REQUIRED)
find_library(RUBBERBAND_LIBRARY NAMES rubberband rubberband-library REQUIRED)

qt_add_executable(Pitch432Pro src/main.cpp)

target_include_directories(Pitch432Pro PRIVATE ${RUBBERBAND_INCLUDE_DIR})

target_link_libraries(Pitch432Pro PRIVATE
    Qt6::Widgets
    SndFile::sndfile
    ${RUBBERBAND_LIBRARY}
)

if(WIN32)
    set_target_properties(Pitch432Pro PROPERTIES WIN32_EXECUTABLE TRUE)
endif()
