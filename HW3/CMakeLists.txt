add_executable(HW3 main.cpp)

target_include_directories(HW3 PRIVATE ${COMMON_INCLUDES})

target_link_libraries(HW3 PRIVATE glfw glad_lib)

add_custom_command(TARGET HW3 POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_directory
        "${CMAKE_SOURCE_DIR}/assets"
        "$<TARGET_FILE_DIR:HW3>/assets"
)