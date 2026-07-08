# Use Cases

## UC01: Xem dashboard điểm danh

### Actor

Giảng viên

### Goal

Giảng viên muốn xem nhanh tình hình điểm danh của lớp.

### Main Flow

1. Giảng viên mở ứng dụng.
2. Hệ thống hiển thị dashboard.
3. Giảng viên thấy tổng số sinh viên.
4. Giảng viên thấy số sinh viên Có mặt, Vắng, Đi muộn.
5. Hệ thống hiển thị tỷ lệ chuyên cần.

### Alternative Flow

Nếu chưa có sinh viên, dashboard hiển thị tất cả chỉ số là 0.

### Related Acceptance Criteria

Xem mục "Dashboard" trong acceptance-criteria.md.

---

## UC02: Thêm sinh viên

### Actor

Giảng viên

### Goal

Giảng viên muốn thêm sinh viên vào danh sách lớp.

### Main Flow

1. Giảng viên bấm nút "Thêm sinh viên".
2. Hệ thống hiển thị form.
3. Giảng viên nhập họ tên, mã sinh viên và lớp.
4. Giảng viên bấm "Lưu".
5. Hệ thống thêm sinh viên vào bảng.
6. Dashboard cập nhật tổng số sinh viên.

### Error Flow

- Nếu thiếu họ tên, hệ thống hiển thị lỗi.
- Nếu thiếu mã sinh viên, hệ thống hiển thị lỗi.

### Related Acceptance Criteria

Xem mục "Add Student" trong acceptance-criteria.md.

---

## UC03: Cập nhật trạng thái điểm danh

### Actor

Giảng viên

### Goal

Giảng viên muốn đánh dấu trạng thái điểm danh cho từng sinh viên.

### Main Flow

1. Giảng viên xem danh sách sinh viên.
2. Giảng viên chọn trạng thái: Có mặt, Vắng hoặc Đi muộn.
3. Hệ thống cập nhật trạng thái sinh viên.
4. Dashboard cập nhật số liệu tương ứng.
5. Dữ liệu được lưu vào localStorage.

### Alternative Flow

Không có.

### Related Acceptance Criteria

Xem mục "Student List" và "Persistence" trong acceptance-criteria.md.
