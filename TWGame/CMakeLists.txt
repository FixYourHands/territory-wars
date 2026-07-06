cmake_minimum_required(VERSION 3.15)
project(TWGame LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(SFML 3.0 COMPONENTS Graphics Window System Audio Network REQUIRED)

set(GAME_SOURCES
    src/main.cpp
    src/Animation.cpp
    src/BaseSprite.cpp
    src/MouseEventProcessor.cpp
    src/SoldierSprite.cpp
    src/Tile.cpp
    src/TileAnimationManager.cpp 
    src/TileMap.cpp
)

add_executable(${PROJECT_NAME} ${GAME_SOURCES})
target_include_directories(${PROJECT_NAME} PRIVATE include)
target_link_libraries(${PROJECT_NAME} PRIVATE 
    SFML::Graphics 
    SFML::Window 
    SFML::System 
    SFML::Audio 
    SFML::Network
)
message(STATUS "FOUND SFML 3.0 AT: ${SFML_DIR}")

if(WIN32)
    add_custom_command(TARGET ${PROJECT_NAME} POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_directory
        "${SFML_DIR}/../../../bin"
        $<TARGET_FILE_DIR:${PROJECT_NAME}>
    )
endif()

add_custom_command(TARGET ${PROJECT_NAME} POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_directory
    "${CMAKE_CURRENT_SOURCE_DIR}/images"
    "$<TARGET_FILE_DIR:${PROJECT_NAME}>/images"
)