add_library(libfelicity libfelicity.cpp)
add_library(felicity::libfelicity ALIAS libfelicity)

set_target_properties(
    libfelicity
    PROPERTIES OUTPUT_NAME felicity
)

target_compile_features(libfelicity PUBLIC cxx_std_17)

target_include_directories(
    libfelicity
    PUBLIC
        $<INSTALL_INTERFACE:include>
        $<BUILD_INTERFACE:${CMAKE_SOURCE_DIR}/include>
    PRIVATE
        ${CMAKE_SOURCE_DIR}/src/include
)

install(TARGETS libfelicity
    EXPORT felicity-targets
    LIBRARY  DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE  DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME  DESTINATION ${CMAKE_INSTALL_BINDIR}
    INCLUDES DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
)

install(
    DIRECTORY ${PROJECT_SOURCE_DIR}/include/
    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
)

install(
    EXPORT felicity-targets
    FILE felicity-config.cmake
    NAMESPACE felicity::
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/felicity
)
