add_executable(felicity felicity.cpp)
target_link_libraries(felicity PRIVATE felicity::libfelicity)

install(
    TARGETS felicity
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)
