# PPOS v2.54 — Ghi chú phát hành nội bộ (chi tiết cho QA)

Phát hành: 09/12/2026 · Phạm vi: Đợt 181 (đồng ý bảo vệ dữ liệu cá nhân — Luật 91/2025 + NĐ 356/2025). PO duyệt kế hoạch + Phương án A ngày 09/12/2026 và ra lệnh phát hành cùng ngày.

## Nội dung thay đổi

### App bán lẻ (v2.54) + app FnB (v1.0.9, phát hành song song)
- Form đăng ký tài khoản (cổng cài mới + form trong Cài đặt → Bản quyền) thêm 3 ô đồng ý KHÔNG tích sẵn: (1) xử lý dữ liệu đăng ký để cung cấp dịch vụ — bắt buộc, kèm liên kết Chính sách bảo mật + Điều khoản; (2) lưu trữ dữ liệu tài khoản tại Nhật Bản (Supabase) — bắt buộc; (3) nhận thông báo cập nhật — tùy chọn. Chưa tích đủ 2 ô bắt buộc thì form chặn tại chỗ, không gửi yêu cầu.
- Khách cũ chưa có đồng ý: máy chủ trả cờ `consentNeeded` qua lượt đối chiếu; app hiện hộp thoại xin đồng ý MỘT LẦN sau khi mở khóa (nút "Để sau" hoãn sang lần mở sau; đồng ý xong thì không hiện nữa).
- Hằng phiên bản chính sách trong app: `LIC_POLICY_VERSION="2026-12-09"`.

### Máy chủ bản quyền (dashboard)
- Bảng `consents` mới trên Supabase (RLS bật, không policy): customer_id, purpose (service/crossborder/updates), agreed, policy_version, product, app_version, source (register/reask), created_at.
- `app-register`: có consents hợp lệ -> ghi 3 dòng vết; app bản cũ không gửi consents -> vẫn đăng ký bình thường (chủ đích không chặn bản cài đang bán), khách được xin lại qua consentNeeded.
- Endpoint mới `app-consent` (qua dot104, xác thực token thiết bị): ghi đồng ý lại, thiếu 2 mục bắt buộc -> 400.
- `checkin`: khách có token mà chưa có đồng ý service -> trả `consentNeeded:true` + policyVersion.
- `customer-detail` + giao diện dashboard: mục "Đồng ý dữ liệu cá nhân" trong chi tiết khách (chỉ xem).

### Landing + chính sách
- Chính sách bảo mật (bán lẻ + FnB): bổ sung mốc xử lý yêu cầu theo Điều 5 NĐ 356 (xác nhận 02 ngày làm việc; xem/sửa/cung cấp 10 ngày; rút đồng ý/hạn chế/phản đối 15 ngày; xóa 20 ngày), báo sự cố A05 trong 72 giờ, đầu mối BVDLCN.
- Landing bán lẻ: toàn bộ dòng hiển thị phiên bản -> v2.54; link tải exe trỏ release v2.54.

## Kiểm thử
- Dashboard: test-dot181 17/17; hồi quy 19 suite exit 0 (136: 36 · 162 · 163 · 164 · 165 · 166 · 167: 30 · 168: 6 · 169: 28 · 170: 12 · 171: 11 · 172-api: 11 · 164-api: 16 · 165-api · 166-api · 175-api · 180: 13 · F1: 17).
- App: impl-dot181 11/11; hồi quy impl-dot135 20/20 (cập nhật 2 ca tích thêm ô đồng ý), impl-dot175-app 18/18. FnB: smoke nạp sạch, 0 lỗi trang.

## Phát hành
- Exe v2.54 + OTA (minShellVersion 2.53 — vỏ không đổi so với 2.53) + GitHub Release v2.54 + landing + app_config.latest_app_version='2.54'.
- FnB: OTA v1.0.9 (minShell 1.0.0) trên repo ppos-fnb-releases.
