# 📘 Hướng dẫn Quy trình làm việc (Dev Workflow)

> Tài liệu hướng dẫn cài đặt, chạy dự án và quy trình Git cho team **SupermarketApp**.

---

## 1. Cách tải và chạy dự án (Setup & Run)

⚠️ **LƯU Ý QUAN TRỌNG:** Mọi người **không được** dùng nút "Run" mặc định của IDE (vì mỗi máy cấu hình khác nhau). Hãy dùng **CMake** để đảm bảo đồng bộ môi trường.

### Bước 1: Lấy code về máy
Mở Terminal (hoặc Git Bash), chạy lệnh:

```bash
git clone [https://github.com/uncletanh/SupermarketApp.git](https://github.com/uncletanh/SupermarketApp.git)
cd SupermarketApp

```

### Bước 2: Build và Chạy (Dùng CMake)

Chạy lần lượt các lệnh sau trong thư mục dự án:

```bash
mkdir build          # 1. Tạo thư mục build (để không làm rác thư mục code)
cd build             # 2. Vào thư mục build
cmake ..             # 3. Cấu hình dự án (Tạo Makefile/Solution)
cmake --build .      # 4. Biên dịch code ra file .exe

```

### Bước 3: Chạy ứng dụng

Sau khi build thành công, chạy lệnh tương ứng với hệ điều hành:

* **Windows:**
```powershell
.\Debug\SupermarketApp.exe
# Hoặc: .\SupermarketApp.exe

```




---

## 2. Quy trình Code (Git Workflow)

> **⚠️ QUY TẮC VÀNG:** Không bao giờ code trực tiếp trên nhánh `main`.

### Bước 1: Cập nhật code mới nhất

Trước khi bắt đầu làm tính năng mới, hãy chắc chắn code của bạn là mới nhất để tránh xung đột:

```bash
git checkout main       # Chuyển về nhánh chính
git pull origin main    # Kéo code mới nhất từ GitHub về

```

### Bước 2: Tạo nhánh riêng (Create Branch)

Đặt tên nhánh theo quy tắc: `feature/ten-chuc-nang` hoặc `fix/ten-loi`.
*(Ví dụ: `feature/login`, `feature/product-view`, `fix/wrong-calculation`)*

```bash
git checkout -b feature/ten-chuc-nang-cua-ban

```

### Bước 3: Code và Commit

Sau khi code xong một phần nhỏ (nên commit nhiều lần nhỏ thay vì 1 lần lớn):

```bash
git add .                           # Chọn tất cả file đã sửa
git commit -m "Mô tả ngắn gọn việc đã làm"

```

*Ví dụ commit message:* `Add ProductDAO class`, `Fix logic error in BillService`.

### Bước 4: Đẩy code lên GitHub (Push)

```bash
git push -u origin feature/ten-chuc-nang-cua-ban

```

### Bước 5: Tạo Pull Request (Merge code)

1. Vào trang GitHub của dự án.
2. Bạn sẽ thấy nút **"Compare & pull request"**. Bấm vào đó.
3. Review lại code của mình và bấm **Create Pull Request**.
4. Nhắn vào nhóm: *"Tao vừa đẩy code phần Login, Tiến Anh review merge giúp tao nhé!"*

---

## 3. Quy ước chung (Team Rules)

1. **Không commit file rác:** Tuyệt đối không `git add` các folder như `build/`, `.vscode/`, `.idea/` hoặc file `.exe`. (File `.gitignore` đã lo việc này, đừng xóa nó).
2. **Đặt tên biến:** Sử dụng Tiếng Anh, quy tắc **camelCase** (ví dụ: `myVariable`, `calculateTotal`).
3. **Tôn trọng cấu trúc thư mục:**
* File `.h` để trong `include/`
* File `.cpp` để trong `src/`
* File `.txt` để trong `data/`



```

```