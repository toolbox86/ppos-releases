# PPOS v2.52 — Hóa đơn điện tử (GTGT) qua SePay, mã PIN 4/6 số, hộp thoại khi bấm X, đặt lại PIN từ xa

Phát hành: 03/12/2026 · Đợt 173 + 174 + 175 + 176/177

## Có gì mới

- **Hóa đơn điện tử từ máy tính tiền qua SePay (Đợt 176/177, gói Pro trở lên):** cổng trọn bộ tính năng đã chạy ở bản PPOS-FnB sang bản bán lẻ. Thiết lập một lần ở Cài đặt → Bản quyền & Cập nhật: dán client_id + client_secret của SePay, bấm Kiểm tra kết nối — phần mềm tự dò nhà cung cấp phát hành (Mắt Bão), mẫu hóa đơn, ký hiệu và hạn ngạch còn lại. Mặc định **tự động xuất ngay sau khi thu tiền**; trạng thái hiện trên thanh hoàn tất và trong chi tiết hóa đơn (Xem PDF · Tải XML · In HĐĐT · Lập hóa đơn thay thế). Hủy đơn đã xuất → tự lập hóa đơn **điều chỉnh giảm** toàn bộ. Mục riêng **Đơn hàng → Hóa đơn điện tử**: lọc theo ngày/trạng thái, tìm kiếm, tải XML hàng loạt (zip), xuất Excel đối soát. Hai cách xuất: **Hóa đơn bán hàng** (mặc định cho hộ kinh doanh) và **Hóa đơn GTGT** (mỗi mặt hàng khai thuế suất trong form hàng hóa hoặc cột Excel riêng; giá được quy đổi chưa thuế từng dòng). Mất mạng lúc bán không sao: hóa đơn xếp hàng bền ở máy quầy, có mạng là tự xuất; cơ chế 3 lớp chống xuất trùng một đơn hai hóa đơn. Gói Free: mục Thuế có thẻ nhắc khi doanh thu năm tiến gần ngưỡng 800 triệu / 1 tỷ đồng — chỉ nhắc, không chặn bán.
- **Mã PIN 4 hoặc 6 số tùy chọn (Đợt 173):** mọi chỗ đặt/đổi PIN có ô chọn độ dài 4 hay 6 số; ô nhập khóa đúng số ký tự đã chọn; màn hình khóa vẽ đúng số ô của từng người. Tài khoản cũ chưa có thông tin độ dài thì phần mềm tự dò như trước và tự ghi nhớ sau lần đăng nhập đúng đầu tiên (PIN 5 số cũ vẫn dùng được).
- **Bấm nút X hỏi rõ ràng + một tiến trình duy nhất (Đợt 174):** bấm X hiện hộp thoại 3 lựa chọn — **Thu nhỏ xuống khay** (mặc định; kèm bong bóng thông báo phần mềm đang chạy ngầm để điện thoại bán chung kho), **Tắt hẳn PPOS**, **Quay lại**. Mở lại PPOS khi đang chạy ngầm: cửa sổ đang chạy tự bật lên kèm thông báo. Khi cài bản mới đè lên bản đang chạy ngầm, bản cũ tự tắt hẳn để nhường chỗ — không còn hai máy chủ chạy ngầm giành nhau.
- **Đặt lại mã PIN mở app từ xa + quản lý khách hàng chặt hơn (Đợt 175, phía hệ thống bản quyền):** quản trị viên phát lệnh đặt lại PIN từ xa cho khách quên PIN — máy quầy của khách tự sinh mã PIN tạm 6 số hiện ngay trên màn hình khóa của khách; khách đăng nhập bằng PIN tạm và bị bắt đặt PIN mới ngay. Máy chủ không lưu bất kỳ mã PIN nào của khách. Khách đăng ký dùng thử lâu không dùng: quản trị viên xóa hẳn (khi chưa có mã/đơn) hoặc vô hiệu hóa (khôi phục được).

## Kiểm thử (bên dev)

- Đợt 173: impl-dot173 **21/21** (đặt PIN 6 số ở mọi điểm, khóa đúng độ dài, tự dò tài khoản cũ, PIN 5 số cũ).
- Đợt 174: impl-dot174 **23/23** (logic nhường chỗ khi cập nhật, khóa một tiến trình, hộp thoại — phần cửa sổ thật nghiệm thu trên máy Windows khi phát hành).
- Đợt 175: test-dot175-api **23/23** · test-dot175 (giao diện quản trị) **17/17** · impl-dot175 (phía app) **18/18**.
- Đợt 176 (hub hóa đơn điện tử): impl-dot176a–f **75/75**. Đợt 177 (app): impl-dot177 **23/23** (kết nối, tự xuất sau bán, xuất tay, thay thế, điều chỉnh, Kho hóa đơn, mẫu GTGT, cổng gói).
- **Kiểm chứng SePay Sandbox thật (03/12/2026):** kết nối + dò tài khoản (Mắt Bão, hạn ngạch 999, mẫu 2/C26TSE) · tự xuất mẫu bán hàng (hóa đơn 99622) · tải PDF/XML đúng số · điều chỉnh giảm (99623) · mẫu GTGT 1/C26TSE xuất thật (359318) · thay thế (99624 → 99625). Đều qua hub + app bản bán lẻ.
- Hồi quy sau khi gộp: impl-dot173 21/21 · impl-dot175 18/18 · impl-dot152 21/21 · impl-dot154 12/12 · impl-dot161 19/19 · audit-sec-fp 24/24 · audit-sec-hub 21/21.
- File cài đặt: PPOS.exe 72.494.763 byte, sha256 `916ad10b7a78cceb510b42d2bf8c252af46b5f37a0d723eea2b77c728734acc7`; verify_asar: mọi file trong gói khớp md5 với nguồn, đủ marker tính năng mới (pinLen, einv, shell-guard, requestSingleInstanceLock).

## Ghi chú kỹ thuật (cho đội QA)

- Đợt 173 (app/index.html): trường `pinLen` trên bản ghi người dùng; `pinError` chỉ nhận 4/6 cho PIN mới; các điểm đặt PIN thêm ô chọn độ dài; tương thích ngược bằng tự dò + tự ghi sau lần đăng nhập đúng đầu tiên.
- Đợt 174 (main.js ×2 bản + file mới `shell-guard.js`, đã thêm vào `build.files` của cả 2 package.json): `requestSingleInstanceLock`; sự kiện `second-instance` đưa cửa sổ đang chạy lên; cơ chế nhường chỗ bằng file `replace-request.json` (bản mới hơn ghi yêu cầu, bản cũ poll 1 giây tự thoát; yêu cầu quá 60 giây bị coi là rác); hộp thoại đóng bằng `dialog.showMessageBox` 3 nút; bong bóng khay hiện mỗi lần thu nhỏ.
- Đợt 175: bảng mới `pin_reset_requests` + cột `customers.disabled_at` (Supabase ppos-license); checkin.js giao/nhận lệnh đặt lại PIN qua lượt đối chiếu sẵn có; app tự sinh PIN tạm tại máy (hàm `applyPinReset175`), cờ `forcePinChange175` bắt đặt PIN mới sau khi vào bằng PIN tạm; login bị chặn với tài khoản đã vô hiệu hóa (403 `account_disabled`).
- Đợt 176 (server.js ×3 bản, md5 `2339bb1ab5022eaffc6222661adc36c9`): module hóa đơn điện tử — cấu hình trong hub-config.json (bí mật không trả ra API), hàng đợi bền `einv-jobs.json`, endpoint `/api/einv/config|check|status` (chỉ máy quầy) và `/api/einv/pub|jobs|jobs/retry|download|download-zip` (máy đã ghép nối); mã tham chiếu `PPOS` + số hóa đơn, thay thế hậu tố `-TTn`, điều chỉnh `-DCn`.
- Đợt 177 (app/index.html): `LIC_FEATURES.einvoice` cổng `pro`; view `einvault`; trường `vatRate` cho hàng hóa (form + nhập/xuất Excel cột "Thuế suất GTGT"); bill giấy và mẫu in có thêm dòng/token số hóa đơn điện tử.
- **Phát hành:** gói cập nhật web (OTA) của v2.52 đặt `minShellVersion = 2.52` — máy đang ở vỏ cũ hơn sẽ nhận hướng dẫn tải file cài đặt đầy đủ, vì Đợt 174 nằm ở phần vỏ. Đây là chủ đích, không phải lỗi.
