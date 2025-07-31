# 메모

### JSON Library SO 파일 설치
 2017  git clone https://github.com/open-source-parsers/jsoncpp.git
 2018  ls
 2019  cd jsoncpp
 2020  cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=ON
 2021  sudo apt  install cmake
 2022  cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=ON
 2023  cmake --build build
 2024  ls
 2025  mkdir -p /mnt/f/KMS/util_project/code_process/lib/jsoncpp/lib
 2026  mkdir -p /mnt/f/KMS/util_project/code_process/lib/jsoncpp/include
 2027  cp build/src/lib_json/libjsoncpp.so /mnt/f/KMS/util_project/code_process/lib/jsoncpp/lib/


