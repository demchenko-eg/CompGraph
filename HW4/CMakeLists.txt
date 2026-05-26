add_executable(HW4 main.cpp)

target_include_directories(HW4 PRIVATE ${COMMON_INCLUDES})

target_link_libraries(HW4 PRIVATE glfw glad_lib)

add_custom_command(TARGET HW4 POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_directory
        "${CMAKE_SOURCE_DIR}/assets"
        "$<TARGET_FILE_DIR:HW4>/assets"
)