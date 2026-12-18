cmake_minimum_required(VERSION 3.20)
project(tinyxxd C)
include(CheckIPOSupported)


check_ipo_supported(RESULT ipo_supported LANGUAGES C)
add_executable(${PROJECT_NAME} main.c)
set_target_properties(tinyxxd PROPERTIES RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR})
if(ipo_supported)
	set_property(TARGET ${PROJECT_NAME} PROPERTY INTERPROCEDURAL_OPTIMIZATION TRUE)
endif()

target_compile_options(${PROJECT_NAME} PRIVATE
	-O2
	-finline-functions
	-pipe
	-std=c99
	-march=native
	-fno-plt
	-ffunction-sections
	-fdata-sections
)
target_link_options(${PROJECT_NAME} PRIVATE
	LINKER:--gc-sections
	LINKER:-z,start-stop-gc
	LINKER:-z,now
)

target_compile_definitions(${PROJECT_NAME} PRIVATE _GNU_SOURCE)
if(WIN32)
    target_link_options(${PROJECT_NAME} PRIVATE -mwindows)
endif()

if(WIN32)
	set(CMAKE_TINYXXD_EXECUTABLE "${CMAKE_BINARY_DIR}\\${PROJECT_NAME}.exe" PARENT_SCOPE)
else()
	set(CMAKE_TINYXXD_EXECUTABLE "${CMAKE_BINARY_DIR}/${PROJECT_NAME}" PARENT_SCOPE)
endif()
