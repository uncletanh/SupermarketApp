cmake_minimum_required(VERSION 3.10)
project(SupermarketApp)

set(CMAKE_CXX_STANDARD 17)

# Include directories
include_directories(include)

# Tìm tất cả file .cpp trong src và các sub-folder
file(GLOB_RECURSE SOURCES "src/*.cpp")

# Tạo file thực thi
add_executable(SupermarketApp ${SOURCES}
        include/models/Product.h
        include/models/Account.h
        include/dao/ProductDAO.h
        include/services/ProductService.h
        include/ui/MainMenu.h
        include/utils/Utils.h)

# Copy folder data ra thư mục build để chạy
file(COPY data DESTINATION ${CMAKE_BINARY_DIR})