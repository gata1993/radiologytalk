RADIOLOGY TALK 0.7.1 — HỘI THOẠI HAI CHIỀU + THƯ VIỆN CÂU MẪU CT/MRI

GÓI CẬP NHẬT GỒM
- index.html: hội thoại hai chiều, nhận dạng giọng nói, dịch trực tuyến và thư viện câu mẫu chuyên ngành.
- sw.js: service worker, đổi cache sang phiên bản 0.7.1.
- README_CAI_DAT.txt: hướng dẫn này.

ĐIỂM BỔ SUNG 0.7.1
- Khôi phục thư viện câu hỏi/hướng dẫn chuyên ngành Chẩn đoán hình ảnh.
- 5 nhóm: Tiếp nhận & hướng dẫn; Sàng lọc MRI; CT & thuốc cản quang; Trong lúc chụp; Sau khi chụp.
- Có ô tìm kiếm theo tiêu đề, nội dung và chủ đề.
- Chạm một câu sẽ điền câu tiếng Việt vào ô Nhân viên nói; người dùng kiểm tra/sửa trước khi nhấn dịch.
- Có 52 câu mẫu tiếng Việt. Câu được dịch bằng dịch vụ đang chọn trong cấu hình (không coi là bản dịch chuyên môn đã thẩm định).
- Giữ nguyên giao tiếp tự do hai chiều và 8 ngôn ngữ bệnh nhân của 0.7.0.

CẬP NHẬT TRÊN GITHUB PAGES
1. Mở repository https://github.com/gata1993/radiologytalk.
2. Vào thư mục gốc, cùng vị trí đang có index.html, sw.js và manifest.webmanifest.
3. Chọn Add file > Upload files.
4. Chọn index.html và sw.js trong gói 0.7.1. Có thể tải thêm README_CAI_DAT.txt.
5. Commit changes để thay thế hai file cùng tên.
6. Giữ nguyên manifest.webmanifest và thư mục icons hiện có.
7. Chờ GitHub Pages cập nhật, mở https://gata1993.github.io/radiologytalk/ rồi tải lại mạnh (Mac: Command + Shift + R).

CÁCH DÙNG THƯ VIỆN CÂU MẪU
1. Kéo xuống khu vực “Thư viện câu hỏi & hướng dẫn chuyên ngành Chẩn đoán hình ảnh”.
2. Chọn nhóm câu hoặc nhập từ khóa tìm kiếm.
3. Chạm câu muốn dùng. Câu sẽ được điền vào ô “Nhân viên nói”.
4. Kiểm tra/sửa câu cho phù hợp với tình huống thực tế.
5. Chọn ngôn ngữ bệnh nhân và nhấn “Dịch sang ngôn ngữ bệnh nhân”.

CÁCH DÙNG HỘI THOẠI TỰ DO
A. NHÂN VIÊN NÓI: chọn ngôn ngữ bệnh nhân; nhập tiếng Việt hoặc dùng microphone; kiểm tra bản chép; nhấn dịch.
B. BỆNH NHÂN NÓI: bệnh nhân nói bằng ngôn ngữ đã chọn hoặc nhân viên nhập giúp; kiểm tra bản chép; nhấn dịch sang tiếng Việt.

DỊCH TRỰC TUYẾN / CHI PHÍ
- Mặc định: Google Translate qua endpoint web không cần API key. Đây là endpoint không có cam kết API chính thức; có thể bị giới hạn, thay đổi hoặc ngừng hoạt động. Không cam kết miễn phí không giới hạn.
- Tùy chọn: Google Cloud Translation API chính thức; cần dự án, bật API và API key. Kiểm tra điều kiện và giá hiện hành trước khi sử dụng.
- Không commit API key lên GitHub. Nếu dùng key, hãy giới hạn theo tên miền GitHub Pages và chỉ cho phép Translation API.

GIỌNG NÓI VÀ QUYỀN RIÊNG TƯ
- Nhận dạng giọng nói phụ thuộc trình duyệt/thiết bị, cần HTTPS và quyền microphone.
- Ứng dụng không tạo/lưu tệp ghi âm. Trình duyệt/nhà cung cấp nhận dạng có thể xử lý âm thanh để tạo bản chép.
- Nội dung dịch được gửi qua Internet tới nhà cung cấp dịch. Không nhập tên, ngày sinh, mã hồ sơ, số điện thoại hoặc thông tin định danh bệnh nhân.
- Lịch sử hội thoại chỉ giữ tạm trong trang đang mở; tải lại trang sẽ xóa lịch sử.

GIỚI HẠN AN TOÀN
- Thư viện là câu gợi ý giao tiếp, không phải phiếu sàng lọc chính thức.
- Dịch máy có thể nhầm phủ định, thuật ngữ, thời gian, đơn vị hoặc ngữ cảnh. Các câu hỏi liên quan thiết bị cấy ghép, dị vật kim loại, thai kỳ, bệnh thận, dị ứng/ phản ứng thuốc cản quang phải được đối chiếu quy trình chính thức của khoa.
- Không dùng ứng dụng làm căn cứ duy nhất cho sàng lọc MRI, quyết định tiêm thuốc cản quang, đồng thuận hoặc quyết định chuyên môn. Cần phiên dịch viên y khoa khi có thể và khi thông tin quan trọng chưa rõ.
- Phần mềm thử nghiệm, không phải thiết bị y tế được chứng nhận.

KIỂM TRA
Mở URL trang kèm ?test=1 để xem kiểm tra giao diện cục bộ. Phần kiểm tra này không chứng minh độ chính xác bản dịch, khả năng truy cập API hoặc chất lượng nhận dạng giọng nói.
