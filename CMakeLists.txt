cmake_minimum_required(VERSION 3.13)

project(power_source_10A_Uppsala C CXX ASM)
set(CMAKE_C_STANDARD 11)
set(CMAKE_CXX_STANDARD 17)

# Check if building for Pico (cross-compile)
if(CMAKE_CROSSCOMPILING)
    include(pico_sdk_import.cmake)
    pico_sdk_init()
endif()

# Only build Pico application if cross-compiling
if(CMAKE_CROSSCOMPILING)
add_executable(power_source_10A_Uppsala
    ${CMAKE_CURRENT_LIST_DIR}/source/power_source.c
    ${CMAKE_CURRENT_LIST_DIR}/source/main_timer.c
    ${CMAKE_CURRENT_LIST_DIR}/source/rstl_protocol.c
    ${CMAKE_CURRENT_LIST_DIR}/source/uart_talks.c
    ${CMAKE_CURRENT_LIST_DIR}/source/psu_talks.c
    ${CMAKE_CURRENT_LIST_DIR}/source/writing_to_dac.c
    ${CMAKE_CURRENT_LIST_DIR}/source/pwm_output.c
    ${CMAKE_CURRENT_LIST_DIR}/source/i2c_outputs.c
    ${CMAKE_CURRENT_LIST_DIR}/source/adc_inputs.c
    ${CMAKE_CURRENT_LIST_DIR}/source/compilation_time.c
    ${CMAKE_CURRENT_LIST_DIR}/source/debugging.c
)

target_compile_definitions(power_source_10A_Uppsala PRIVATE
    PICO_PRINTF_FLOAT_SUPPORT=1
    PICO_SCANF_FLOAT_SUPPORT=1
    $<$<CONFIG:Debug>:APP_DEBUG_BUILD=1>
    $<$<CONFIG:Release>:APP_RELEASE_BUILD=1>
)

# Picotool/uf2 conversion in your SDK setup expects an .elf extension
set_target_properties(power_source_10A_Uppsala PROPERTIES SUFFIX ".elf")

# compilation_time.c rebuilding mechanism
add_custom_target(
    force_compilation_time_for_power_source ALL
    COMMAND ${CMAKE_COMMAND} -E touch ${CMAKE_CURRENT_BINARY_DIR}/phony_timestamp
    BYPRODUCTS ${CMAKE_CURRENT_BINARY_DIR}/phony_timestamp
    COMMENT "Touch phony_timestamp to force recompilation of compilation_time.c"
)

set_source_files_properties(
    ${CMAKE_CURRENT_LIST_DIR}/source/compilation_time.c
    PROPERTIES
        OBJECT_DEPENDS ${CMAKE_CURRENT_BINARY_DIR}/phony_timestamp
)

# Linking
target_link_libraries(power_source_10A_Uppsala
	pico_stdlib
	pico_time
	hardware_timer
	hardware_uart
	hardware_irq
	hardware_pwm
	hardware_adc
	hardware_i2c
)

# usb & uart outputs settings
pico_enable_stdio_usb(power_source_10A_Uppsala 0)
pico_enable_stdio_uart(power_source_10A_Uppsala 1)

target_compile_definitions(power_source_10A_Uppsala PRIVATE
    PICO_DEFAULT_UART=1
    PICO_DEFAULT_UART_TX_PIN=4
    PICO_DEFAULT_UART_RX_PIN=5
)

# create map/bin/hex/uf2 file etc.
pico_add_extra_outputs(power_source_10A_Uppsala)

# Archive UF2 in bin/<build-type>-<timestamp>-<git-hash>.uf2.
if(CMAKE_CONFIGURATION_TYPES)
    set(UF2_ARCHIVE_BUILD_KIND "$<LOWER_CASE:$<CONFIG>>")
else()
    string(TOLOWER "${CMAKE_BUILD_TYPE}" BUILD_TYPE_LOWER)
    if(BUILD_TYPE_LOWER STREQUAL "")
        set(BUILD_TYPE_LOWER "default")
    endif()
    set(UF2_ARCHIVE_BUILD_KIND "${BUILD_TYPE_LOWER}")
endif()

set(UF2_ARCHIVE_GIT_HASH "nogit")
find_package(Git QUIET)
if(GIT_FOUND)
    execute_process(
        COMMAND "${GIT_EXECUTABLE}" rev-parse --short=10 HEAD
        WORKING_DIRECTORY "${CMAKE_CURRENT_LIST_DIR}"
        OUTPUT_VARIABLE UF2_ARCHIVE_GIT_HASH
        RESULT_VARIABLE UF2_ARCHIVE_GIT_RESULT
        OUTPUT_STRIP_TRAILING_WHITESPACE
        ERROR_QUIET
    )
    if(NOT UF2_ARCHIVE_GIT_RESULT EQUAL 0 OR UF2_ARCHIVE_GIT_HASH STREQUAL "")
        set(UF2_ARCHIVE_GIT_HASH "nogit")
    endif()
endif()

add_custom_command(TARGET power_source_10A_Uppsala POST_BUILD
    COMMAND ${CMAKE_COMMAND}
        -DINPUT_UF2="${CMAKE_CURRENT_BINARY_DIR}/power_source_10A_Uppsala.uf2"
        -DOUTPUT_DIR="${CMAKE_CURRENT_LIST_DIR}/bin"
        -DBUILD_KIND="${UF2_ARCHIVE_BUILD_KIND}"
        -DGIT_HASH="${UF2_ARCHIVE_GIT_HASH}"
        -P "${CMAKE_CURRENT_LIST_DIR}/cmake/archive_uf2.cmake"
    COMMENT "Archive UF2 with build kind, timestamp and git hash"
)

endif()  # CMAKE_CROSSCOMPILING check

