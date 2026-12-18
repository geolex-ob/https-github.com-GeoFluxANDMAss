cmake_minimum_required(VERSION 3.16)
project(GeoFluxANDMAss LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)
set(CMAKE_AUTOUIC ON)

find_package(Qt5 REQUIRED COMPONENTS Core Gui Widgets)

add_executable(GeoFluxANDMAss
    main.cpp
    mainwindow.cpp
    knbkeditordialog.cpp
    tankvolumetab.cpp
    ipttab.cpp
    resources.qrc
    resources.qrc
)

# Иконка в .exe (только Windows)
if(WIN32)
    target_sources(GeoFluxANDMAss PRIVATE app.rc)
endif()

target_link_libraries(GeoFluxANDMAss PRIVATE
    Qt5::Core
    Qt5::Gui
    Qt5::Widgets
)