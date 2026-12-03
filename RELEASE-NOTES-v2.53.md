# PPOS v2.53 — Ghi chú phát hành chi tiết (bản cho đội kiểm thử)

Phát hành: 03/12/2026. Gồm Đợt 178 + Đợt 179 (phát sinh từ dùng thật v2.52 trên máy quầy).

## Đợt 178 — Thiết lập Hóa đơn điện tử thành TAB RIÊNG trong Cài đặt
- Thanh tab Cài đặt thêm mục "📄 Hóa đơn điện tử" ngay sau "Bản quyền & Cập nhật"; thẻ thiết lập HĐĐT (trước nằm cuối tab Bản quyền) chuyển hẳn sang tab riêng. Mọi trạng thái giữ nguyên: chỉ máy quầy thiết lập được, gói Free thấy thông báo thuộc gói Pro, form dán client_id/secret + nút Lưu & kiểm tra kết nối như cũ.
- Trang Hướng dẫn trên web đã sửa đường dẫn thành "Cài đặt → Hóa đơn điện tử".
- Kiểm thử: impl-dot178 5/5; impl-dot177 (HĐĐT phía app) cập nhật điều hướng, vẫn 23/23.

## Đợt 179 — Hộp thoại Đóng PPOS bằng giao diện PPOS
- Bấm X: vỏ gọi hộp thoại do app tự vẽ (đồng bộ design system): "Đóng PPOS?" — Thu nhỏ xuống khay (nút chính) / Tắt hẳn PPOS (nút đỏ) / Quay lại.
- Chọn Thu nhỏ: hiện tiếp hộp thoại thứ hai hướng dẫn mở lại từ biểu tượng PPOS ở khay hệ thống; bấm "Đã hiểu, thu nhỏ ngay" mới thu nhỏ thật.
- Quyết định của khách đi qua hub nội bộ (POST /api/shell/close-decision, chỉ máy quầy gọi được) — vỏ đọc quyết định rồi mới ẩn/tắt.
- Mở thêm một bản PPOS khi đang chạy ngầm: cửa sổ đang chạy bật lên + thông báo nhỏ trong app "đang chạy sẵn" (bỏ bong bóng Windows).
- Dự phòng: app chưa sẵn sàng thì vỏ dùng hộp thoại Windows như bản 2.52.
- Kiểm thử: impl-dot179 12/12 (gồm ca token lạ gọi endpoint bị chặn 403); hồi quy Đợt 174 (khóa một tiến trình/nhường chỗ) 23/23.

## Hồi quy toàn bộ trước phát hành
impl-dot160 20/20 · 173 21/21 · 174 23/23 · 175 18/18 · 176a–f 75/75 · 177 23/23 · 178 5/5 · 179 12/12 · 152 21/21 · 154 12/12 · 161 19/19 · audit-sec-fp 24/24 · audit-sec-hub 21/21 — tổng 283 ca đạt.

## Ghi chú kỹ thuật
- OTA bản này đặt minShellVersion = 2.53 (Đợt 179 nằm ở vỏ) — máy ở vỏ cũ nhận hướng dẫn tải file cài đặt đầy đủ, đúng thiết kế.
- sha256 PPOS.exe: 754253f04c483c5dceeee0677435710a675a6a79125c6085951bff623f0d9b66
