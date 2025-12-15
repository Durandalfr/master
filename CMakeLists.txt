cmake_minimum_required(VERSION 3.5)

project(Mon_premier_projet LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(Mon_premier_projet main.cpp)

include(GNUInstallDirs)
install(TARGETS Mon_premier_projet
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)
