add_executable(tests tests.cpp)
target_link_libraries(tests PRIVATE felicity::libfelicity Catch2::Catch2WithMain)
