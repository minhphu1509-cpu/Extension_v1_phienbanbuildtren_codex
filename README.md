# AI Architecture Studio Chrome Extension

Bản quyền nhà phát triển: Phu Dong - 0766771509

## Chức năng

- Tạo prompt và JSON prompt cho kiến trúc, nội thất, quy hoạch, cảnh quan và chỉnh sửa ảnh.
- Upload ảnh nguồn/phác thảo, ảnh tham chiếu, ảnh chụp màn hình phần mềm 3D, mask màu và nhiều đồ vật cần ghép.
- Gửi prompt/ảnh sang ChatGPT, Gemini, Google Flow, Copilot, Meta AI và Google AI Studio từ tab nền tảng đang mở.
- 6 nền tảng được đưa lên đầu giao diện để chọn nhanh target platform ngay trong workflow.
- Mỗi nhóm ảnh tải lên có nút `Xóa` riêng để dọn nhanh ảnh tham chiếu, ảnh đồ vật, ảnh nguồn/phác thảo, ảnh 3D và ảnh tô vùng.
- ChatGPT dùng luồng upload riêng: chỉ bấm nút đính kèm sát ô nhập và chỉ gửi khi ảnh xuất hiện trong composer.
- Flow dùng Force Mode qua Chrome debugger để gắn ảnh trực tiếp trong trang, không tải ảnh tạm xuống Downloads, không mở hộp Save As, chờ upload ảnh xong rồi mới chèn prompt.
- Các nền tảng còn lại chỉ tự bấm tạo ảnh sau khi xác nhận giao diện đã nhận ảnh; nếu không xác nhận được, extension dừng và copy prompt để tránh tạo sai.

## Cài vào Chrome

1. Mở `chrome://extensions`.
2. Bật `Developer mode`.
3. Chọn `Load unpacked`.
4. Chọn thư mục `ai-architecture-studio-extension`.

## Luồng gửi tự động

1. Mở sẵn trang tạo ảnh của nền tảng cần dùng.
2. Trong side panel, chọn đúng nền tảng ở hàng nút trên cùng để prompt dùng đúng target platform.
3. Tải ảnh nguồn, ảnh tham chiếu, ảnh phác thảo hoặc ảnh 3D rồi cấu hình các thông số.
4. Chọn đúng chế độ tạo ảnh/media trên nền tảng nếu nền tảng yêu cầu.
5. Bấm `Gửi vào trang tạo ảnh đang mở`.
6. Extension sẽ điền prompt, gắn ảnh, xác nhận ảnh đã được nhận rồi mới tự bấm Generate/Send/Run.
7. Nếu nền tảng đổi giao diện hoặc chặn upload tự động, extension dừng ở trạng thái an toàn và báo hướng dẫn xử lý.
