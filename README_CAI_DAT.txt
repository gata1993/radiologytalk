RADIOLOGY TALK v0.8.0 — HỘI THOẠI TỰ ĐỘNG HAI CHIỀU

GÓI CẬP NHẬT
- index.html: giao diện hội thoại tự động, tự phát hiện ngôn ngữ và chọn chiều dịch.
- sw.js: cập nhật cache sang phiên bản 0.8.0.
- README_CAI_DAT.txt: hướng dẫn cài đặt và giới hạn kỹ thuật.

CÁCH HOẠT ĐỘNG
1. Chọn ngôn ngữ bệnh nhân ở phía trên.
2. Nhân viên nói tiếng Việt hoặc bệnh nhân nói ngôn ngữ đã chọn vào cùng một microphone.
3. Whisper Tiny đa ngôn ngữ chạy trong trình duyệt để nhận dạng lời nói.
4. Language Detector của Chrome nhận diện ngôn ngữ văn bản; ứng dụng tự xác định chiều dịch.
5. Translator API của Chrome dịch trực tiếp trên thiết bị.
6. Bản dịch xuất hiện trong luồng hội thoại; có nút đọc thành tiếng và sao chép.

YÊU CẦU
- Nên dùng Google Chrome 138 trở lên trên máy tính để có Translator API và Language Detector API tích hợp. Safari chưa hỗ trợ hai API này.
- Trang cần chạy bằng HTTPS (GitHub Pages đáp ứng).
- Lần đầu dùng nghe giọng nói, ứng dụng tải thư viện Transformers.js và mô hình Whisper Tiny từ CDN / Hugging Face. Mô hình có thể chiếm dung lượng đáng kể; tốc độ phụ thuộc mạng và cấu hình máy. Các lần sau có thể dùng bộ nhớ đệm của trình duyệt.
- AI dịch tích hợp Chrome sẽ tải gói ngôn ngữ theo cặp dịch khi cần. Các mô hình được chạy trên thiết bị; không cần API Key và ứng dụng không gọi dịch vụ dịch trả phí.
- Cần Internet trong lần tải mô hình đầu tiên; đây không phải bản cài đặt offline hoàn toàn ngay từ đầu.

CẬP NHẬT TRÊN GITHUB PAGES
1. Mở repository https://github.com/gata1993/radiologytalk.
2. Trong thư mục gốc, chọn Add file > Upload files.
3. Tải lên và thay thế index.html, sw.js từ gói v0.8.0.
4. Không xóa manifest.webmanifest hoặc thư mục icons hiện có.
5. Commit trực tiếp vào main branch. Có thể dùng commit message: Update Radiology Talk v0.8.0
6. Chờ Actions có dấu tích xanh. Mở https://gata1993.github.io/radiologytalk/ bằng Google Chrome và tải lại mạnh.

CÁCH DÙNG
- Chọn ngôn ngữ bệnh nhân.
- Nhấn “Bắt đầu hội thoại tự động” và cho phép microphone.
- Hai bên lần lượt nói vào cùng micro. Ứng dụng tự chia đoạn theo khoảng dừng, nhận dạng ngôn ngữ, chọn chiều dịch và hiển thị kết quả.
- Có thể nhập/dán nội dung vào ô bên dưới và chọn “Tự nhận diện và dịch”. Câu mẫu CT/MRI vẫn có thể chọn từ thư viện; câu được chuyển sang ô hội thoại tự động.
- Nhấn “Dừng nghe” khi kết thúc.

GIỚI HẠN / BẢO MẬT
- Đây là bản thử nghiệm; chưa được kiểm thử lâm sàng hoặc chứng nhận là thiết bị y tế. Whisper Tiny có thể nghe sai trong môi trường ồn, giọng địa phương, nhiều người nói chồng lấp hoặc câu ngắn. Ngưỡng tách câu có thể cần điều chỉnh theo microphone và môi trường.
- Nhận diện ngôn ngữ yêu cầu nội dung đủ dài; câu quá ngắn có thể bị phân loại sai. Hệ thống chỉ tự dịch khi ngôn ngữ nhận diện khớp tiếng Việt hoặc ngôn ngữ bệnh nhân đã chọn.
- Translator API là dịch máy tích hợp của trình duyệt, không phải mô hình chuyên biệt được thẩm định cho y khoa. Không thể bảo đảm dịch chính xác thuật ngữ, phủ định, liều lượng, thời gian hoặc đơn vị.
- Không dùng phần mềm làm căn cứ duy nhất cho sàng lọc MRI, đánh giá dị ứng/phản ứng thuốc cản quang, thai kỳ, đồng thuận hoặc quyết định chuyên môn. Với thông tin an toàn, phải hỏi lại, xác nhận và đối chiếu quy trình chính thức.
- Ứng dụng không lưu tệp âm thanh hoặc lịch sử hội thoại sau khi đóng/tải lại trang. Âm thanh được xử lý trong trình duyệt. Tên và tệp mô hình được tải từ bên thứ ba; không nhập dữ liệu định danh bệnh nhân.

KIỂM TRA
Mở trang kèm ?test=1 để xem các thành phần cục bộ. Kiểm tra này không chứng minh độ chính xác nhận dạng giọng nói hoặc độ chính xác y khoa.
