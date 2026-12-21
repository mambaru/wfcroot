cmake_minimum_required(VERSION 3.10)

project(wfcroot VERSION "0.9.10" )

set(BUILD_TESTING OFF)

include(cmake/ci.cmake)

wci_submodule(NAME wfc SUPERMODULE RECURSIVE)
wci_submodule(NAME wfc_core )
wci_submodule(NAME wfc_io )
wci_submodule(NAME wfc_jsonrpc )

add_subdirectory(wfcroot)

if ( BUILD_WONDERWAFFEL )
  add_subdirectory(wonderwaffel)
endif()

if ( BUILD_TESTING )
  enable_testing()
  add_subdirectory(tests)
endif()

include(cmake/install.cmake)
