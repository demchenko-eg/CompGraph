add_executable(HW2 main.cpp)

target_include_directories(HW2 PRIVATE ${COMMON_INCLUDES})

target_link_libraries(HW2 PRIVATE glfw glad_lib)

add_custom_command(TARGET HW2 POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_directory
        "${CMAKE_SOURCE_DIR}/assets"
        "$<TARGET_FILE_DIR:HW2>/assets"
)