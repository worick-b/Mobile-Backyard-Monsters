cmake_minimum_required(VERSION 3.22.1)
project(bym_offline LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_library(native_app_glue STATIC
    ${ANDROID_NDK}/sources/android/native_app_glue/android_native_app_glue.c
)
target_include_directories(native_app_glue PUBLIC
    ${ANDROID_NDK}/sources/android/native_app_glue
)

add_library(ruffle_bridge SHARED IMPORTED)
set_target_properties(ruffle_bridge PROPERTIES
    IMPORTED_LOCATION ${CMAKE_CURRENT_SOURCE_DIR}/../jniLibs/${ANDROID_ABI}/libruffle_bridge.so
)

add_library(bym_offline SHARED
    main.cpp
)

target_include_directories(bym_offline PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${CMAKE_CURRENT_SOURCE_DIR}/third_party
)

target_link_libraries(bym_offline
    native_app_glue
    ruffle_bridge
    android
    EGL
    GLESv3
    log
)
