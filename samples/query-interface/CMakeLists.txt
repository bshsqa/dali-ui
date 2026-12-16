CMAKE_MINIMUM_REQUIRED(VERSION 3.8.2)
PROJECT(query-interface.example LANGUAGES CXX)

SET(CMAKE_CXX_STANDARD 17)
IF(NOT COMMAND DALI_ADD_SAMPLE)
  INCLUDE("${CMAKE_CURRENT_LIST_DIR}/../common.cmake")
ENDIF()

IF(WIN32)
  SET(QUERY_INTERFACE_CMAKE "${dali${DALI_API_MAJOR}-core_QUERY_INTERFACE_CMAKE}")
ELSE()
  PKG_GET_VARIABLE(QUERY_INTERFACE_CMAKE dali${DALI_API_MAJOR}-core query_interface_cmake)
ENDIF()

IF(NOT EXISTS "${QUERY_INTERFACE_CMAKE}")
  IF(CMAKE_SOURCE_DIR STREQUAL CMAKE_CURRENT_SOURCE_DIR OR DALI_UI_SAMPLE_LIST)
    MESSAGE(FATAL_ERROR "Install the DALi core SDK with QueryInterface generator tools")
  ENDIF()
  MESSAGE(STATUS "Skipping query-interface.example: this SDK has no QueryInterface generator")
  RETURN()
ENDIF()

INCLUDE("${QUERY_INTERFACE_CMAKE}")
DALI_ADD_SAMPLE(query-interface.example query-interface-example.cpp cards.cpp component-checks.cpp)

# Both the contract and its implementations belong to this executable.
DALI_GENERATE_QUERY_INTERFACES(
  TARGET query-interface.example
  SOURCE_ROOT "${CMAKE_CURRENT_SOURCE_DIR}"
  INTERFACE_DIRS interfaces
  HEADER_LIST query-interface-headers.list
)

IF(CMAKE_SOURCE_DIR STREQUAL CMAKE_CURRENT_SOURCE_DIR)
  ENABLE_TESTING()
  ADD_TEST(NAME query-interface-self-test COMMAND query-interface.example --self-test)
  SET_TESTS_PROPERTIES(query-interface-self-test PROPERTIES TIMEOUT 30)
ENDIF()
