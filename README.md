# CHEM MASTER PRO

Website ôn tập Hóa học chạy trên GitHub Pages.

## Đưa website lên GitHub Pages

1. Đăng nhập GitHub và tạo repository mới, ví dụ `chem-master-pro`.
2. Chọn **Public** (hoặc kiểm tra quyền Pages theo gói tài khoản).
3. Chọn **Add file → Upload files**.
4. Tải `index.html` lên thư mục gốc của repository rồi chọn **Commit changes**.
5. Vào **Settings → Pages**.
6. Ở **Build and deployment**, chọn **Deploy from a branch**.
7. Chọn branch `main`, folder `/ (root)`, nhấn **Save**.
8. Đợi GitHub triển khai và mở địa chỉ dạng:
   `https://TEN-GITHUB-CUA-BAN.github.io/chem-master-pro/`

## Tính năng trong bản này

- Giao diện responsive cho máy tính và điện thoại.
- Thư viện kiến thức: nhập nội dung hoặc đọc file TXT/MD.
- Trắc nghiệm mẫu Hóa học: Este – Lipit, Polymer, Điện hóa.
- Chấm điểm, giải thích, lưu câu sai.
- Thống kê kết quả, xuất dữ liệu JSON.
- Lưu tiến độ bằng localStorage của trình duyệt.

## Giới hạn cần biết

Đây là bản frontend tĩnh. GitHub Pages không chạy backend hoặc giữ bí mật API key.
Chức năng AI thực sự (đọc PDF/DOCX/PPTX, phân tích tài liệu, sinh câu hỏi theo nguồn,
đồng bộ tài khoản) cần một backend riêng. Không đặt API key trong `index.html` hoặc
repository công khai.
