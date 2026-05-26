add_executable(HW5 main.cpp)

target_include_directories(HW5 PRIVATE ${COMMON_INCLUDES})

target_link_libraries(HW5 PRIVATE glfw glad_lib)

add_custom_command(TARGET HW5 POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_directory
        "${CMAKE_SOURCE_DIR}/assets"
        "$<TARGET_FILE_DIR:HW5>/assets"
)