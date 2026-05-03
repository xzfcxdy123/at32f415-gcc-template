cmake_minimum_required(VERSION 3.22)

enable_language(C ASM)

set(MX_Defines_Syms 
	AT32F415CBT7
)

set(MX_Include_Dirs
    ${CMAKE_CURRENT_SOURCE_DIR}/../../core/inc
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f415/inc
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/cmsis/at32f415/inc
)

set(MX_Application_Src
    ${CMAKE_CURRENT_SOURCE_DIR}/../../core/src/main.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../core/src/syscalls.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../core/src/sysmem.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../core/src/at32f415_it.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../startup_at32f415.s
)

set(AT32_Drivers_Src
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/cmsis/at32f415/src/system_at32f415.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f415/src/at32f415_adc.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f415/src/at32f415_can.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f415/src/at32f415_cmp.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f415/src/at32f415_crc.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f415/src/at32f415_crm.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f415/src/at32f415_debug.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f415/src/at32f415_dma.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f415/src/at32f415_ertc.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f415/src/at32f415_exint.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f415/src/at32f415_flash.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f415/src/at32f415_gpio.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f415/src/at32f415_i2c.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f415/src/at32f415_misc.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f415/src/at32f415_pwc.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f415/src/at32f415_sdio.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f415/src/at32f415_spi.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f415/src/at32f415_tmr.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f415/src/at32f415_usart.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f415/src/at32f415_usb.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f415/src/at32f415_wdt.c
    ${CMAKE_CURRENT_SOURCE_DIR}/../../libraries/at32f415/src/at32f415_wwdt.c
)

set(MX_LINK_DIRS

)

set(MX_LINK_LIBS 
    at32_drivers
    ${TOOLCHAIN_LINK_LIBRARIES}
)

add_library(at32cubemx INTERFACE)
target_include_directories(at32cubemx INTERFACE ${MX_Include_Dirs})
target_compile_definitions(at32cubemx INTERFACE ${MX_Defines_Syms})

add_library(at32_drivers OBJECT)
target_sources(at32_drivers PRIVATE ${AT32_Drivers_Src})
target_link_libraries(at32_drivers PUBLIC at32cubemx)

target_sources(${CMAKE_PROJECT_NAME} PRIVATE ${MX_Application_Src})

target_link_directories(${CMAKE_PROJECT_NAME} PRIVATE ${MX_LINK_DIRS})

target_link_libraries(${CMAKE_PROJECT_NAME} ${MX_LINK_LIBS})

set_target_properties(${CMAKE_PROJECT_NAME} PROPERTIES ADDITIONAL_CLEAN_FILES ${CMAKE_PROJECT_NAME}.map)

if((CMAKE_C_STANDARD EQUAL 90) OR (CMAKE_C_STANDARD EQUAL 99))
    message(ERROR "Generated code requires C11 or higher")
endif()
