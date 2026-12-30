# TNTT Thượng Thụy — bản thử nghiệm giao diện

Đây là prototype frontend chạy trực tiếp trên trình duyệt, ưu tiên điện thoại.

## Chạy thử
- Giải nén thư mục.
- Mở `index.html` bằng trình duyệt. Để thử PWA/offline ổn định, chạy qua một static server (ví dụ VS Code Live Server).
- Chọn vai trò ở góc phải: Quản trị viên / Giáo lý viên / Phụ huynh.
- Dữ liệu demo được lưu trong `localStorage` của trình duyệt.

## Đã có trong prototype
- Giao diện tông đỏ rượu vang, vàng kim, trắng kem.
- Chuyển vai trò demo và chuyển ngôn ngữ Việt/Anh.
- Dashboard theo vai trò.
- Danh sách 10 lớp giáo lý.
- Tìm kiếm học viên theo họ tên, tên Thánh, lớp, giáo xứ/giáo họ.
- Màn hình điểm danh với 4 trạng thái; chưa chọn mặc định; tự lưu khi bấm.
- Ghi chú buổi học.
- Màn hình duyệt yêu cầu thay đổi hồ sơ (so sánh cũ/mới).
- Trang phụ huynh minh họa.
- Báo cáo CSV mở được bằng Excel và chức năng in/lưu PDF của trình duyệt.
- PWA service worker cơ bản.

## Chưa phải hệ thống dùng thật
Prototype này **không có backend, đăng nhập thật, phân quyền bảo mật, đồng bộ đa thiết bị, dữ liệu nhiều người dùng, quy trình duyệt thật, hay đồng bộ offline lên máy chủ**. Không nhập dữ liệu thật của thiếu nhi vào bản demo này.

## Bước phát triển tiếp theo
1. Gắn logo chính thức của Xứ đoàn (cần file logo gốc).
2. Dựng backend Supabase: Auth, PostgreSQL, Row Level Security.
3. Tạo schema năm học, lớp, học viên, phân công GLV, phụ huynh-liên kết, buổi học, điểm danh, yêu cầu cập nhật và audit log.
4. Hoàn thiện form thêm/sửa học viên, phân lớp, tạo năm học, khóa năm học và nhập/xuất Excel.
5. Kiểm thử phân quyền kỹ lưỡng trước khi đưa dữ liệu trẻ em lên hệ thống.

## Bản cập nhật giao diện điểm danh GLV (v4)
- Chọn lớp và ngày học; ngày được chọn phải là Chủ nhật.
- Thống kê nhanh số Có mặt, Đi muộn, Vắng có phép, Vắng không phép và Chưa chọn.
- Tìm học viên theo họ tên, tên Thánh hoặc giáo họ.
- Bốn nút trạng thái lớn, lưu tự động trên trình duyệt.
- Có ghi chú/lý do riêng cho từng học viên và ghi chú chung buổi học.
- Dữ liệu vẫn chỉ lưu cục bộ trên thiết bị; chưa có tài khoản thật hoặc đồng bộ máy chủ giữa nhiều GLV.
