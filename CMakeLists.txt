cmake_minimum_required(VERSION 3.10)
project(stealer)
set(CMAKE_CXX_STANDARD 17)

include(FetchContent)
FetchContent_Declare(
    sqlite
    URL https://www.sqlite.org/2024/sqlite-amalgamation-3450000.zip
)
FetchContent_MakeAvailable(sqlite)

add_executable(stealer stealer.cpp ${sqlite_SOURCE_DIR}/sqlite3.c)
target_include_directories(stealer PRIVATE ${sqlite_SOURCE_DIR})

target_link_libraries(stealer PRIVATE wininet crypt32 bcrypt user32)
set_target_properties(stealer PROPERTIES LINK_FLAGS "-mwindows -static")
