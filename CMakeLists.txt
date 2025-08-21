cmake_minimum_required(VERSION 4.1.0 )
project(okmemo CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

    
# 모든 소스 코드를 라이브러리 타겟으로 정의
  file(GLOB SRC 
      "${CMAKE_CURRENT_SOURCE_DIR}/src/*.cpp"
  )
  add_library(okmemoLib
      ${SRC}
  )

# 라이브러리에 필요한 헤더 파일 경로를 지정
target_include_directories(okmemoLib PUBLIC 
        ${CMAKE_CURRENT_SOURCE_DIR}/lib/imgui
        ${CMAKE_CURRENT_SOURCE_DIR}/lib/nlohmannJson
        ${CMAKE_CURRENT_SOURCE_DIR}/inc
)   

# main.cpp을 실행 파일로 지정
add_executable(okmemo main.cpp)     

# 모든 라이브러리를 링크
target_link_libraries(okmemo PRIVATE okmemoLib)

set(CPACK_PROJECT_NAME ${PROJECT_NAME})
set(CPACK_PROJECT_VERSION ${PROJECT_VERSION})
include(CPack)

