# This is the main binary. List your C files here.
add_executable(lab11_server
  picow_bt_example_freertos.c
  gatt_counter.c
  temp_sense.c
)

target_compile_definitions(lab11_server PRIVATE
  CYW43_TASK_STACK_SIZE=1024
  NO_SYS=0
)

# Add the libraries to the build
target_link_libraries(lab11_server PRIVATE
  pico_stdlib
  pico_async_context_freertos
  pico_cyw43_arch_lwip_sys_freertos
  FreeRTOS-Kernel-Heap4
  pico_btstack_cyw43
  pico_btstack_ble
  hardware_adc
)

pico_btstack_make_gatt_header(lab11_server PUBLIC ${CMAKE_SOURCE_DIR}/include/gatt_counter.gatt)

pico_set_program_name(lab11_server "server")
pico_set_program_version(lab11_server "0.1")

# Modify the below lines to enable/disable output over UART/USB.
# These are mutually exclusive, only set one.
pico_enable_stdio_uart(lab11_server 1)
pico_enable_stdio_usb(lab11_server 0)

pico_add_extra_outputs(lab11_server)


add_custom_target(flash_server picotool load -f $<TARGET_FILE:lab11_server> DEPENDS lab11_server)

# Flash lab11_server onto the target Pico W through the debug probe (a second Pico running
# debugprobe firmware, wired over SWD). Use this instead of flash_server when the probe is the
# board plugged into USB: picotool would write to the probe and wipe its firmware.
#   cmake --build build --target openocd_flash
# OPENOCD_PATH (env var or -D) is only needed if openocd can't find its scripts on its own.
find_program(OPENOCD openocd REQUIRED)
if(NOT OPENOCD_PATH AND DEFINED ENV{OPENOCD_PATH})
  set(OPENOCD_PATH $ENV{OPENOCD_PATH})
endif()
if(OPENOCD_PATH)
  set(OPENOCD_SEARCH -s ${OPENOCD_PATH})
endif()
add_custom_target(openocd_flash
  ${OPENOCD} ${OPENOCD_SEARCH}
    -f interface/cmsis-dap.cfg -f target/rp2040.cfg
    -c "adapter speed 5000"
    -c "program $<TARGET_FILE:lab11_server> verify reset exit"
  DEPENDS lab11_server
  COMMENT "Flashing lab11_server through the debug probe"
  VERBATIM)
