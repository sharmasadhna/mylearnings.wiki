run cmake . #build Cmakelists.txt from current directory and generates lots of build artifacts creates MakeFile, we can run make --> which will generate binary that we can run.

create Cmakelists.txt
1. specify the project_name("")
2. cmake_min_version() #cmake --version on PC
3. set(CMAKE_CXX_STANDARD 14) #c++ version build against
4. set(CMAKE_CXX_FLAGS "-wall -pthread") # -wall -pthread etc..
5. add_subdir("") --> checks for Cmake.list in subdir

6. set(TARGET server) # TARGET name
7. set(SOURCES x.cpp y.cpp ...) # SOURCE name
8. add_executable("{$TARGET}" "{$SOURCES}") //TARGET (name of the binary) and SOURCES should be defined before

NOTE:
1. binary name, PULIC/PRIVATE/PROTECTED (accesssspecifier),
2. ${CMAKE_CURRENT_LIST_DIR}/include (all .h from currentpath include folder); 
3. ${CMAKE_SOURCE_DIR}/common/include # CMAKE_SOURCE_DIR: where cmake was originally invoked 

9. target_include_headers({$TARGET} <accessspecifier> "<all include paths>") 

10. target_link_libraries({$TARGET} <accessspecifier> "<all lib names ex: pthread>")


NOTE: any string variables shd be under double quotes else we may have parsing error, Since Cmake takes spaces as delimiters, ex: "${PROJECT_NAME}"