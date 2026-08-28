# Test suite for motion_search

include(GoogleTest)

# Test data directory
set(TEST_DATA_DIR "${CMAKE_CURRENT_SOURCE_DIR}/test_data")

# Common test includes
include_directories(
  ${CMAKE_SOURCE_DIR}
  ${CMAKE_SOURCE_DIR}/motion_search
  ${CMAKE_CURRENT_SOURCE_DIR}
)

# Test: SIMD Primitives (moments functions)
add_executable(test_moments test_moments.cpp)
if(USE_HIGHWAY_SIMD)
  target_link_libraries(test_moments
    motion_search_lib
    motion_search_lib_simd
    GTest::gtest_main
  )
else()
  target_link_libraries(test_moments
    motion_search_lib
    GTest::gtest_main
  )
endif()
target_compile_definitions(test_moments PRIVATE TEST_DATA_DIR="${TEST_DATA_DIR}")
gtest_discover_tests(test_moments)

# Test: Motion Search Algorithms
add_executable(test_motion_search test_motion_search.cpp)
if(USE_HIGHWAY_SIMD)
  target_link_libraries(test_motion_search
    motion_search_lib
    motion_search_lib_simd
    GTest::gtest_main
  )
else()
  target_link_libraries(test_motion_search
    motion_search_lib
    GTest::gtest_main
  )
endif()
target_compile_definitions(test_motion_search PRIVATE TEST_DATA_DIR="${TEST_DATA_DIR}")
gtest_discover_tests(test_motion_search)

# Test: Frame Operations
add_executable(test_frame test_frame.cpp)
if(USE_HIGHWAY_SIMD)
  target_link_libraries(test_frame
    motion_search_lib
    motion_search_lib_simd
    GTest::gtest_main
  )
else()
  target_link_libraries(test_frame
    motion_search_lib
    GTest::gtest_main
  )
endif()
target_compile_definitions(test_frame PRIVATE TEST_DATA_DIR="${TEST_DATA_DIR}")
gtest_discover_tests(test_frame)

# Test: End-to-end Integration
add_executable(test_integration test_integration.cpp)
if(USE_HIGHWAY_SIMD)
  target_link_libraries(test_integration
    motion_search_lib
    motion_search_lib_simd
    GTest::gtest_main
  )
else()
  target_link_libraries(test_integration
    motion_search_lib
    GTest::gtest_main
  )
endif()
target_compile_definitions(test_integration PRIVATE TEST_DATA_DIR="${TEST_DATA_DIR}")
target_compile_definitions(test_integration PRIVATE MOTION_SEARCH_BIN="$<TARGET_FILE:motion_search>")
gtest_discover_tests(test_integration)

# Test: FFmpeg Reader Validation (only if FFmpeg is enabled)
if(ENABLE_FFMPEG)
  add_executable(test_ffmpeg_reader test_ffmpeg_reader.cpp)
  if(USE_HIGHWAY_SIMD)
    target_link_libraries(test_ffmpeg_reader
      motion_search_lib
      motion_search_lib_simd
      GTest::gtest_main
    )
  else()
    target_link_libraries(test_ffmpeg_reader
      motion_search_lib
      GTest::gtest_main
    )
  endif()
  target_compile_definitions(test_ffmpeg_reader PRIVATE TEST_DATA_DIR="${TEST_DATA_DIR}")
  gtest_discover_tests(test_ffmpeg_reader)
  message(STATUS "FFmpeg reader tests enabled")
endif()
