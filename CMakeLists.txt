cmake_minimum_required(VERSION 3.19)

project("felicity" LANGUAGES CXX)

include(CTest)
include(GNUInstallDirs)

add_subdirectory(src)
add_subdirectory(tools)

if(BUILD_TESTING)
	find_package(Catch2 CONFIG REQUIRED)
	add_subdirectory(test)
endif()
