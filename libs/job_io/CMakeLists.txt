cmake_minimum_required(VERSION 3.25)
project(JosephsOddBuilder_IO
    VERSION 0.1
    DESCRIPTION "I/O abstraction layer for Joseph's Odd Builder"
    LANGUAGES CXX
)

set(JOBIO_SOURCES
    pty_env.cpp
    pty_env_posix.cpp
    pty_env_xdg.cpp
    pty_dot.cpp
    pty_environ.cpp
    pty_io.cpp
    job_process.cpp

    job_ini.cpp

    job_xdg_paths.cpp
    job_xdg_entry.cpp
    job_xdg.cpp

    file_io.cpp
    mock_io.cpp
    io_factory.cpp

    job_shared_memory.cpp

    job_syslink.cpp
    job_dir.cpp
    job_file.cpp

    job_mem_lock.cpp
    job_mmap.cpp
    job_range_pool.cpp
    job_page_pool.cpp
    job_size_pool.cpp
    job_arena_pool.cpp
)

set(JOBIO_HEADERS
    io_base.h

    pty_env.h
    pty_env_posix.h #  POSIX.1-2017

    pty_dot.h
    pty_environ.h ## extern char **environ;
    pty_io.h

    job_ini.h

    pty_env_xdg.h   #  https://specifications.freedesktop.org/basedir/latest/#variables
    job_xdg_paths.h
    job_xdg_exec.h
    job_xdg_entry.h
    job_xdg_desktop_entry.h
    job_xdg.h
    job_process.h

    file_io.h
    mock_io.h
    job_shared_memory_header.h
    job_shared_memory.h
    io_factory.h

    job_permissions.h
    job_dir.h
    job_tmp_dir.h
    job_syslink.h
    job_file.h
    job_tmp_file.h

    job_mem_range.h
    job_mem_extent.h
    job_mem_region_concept.h
    job_mem_page.h
    job_mem_span.h
    job_mem_size.h

    job_mem_lock.h
    job_mmap.h

    job_mem_pool.h
    job_range_pool.h
    job_page_pool.h
    job_size_pool.h
    job_arena_pool.h
)

set(JOBIO_COMPILE_THIS
    ${JOBIO_HEADERS}
    ${JOBIO_SOURCES}
)

if(BUILD_SHARED_LIBS)
    add_library(JosephsOddBuilder_IO SHARED ${JOBIO_COMPILE_THIS})
else()
    add_library(JosephsOddBuilder_IO STATIC ${JOBIO_COMPILE_THIS})
endif()
add_library(Job::IO ALIAS JosephsOddBuilder_IO)

target_compile_options(JosephsOddBuilder_IO PRIVATE
    -freflection
    -fcontracts
)

target_link_options(JosephsOddBuilder_IO PRIVATE
    -fcontracts
)

set_target_properties(JosephsOddBuilder_IO PROPERTIES
    EXPORT_NAME IO
    VERSION ${PROJECT_VERSION}
    SOVERSION ${PROJECT_VERSION_MAJOR}
    OUTPUT_NAME "JobIO"
    CXX_STANDARD 26
    CXX_STANDARD_REQUIRED ON
    CXX_EXTENSIONS OFF
)

target_include_directories(JosephsOddBuilder_IO PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/job_io>
)

target_link_libraries(JosephsOddBuilder_IO PRIVATE
    Job::Core
    Job::Threads
    Job::Crypto
)

install(TARGETS JosephsOddBuilder_IO
    EXPORT JobIOTargets
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    INCLUDES DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
)

install(FILES ${JOBIO_HEADERS} DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/job_io)

# [pkgconfig]
set(PKGCONFIG_INSTALL_DIR "${CMAKE_INSTALL_LIBDIR}/pkgconfig")
set(PKGCONFIG_FILE "${CMAKE_CURRENT_BINARY_DIR}/JobIO.pc")
configure_file("${CMAKE_CURRENT_SOURCE_DIR}/JobIO.pc.in" "${PKGCONFIG_FILE}" @ONLY)
install(FILES "${PKGCONFIG_FILE}" DESTINATION "${PKGCONFIG_INSTALL_DIR}")

# [Cmake packaging]
set(JOBIO_CMAKE_INSTALL ${CMAKE_INSTALL_LIBDIR}/cmake/JobIO)

install(EXPORT JobIOTargets
    FILE JobIOTargets.cmake
    NAMESPACE Job::
    DESTINATION "${JOBIO_CMAKE_INSTALL}"
)

set(JOBIO_VERSION_FILE "${CMAKE_CURRENT_BINARY_DIR}/JobIOConfigVersion.cmake")
write_basic_package_version_file(
    "${JOBIO_VERSION_FILE}"
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY SameMajorVersion
)
install(FILES ${JOBIO_VERSION_FILE} DESTINATION ${JOBIO_CMAKE_INSTALL})

set(JOBIO_CONFIG_FILE ${CMAKE_CURRENT_BINARY_DIR}/JobIOConfig.cmake)
configure_package_config_file(
    "${CMAKE_CURRENT_SOURCE_DIR}/JobIOConfig.cmake.in"
    "${JOBIO_CONFIG_FILE}"
    INSTALL_DESTINATION "${JOBIO_CMAKE_INSTALL}"
)
install(FILES ${JOBIO_CONFIG_FILE} DESTINATION ${JOBIO_CMAKE_INSTALL})