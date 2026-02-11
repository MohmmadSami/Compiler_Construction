cmake_minimum_required(VERSION 4.1)
project(Compiler_Construction_Lab_01)

set(CMAKE_CXX_STANDARD 20)

add_executable(Compiler_Construction_Lab_01 main.cpp
        "Question 01/by_goto.cpp"
        "Question 01/by_switch.cpp"
        "Question 01/Question 02/by_goto.cpp"
        "Question 02/by_goto.cpp"
        "Question 02/by_switch.cpp")
