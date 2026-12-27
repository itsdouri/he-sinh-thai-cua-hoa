# Nhật ký cập nhật

## Bản nâng cấp an toàn dữ liệu – 27/12/2026

- Giữ nguyên cấu trúc dữ liệu chính và khóa `localStorage` hiện tại; không ép chuyển đổi dữ liệu.
- Bổ sung cơ chế lưu bản gốc của danh sách điểm khôi phục khi JSON bị lỗi, thay vì âm thầm coi danh sách đó là rỗng.
- Hiển thị cảnh báo rõ ràng trong cửa sổ Điểm khôi phục nếu phát hiện danh sách điểm khôi phục bị lỗi.
- Tự cập nhật ngày hiện tại khi người dùng quay lại tab sau nửa đêm; các ngày đang được người dùng chọn thủ công không bị tự ý đổi.
- Giữ nguyên giao diện và các chức năng sẵn có như tìm kiếm, xuất/nhập sao lưu, học tập, gia sư, thu chi và lịch trình.
