RADIOLOGY TALK 0.7.0 — HỘI THOẠI HAI CHIỀU

GÓI CẬP NHẬT GỒM
- index.html: giao diện và chức năng giao tiếp hai chiều.
- sw.js: service worker, đổi cache sang phiên bản 0.7.0.
- README_CAI_DAT.txt: hướng dẫn này.

CẬP NHẬT TRÊN GITHUB PAGES
1. Mở repository https://github.com/gata1993/radiologytalk.
2. Vào thư mục gốc (cùng vị trí đang có index.html, sw.js, manifest.webmanifest).
3. Chọn Add file > Upload files.
4. Chọn index.html và sw.js trong gói 0.7.0. Có thể chọn cả README_CAI_DAT.txt.
5. Commit changes để thay thế hai file cùng tên.
6. Giữ nguyên manifest.webmanifest và thư mục icons hiện có.
7. Chờ GitHub Pages cập nhật, rồi mở https://gata1993.github.io/radiologytalk/ và tải lại trang.

CÁCH DÙNG
A. NHÂN VIÊN NÓI
- Chọn ngôn ngữ bệnh nhân ở thanh trên.
- Nhập tiếng Việt hoặc nhấn Bắt đầu nói.
- Đọc lại bản chép giọng nói, sửa nếu cần.
- Nhấn Dịch sang ngôn ngữ bệnh nhân.
- Có thể nhấn Đọc bản dịch hoặc Chữ lớn cho bệnh nhân.

B. BỆNH NHÂN NÓI
- Bệnh nhân nói bằng ngôn ngữ đã chọn hoặc nhân viên nhập giúp.
- Đọc lại bản chép, sửa nếu sai.
- Nhấn Dịch sang tiếng Việt để nhân viên hiểu nội dung.

DỊCH TRỰC TUYẾN / CHI PHÍ
- Mặc định: Google Translate qua endpoint web không cần API key. Đây là giao diện không có cam kết API chính thức; có thể bị giới hạn, thay đổi hoặc ngừng hoạt động. Không cam kết miễn phí không giới hạn.
- Tùy chọn: Google Cloud Translation API chính thức. Cần API key và cấu hình dự án Google Cloud. Trang giá hiện công bố 500.000 ký tự/tháng đầu tiên miễn phí; điều kiện tài khoản, thiết lập thanh toán và giá có thể thay đổi. Hãy kiểm tra trên trang giá chính thức trước khi dùng.
- API key được giữ trong bộ nhớ trang hiện tại, không ghi vào localStorage. Khóa vẫn được gửi đến Google khi dịch. Nếu sử dụng, hãy giới hạn API key theo HTTP referrer https://gata1993.github.io/* và chỉ cho phép Cloud Translation API. Không commit khóa vào GitHub.
- Ứng dụng không tự chuyển sang dịch vụ khác khi gặp lỗi; lỗi sẽ được hiển thị để tránh âm thầm đưa ra bản dịch không rõ nguồn.

GIỌNG NÓI VÀ QUYỀN RIÊNG TƯ
- Nhận dạng giọng nói phụ thuộc trình duyệt/thiết bị và dịch vụ nhận dạng của nền tảng. Cần HTTPS và cấp quyền microphone.
- Ứng dụng không tạo hoặc lưu tệp ghi âm. Tuy nhiên, trình duyệt/nhà cung cấp nhận dạng giọng nói có thể xử lý âm thanh để tạo bản chép; cách xử lý phụ thuộc trình duyệt và cài đặt của thiết bị.
- Bản chép vẫn cần nhân viên/bệnh nhân kiểm tra trước khi dịch.
- Văn bản dịch được gửi qua Internet đến nhà cung cấp dịch được chọn. Không nhập tên, ngày sinh, mã hồ sơ, số điện thoại hoặc thông tin định danh bệnh nhân.
- Lịch sử hội thoại chỉ được giữ tạm trong bộ nhớ của trang đang mở; tải lại trang sẽ xóa lịch sử.

GIỚI HẠN AN TOÀN
- Dịch máy có thể nhầm phủ định, liều lượng, đơn vị, thời gian, thuật ngữ và ngữ cảnh. Không dùng làm căn cứ duy nhất cho sàng lọc MRI, dị ứng/ phản ứng thuốc cản quang, đồng thuận hoặc quyết định chuyên môn.
- Với thông tin quan trọng, chia câu hỏi thành từng ý, yêu cầu bệnh nhân xác nhận và đối chiếu quy trình chính thức của khoa. Dùng phiên dịch viên y khoa khi cần.
- Phần mềm thử nghiệm, không phải thiết bị y tế được chứng nhận.

KIỂM TRA
Mở URL trang kèm ?test=1 để xem một số kiểm tra giao diện cục bộ. Bài kiểm tra này không chứng minh chất lượng dịch, khả năng truy cập API hay chất lượng nhận dạng giọng nói.
