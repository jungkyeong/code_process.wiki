# 버전 관리

version_003: define, debug print 추가

version_004: hex, string 변환 관리, 비밀번호 입력, json so 파일

version_005: config 파일 관리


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

### 시간 측정 테스트

> #include <chrono>   // time check, chrono

> auto start = std::chrono::high_resolution_clock::now(); // time check start

> auto end = std::chrono::high_resolution_clock::now(); // time check end

> auto duration = std::chrono::duration_cast<std::chrono::microseconds>(end - start);

> std::cout << "실행 시간: " << duration.count() / 1000.0 << " 밀리초" << std::endl; // time check print


