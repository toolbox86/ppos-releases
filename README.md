# PPOS — Phần mềm bán hàng offline


**Bán hàng không cần internet.** PPOS chạy ngay trên máy tính của quán: máy quầy làm máy chủ trong quán, điện thoại của nhân viên bán chung một kho qua mạng Wi-Fi nội bộ — mất mạng vẫn bán bình thường, dữ liệu luôn nằm trên máy của quán.


![Phiên bản](https://img.shields.io/badge/phiên_bản-v2.53-blue) ![Windows](https://img.shields.io/badge/Windows-10%2F11-blue) ![Gói Free](https://img.shields.io/badge/Free-miễn_phí_vĩnh_viễn-green)


## ⬇️ Tải về


- **Tải bản cài đặt mới nhất:** vào mục **[Releases](https://github.com/toolbox86/ppos-releases/releases)** của kho này và tải file `PPOS.exe`.
- **Trang giới thiệu & bảng giá:** [pposoffline.com](https://pposoffline.com)


## 🆕 Có gì mới trong bản v2.53


- **Mục Hóa đơn điện tử thành trang riêng trong Cài đặt** — nằm ngay dưới mục Bản quyền & Cập nhật, mở ra là thấy chỗ dán mã kết nối SePay, không phải kéo xuống cuối trang như trước.
- **Hộp thoại đóng phần mềm vẽ theo giao diện PPOS** — bấm nút X, phần mềm hỏi rõ **Tắt hẳn** hay **Thu nhỏ xuống khay** ngay trong cửa sổ PPOS; chọn thu nhỏ thì có thêm hướng dẫn cách mở lại từ khay hệ thống. Mở lại PPOS khi đang chạy ngầm, cửa sổ đang chạy tự bật lên kèm thông báo nhỏ cho biết.
- **Cách lên 2.53:** bản này cần **tải file cài đặt `PPOS.exe` mới** và chạy đè lên bản cũ (thay đổi nằm cả ở phần vỏ phần mềm). **Dữ liệu bán hàng giữ nguyên tuyệt đối.**

Xem chi tiết: [Release v2.53](https://github.com/toolbox86/ppos-releases/releases/tag/v2.53)


## 🆕 Có gì mới trong bản v2.52


- **Xuất hóa đơn điện tử ngay trong PPOS (gói Pro trở lên)** — kết nối SePay một lần trong mục Cài đặt, bán xong hóa đơn tự xuất. Xem, tải PDF/XML, in lại, lập hóa đơn thay thế và điều chỉnh ngay tại **Đơn hàng → Hóa đơn điện tử**. Có cả mẫu hóa đơn bán hàng và mẫu GTGT; mất mạng lúc bán thì hóa đơn xếp hàng ở máy quầy, có mạng là tự xuất.
- **Mã PIN tùy chọn 4 hoặc 6 số** — khi đặt PIN, quán tự chọn độ dài; màn hình đăng nhập tự hiện đúng số ô đã đặt. Tài khoản cũ phần mềm tự nhận diện như trước.
- **Bấm nút X nay hỏi rõ ràng** — chọn **Thu nhỏ xuống khay** (phần mềm chạy ngầm để điện thoại vẫn bán chung kho) hoặc **Tắt hẳn**. Mở lại PPOS trong lúc đang chạy ngầm, phần mềm tự đưa cửa sổ đang chạy lên — không còn cảnh "tắt rồi mà vẫn chạy" không ai biết.
- **Quên mã PIN có hỗ trợ đặt lại từ xa** — liên hệ hỗ trợ để nhận mã PIN tạm ngay trên màn hình khóa, đăng nhập rồi tự đặt PIN mới.
- **Cách lên 2.52:** bản này cần **tải file cài đặt `PPOS.exe` mới** và chạy đè lên bản cũ (thay đổi nằm cả ở phần vỏ phần mềm). **Dữ liệu bán hàng giữ nguyên tuyệt đối.**

Xem chi tiết: [Release v2.52](https://github.com/toolbox86/ppos-releases/releases/tag/v2.52)


## 🆕 Có gì mới trong bản v2.51


- **Tăng cường bảo mật theo vòng kiểm thử độc lập** — máy quầy tự kiểm tra chứng từ tiền khi nhận dữ liệu từ điện thoại, dữ liệu sai lệch bị chặn trước khi vào sổ.
- **Cài chứng chỉ cho điện thoại an toàn hơn** — trang cài đặt hiện mã kiểm chứng để đối chiếu với màn hình máy quầy trước khi cài, tránh cài nhầm chứng chỉ lạ.
- **Khóa bảo mật của máy quầy tách riêng khỏi dữ liệu bán hàng** — thư mục dữ liệu của quán không còn chứa khóa riêng của máy chủ.
- **Phiên đăng nhập chặt chẽ hơn** — mở phần mềm là nhập PIN, phiên đăng nhập cũ không tự khôi phục.
- **Khôi phục sao lưu rõ ràng về bản quyền** — có cảnh báo riêng và lựa chọn giữ bản quyền hiện tại của máy khi khôi phục dữ liệu.
- **Cách lên 2.51:** máy đang dùng bản 2.26 trở lên sẽ thấy thông báo có phiên bản mới **ngay trong phần mềm** — bấm **Cập nhật ngay** là xong, không phải tải lại file cài đặt. Khách mới tải file `PPOS.exe` của bản này. **Dữ liệu bán hàng giữ nguyên tuyệt đối.** Sau khi cập nhật, mở lại phần mềm máy sẽ hỏi mã PIN một lần — đó là thay đổi bảo mật có chủ đích.

Xem chi tiết: [Release v2.51](https://github.com/toolbox86/ppos-releases/releases/tag/v2.51)


## 🆕 Có gì mới trong bản v2.50


- **Thông báo doanh thu 01/TKN-CNKD dựng lại sát mẫu giấy chính thức** (Thông tư 89/2026/TT-BTC) — đủ 7 phần của mẫu, bảng bù trừ và khối ký đúng như bản giấy nộp cơ quan thuế.
- **Gập gọn hai danh sách dài** — "Lịch sử cập nhật" và "Nhật ký hoạt động" của nhân viên chỉ hiện 3 dòng mới nhất, bấm **Xem thêm** mới mở ra — màn hình gọn hẳn.
- **Sao lưu tự động giữ đúng số bản đã đặt** và thêm nút **Mở thư mục chứa bản sao lưu** ngay trong phần mềm.

Xem chi tiết: [Release v2.50](https://github.com/toolbox86/ppos-releases/releases/tag/v2.50)


## 🆕 Có gì mới trong bản v2.49


- **Thông báo doanh thu năm đúng mẫu mới** — biểu mẫu 01/TKN-CNKD theo Thông tư 89/2026/TT-BTC: hộ có doanh thu năm từ 1 tỷ đồng trở xuống chỉ thông báo doanh thu theo đúng quy định, xem trước / Excel / PDF cùng một mẫu chuẩn.

Xem chi tiết: [Release v2.49](https://github.com/toolbox86/ppos-releases/releases/tag/v2.49)


## 🆕 Có gì mới trong bản v2.48


- **Tìm kiếm thông minh như KiotViet** — gõ tách từng từ, không dấu, không cần đúng thứ tự vẫn tìm ra hàng và khách (ví dụ "smarta vani 110" ra ngay "Sữa Smarta Grow Vani 110ml"). Áp dụng ở mọi ô tìm trong phần mềm.
- **Gộp dữ liệu chờ đồng bộ chỉ 1 chạm** — quản lý xử lý ngay trên máy đang cầm: Cài đặt → Sao lưu dữ liệu → **Gộp ngay vào sổ**, khỏi chuyển file qua máy khác.

Xem chi tiết: [Release v2.48](https://github.com/toolbox86/ppos-releases/releases/tag/v2.48)


## 🆕 Có gì mới trong bản v2.47


- **Bán trên điện thoại kể cả khi mất liên lạc** — mất Wi-Fi hoặc máy quầy chưa mở, điện thoại vẫn chốt đơn bình thường ngay tại máy, kèm cảnh báo rõ ràng và tự gửi lên quầy ngay khi có liên lạc lại. Đơn không còn "bán mà không có đơn".
- **Máy quầy tự gộp đơn của điện thoại vào sổ chung** — khi hai máy lệch nhịp, đơn bán từ điện thoại được nhận thẳng vào sổ: doanh thu và tồn kho khớp ngay, trùng số hóa đơn thì máy quầy tự cấp số mới, không cần ai gộp tay.
- **Quản lý xử lý dữ liệu chờ gộp ngay trên điện thoại** — mục Cài đặt nay mở cho tài khoản quản lý trên điện thoại, kèm huy hiệu bền cho biết đang có bản lưu chờ gộp.
- **Cách lên 2.47:** máy đang dùng bản 2.26 trở lên sẽ thấy thông báo có phiên bản mới **ngay trong phần mềm** — bấm **Cập nhật ngay** là xong, không phải tải lại file cài đặt. Khách mới tải file `PPOS.exe` của bản này. **Dữ liệu bán hàng giữ nguyên tuyệt đối.**

Xem chi tiết: [Release v2.47](https://github.com/toolbox86/ppos-releases/releases/tag/v2.47)


## 🆕 Có gì mới trong bản v2.46


- **Đồng bộ điện thoại hết kẹt vì lệch sổ nhật ký** — máy quầy tự hòa sổ nhật ký khi lệch với điện thoại, đơn bán không còn kẹt lại không lên được quầy.
- **Đơn chưa kịp đồng bộ được giữ an toàn** — khi điện thoại nạp lại dữ liệu từ máy quầy, đơn chưa gửi được cất vào bản lưu dự phòng để gộp lại sau, thay vì biến mất.

Xem chi tiết: [Release v2.46](https://github.com/toolbox86/ppos-releases/releases/tag/v2.46)


## 🆕 Có gì mới trong bản v2.45


- **Đơn ghi nợ hiện đúng nhãn "Ghi nợ" / "Còn nợ ..."** — ở danh sách hóa đơn trên cả máy tính và điện thoại, trong chi tiết đơn và lịch sử mua hàng của khách. Trước đây đơn ghi nợ vẫn hiện "Đã thu tiền" gây khó hiểu; công nợ tổng vẫn luôn tính đúng.
- **Nút thanh toán đổi chữ theo cách trả** — chọn Ghi nợ thì nút thành **BÁN NỢ**, trả một phần là **THU TIỀN + BÁN NỢ**, trả đủ là **THU TIỀN**: nhìn nút là biết đơn này ghi nợ hay thu tiền.
- **Đồng bộ điện thoại – máy quầy chắc chắn hơn** — nếu điện thoại chưa gửi được dữ liệu về máy quầy (mất Wi-Fi, máy quầy bận...), máy hiện thanh cảnh báo rõ ràng kèm nút **Gửi lại ngay** và tự thử gửi lại mỗi ~20 giây cho tới khi thành công, không còn cảnh đơn kẹt ở điện thoại mà không ai biết.
- **Cách lên 2.45:** máy đang dùng bản 2.26 trở lên sẽ thấy thông báo có phiên bản mới **ngay trong phần mềm** — bấm **Cập nhật ngay** là xong, không phải tải lại file cài đặt. Khách mới tải file `PPOS.exe` của bản này. **Dữ liệu bán hàng giữ nguyên tuyệt đối.**

Xem chi tiết: [Release v2.45](https://github.com/toolbox86/ppos-releases/releases/tag/v2.45)


## 🆕 Có gì mới trong bản v2.44


- **Số hóa đơn tự nối tiếp dãy số của phần mềm cũ** — khi nạp dữ liệu bán hàng từ phần mềm trước (KiotViet, VietSalePro...), PPOS tự nhận biết hóa đơn mới nhất đang có trong sổ và xuất đơn mới với số kế tiếp liền dãy, đủ 6 chữ số (ví dụ đang có HD020080 thì đơn mới là HD020081) — không trùng số, không nhảy số, chủ quán không cần chỉnh tay gì cả.
- **Danh sách hóa đơn đã bán hiện đơn mới nhất lên trên đầu** — vừa bán xong mở ra là thấy ngay, khỏi cuộn xuống cuối tìm.
- **Cách lên 2.44:** máy đang dùng bản 2.26 trở lên sẽ thấy thông báo có phiên bản mới **ngay trong phần mềm** — bấm **Cập nhật ngay** là xong, không phải tải lại file cài đặt. Khách mới tải file `PPOS.exe` của bản này. **Dữ liệu bán hàng giữ nguyên tuyệt đối.**

Xem chi tiết: [Release v2.44](https://github.com/toolbox86/ppos-releases/releases/tag/v2.44)


## 🆕 Có gì mới trong bản v2.43


- **Tờ khai và sổ sách thuế ra đúng mẫu nhà nước** — tờ khai 01/CNKD trình bày đúng mẫu giấy như trong HTKK (đủ thông tin quán, kê khai theo nhóm ngành, các khoản giảm thuế, số tiền thực nộp); sổ kế toán Thông tư 152/2025 dựng lại đúng biểu mẫu gốc (đủ khối "Mẫu số", đúng từng cột, dòng tổng, phần ký) ở cả màn hình, Excel và bản in.
- **File XML 01/CNKD chốt theo HTKK hiện hành** — viết lại theo đúng một file XML thật do HTKK 5.5.4 kết xuất (mã tờ khai 473), nạp vào HTKK / Thuế điện tử để kiểm tra, ký và nộp.
- **Mới: nút "Tải PDF"** cho tờ khai và mọi sổ kế toán — file PDF mở máy nào cũng giống hệt nhau, in ra giấy đúng khổ A4 (sổ hàng hóa S2d tự sang khổ ngang), tiện gửi cho kế toán hoặc lưu hồ sơ.
- **Sửa lỗi xuất Excel trong toàn app** — hết hiện số kiểu 5.25E+08 và cắt chữ ở mọi báo cáo; cột nay tự giãn, số có dấu phân cách rõ ràng. Kèm vá một lỗi in ấn cũ khiến bản in lọt thêm một trang trắng.
- **Cách lên 2.43:** máy đang dùng bản 2.26 trở lên sẽ thấy thông báo có phiên bản mới **ngay trong phần mềm** — bấm **Cập nhật ngay** là xong, không phải tải lại file cài đặt. Khách mới tải file `PPOS.exe` của bản này. **Dữ liệu bán hàng giữ nguyên tuyệt đối.**

Xem chi tiết: [Release v2.43](https://github.com/toolbox86/ppos-releases/releases/tag/v2.43)


## 🆕 Có gì mới trong bản v2.42


- **Thuế & Kế toán: tự lập sổ sách và tờ khai thuế** — menu "Tiền & Thuế" → Thuế & Kế toán: Tổng quan thuế tạm tính cả năm, Sổ kế toán theo Thông tư 152/2025/TT-BTC (S1a, S2a–S2e, sổ theo dõi nộp thuế) tải được Excel và in được, Tờ khai thuế tự lập 01/CNKD (Thông tư 50/2026/TT-BTC) kèm phụ lục giảm thuế GTGT và giảm 30% TNCN, thông báo doanh thu, quyết toán TNCN năm và bảng kê tài khoản. Phân loại thuế theo nhóm hàng (6 nhóm ngành), sổ và tờ khai tự tách theo từng nhóm.
- **Gói Business:** xuất file XML 01/CNKD (bản thử nghiệm), nhắc hạn nộp tờ khai, ghi nhận đã nộp và khóa kỳ. Sổ kế toán + tờ khai (xem trước, Excel, in) ở gói Pro trở lên.
- **Vá lỗi vân tay máy:** máy mới đôi khi không gửi được vân tay máy về máy chủ bản quyền trong ngày đầu — đã vá, vân tay tới muộn hoặc thay đổi do thay phần cứng sẽ tự gửi bổ sung ngay.
- **Cách lên 2.42:** máy đang dùng bản 2.26 trở lên sẽ thấy thông báo có phiên bản mới **ngay trong phần mềm** — bấm **Cập nhật ngay** là xong, không phải tải lại file cài đặt. Khách mới tải file `PPOS.exe` của bản này. **Dữ liệu bán hàng giữ nguyên tuyệt đối.**

Xem chi tiết: [Release v2.42](https://github.com/toolbox86/ppos-releases/releases/tag/v2.42)


## 🆕 Có gì mới trong bản v2.41


- **Cài mới là đăng ký tài khoản PPOS ngay trong phần mềm** — khách mới mở PPOS lần đầu sẽ đăng ký tài khoản miễn phí (khoảng 1 phút, cần internet cho bước này), đăng nhập lại rồi đặt mã PIN mới vào bán hàng. Tài khoản giúp quán nhận mã nâng cấp đúng máy, được hỗ trợ tận nơi và chuyển máy dễ dàng về sau. **Quán đang dùng PPOS rồi cập nhật lên vẫn vào thẳng bằng mã PIN như cũ — không phải đăng ký lại**, dữ liệu giữ nguyên.
- **Cách lên 2.41:** máy đang dùng bản 2.26 trở lên sẽ thấy thông báo có phiên bản mới **ngay trong phần mềm** — bấm **Cập nhật ngay** là xong, không phải tải lại file cài đặt. Khách mới tải file `PPOS.exe` của bản này. **Dữ liệu bán hàng giữ nguyên tuyệt đối.**


## 📚 Tính năng theo từng bản cập nhật

Mỗi bản cập nhật của PPOS đều được ghi lại tại đây — bấm vào từng bản để xem đúng những tính năng và thay đổi của bản đó:

- **v2.53** — Tab Hóa đơn điện tử riêng trong Cài đặt, hộp thoại đóng phần mềm theo giao diện PPOS · [Ghi chú chi tiết](RELEASE-NOTES-v2.53.md)
- **v2.52** — Hóa đơn điện tử (GTGT) qua SePay, mã PIN 4/6 số, hộp thoại khi bấm X, đặt lại PIN từ xa · [Ghi chú chi tiết](RELEASE-NOTES-v2.52.md)
- **v2.51** — Vá bảo mật theo vòng kiểm thử độc lập (Đợt 160 + 161) · [Ghi chú chi tiết](RELEASE-NOTES-v2.51.md)
- **v2.50** — Gọn hai danh sách dài, TKN-CNKD sát mẫu giấy, sao lưu tự động giữ đúng số, nút mở thư mục sao lưu · [Ghi chú chi tiết](RELEASE-NOTES-v2.50.md)
- **v2.49** — Thông báo doanh thu 01/TKN-CNKD đúng mẫu mới Thông tư 89/2026/TT-BTC · [Ghi chú chi tiết](RELEASE-NOTES-v2.49.md)
- **v2.48** — Tìm kiếm thông minh kiểu KiotViet + gộp dữ liệu chờ đồng bộ 1 chạm · [Ghi chú chi tiết](RELEASE-NOTES-v2.48.md)
- **v2.47** — Bán trên điện thoại khi mất liên lạc + máy quầy tự gộp đơn vào sổ chung · [Ghi chú chi tiết](RELEASE-NOTES-v2.47.md)
- **v2.46** — Đồng bộ điện thoại không còn kẹt vì lệch sổ nhật ký + giữ an toàn đơn chưa đồng bộ · [Ghi chú chi tiết](RELEASE-NOTES-v2.46.md)
- **v2.45** — Nhãn ghi nợ đúng + nút Bán nợ + đồng bộ điện thoại chắc chắn hơn · [Ghi chú chi tiết](RELEASE-NOTES-v2.45.md)
- **v2.44** — Số hóa đơn nối tiếp dãy cũ + danh sách hóa đơn mới nhất lên đầu · [Ghi chú chi tiết](RELEASE-NOTES-v2.44.md)
- **v2.43** — Thuế & Kế toán hoàn thiện: tờ khai và sổ sách đúng mẫu nhà nước, thêm xuất PDF · [Ghi chú chi tiết](RELEASE-NOTES-v2.43.md)
- **v2.42** — Thuế & Kế toán: tự lập sổ sách và tờ khai thuế · [Ghi chú chi tiết](RELEASE-NOTES-v2.42.md)
- **v2.41** — Cài mới phải đăng ký tài khoản PPOS trước khi vào bán hàng · [Ghi chú chi tiết](RELEASE-NOTES-v2.41.md)
- **v2.40** — Bán hàng trên điện thoại: thẻ hàng trong đơn sắp lại theo cột Đơn vị tính · [Ghi chú chi tiết](RELEASE-NOTES-v2.40.md)
- **v2.39** — Chọn đơn vị ngay trên dòng đơn bán, nhập Excel KiotViet chuẩn hơn, phiếu nhập thẳng hàng · [Ghi chú chi tiết](RELEASE-NOTES-v2.39.md)
- **v2.38** — Số lượng và đơn vị cùng một hàng ở phiếu nhập, cột phải phiếu nhập & phiếu trả liền một khối · [Ghi chú chi tiết](RELEASE-NOTES-v2.38.md)
- **v2.37** — Vá lỗi kiểm kho đã chốt, mở Kiểm kho & Phiếu nhập trên điện thoại cho tài khoản Chủ, đồng bộ ô tìm hàng · [Ghi chú chi tiết](RELEASE-NOTES-v2.37.md)
- **v2.36** — Kiểm kho theo kiểu phiếu và phiếu nhập hàng có lưu tạm · [Ghi chú chi tiết](RELEASE-NOTES-v2.36.md)
- **v2.35** — Ba màn tạo phiếu đổi bố cục giống màn Bán hàng · [Ghi chú chi tiết](RELEASE-NOTES-v2.35.md)
- **v2.34** — Vá kỹ tab Hàng hóa sau vòng kiểm thử chuyên sâu · [Ghi chú chi tiết](RELEASE-NOTES-v2.34.md)
- **v2.33** — Ghi nợ cho mọi gói, khép vòng kiểm thử tổng thể · [Ghi chú chi tiết](RELEASE-NOTES-v2.33.md)
- **v2.32** — Sao lưu an toàn tuyệt đối, khôi phục chặt chẽ · [Ghi chú chi tiết](RELEASE-NOTES-v2.32.md)
- **v2.25** — Tự cập nhật qua mạng, cấu hình lần đầu, trả hàng nhà cung cấp · [Ghi chú chi tiết](RELEASE-NOTES-v2.25.md)
- **v2.24** — PPOS v2.24 · [Ghi chú chi tiết](RELEASE-NOTES-v2.24.md)

## Vì sao chủ quán chọn PPOS?


- 📶 **Mất mạng, mất điện giữa chừng vẫn bán** — phần mềm chạy offline ngay trên máy của quán, không phụ thuộc internet hay máy chủ bên ngoài.
- 🔓 **Không bị ép thuê bao, dữ liệu không bị giữ làm con tin** — hết hạn gói, phần mềm không khóa đột ngột; bạn vẫn bán bằng gói Free và xuất dữ liệu ra file bất cứ lúc nào.
- 🧾 **In hóa đơn ngay tại quầy** — thu tiền, ghi nợ, thu nợ từng phần và in phiếu thu nợ rõ ràng.
- 📦 **Quản lý kho theo lô & hạn dùng** — bán trừ lô cũ nhất trước (FEFO), hàng sắp hết hạn được đánh dấu để xử lý kịp.
- ⭐ **Tích điểm & xếp hạng khách hàng** — điểm tích lũy, quà đổi điểm, giá sỉ theo hạng khách.
- 🕐 **Chấm công & tính lương ngay trong phần mềm** — xếp ca, đơn từ, tăng ca, tạm ứng và tính lương theo tháng/ca/giờ (gói Business).
- 🧮 **Sổ thuế hộ kinh doanh tự tính** — doanh thu tổng hợp tự động từ bán hàng, dự kiến thuế phải nộp theo quy định hộ kinh doanh.


![Trang tổng quan của quán: doanh thu hôm nay, số hóa đơn, tiền khách đang nợ và hàng sắp hết hạn](images/tong-quan.jpg)
*Trang tổng quan — mở máy là thấy toàn cảnh quán hôm nay.*


![Màn hình bán hàng trên máy tính: giỏ hàng bên trái, thu tiền bên phải](images/ban-hang-may-tinh.jpg)
*Màn hình bán hàng trên máy quầy — tổng tiền, cách trả và tiền thừa trả khách hiện rõ.*


<img src="images/ban-hang-dien-thoai.jpg" alt="Bán hàng trên điện thoại: chọn hàng, tính tiền như ở quầy, kho trừ chung với máy tính" width="300">
