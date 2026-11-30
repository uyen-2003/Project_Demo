Để kết nối GitHub với VS Code bản Web (vscode.dev hoặc github.dev), bạn chỉ cần mở repository của mình trên GitHub rồi nhấn phím dấu chấm . trên bàn phím (hoặc đổi .com thành .dev trên thanh địa chỉ).


### php -S localhost:8000 -t Project1_LandingPage

                                                        ** CÁCH CHẠY WEB (KHI index.html) **

-> LƯU Ý: CHUYỂN REPO THÀNH PUBLIC

## Cách 1: Chạy web bằng GitHub Pages (Dành cho web tĩnh HTML/CSS/JS)

• Bước 1: Mở repository của bạn trên GitHub, bấm vào tab Settings ở thanh công cụ trên cùng.
• Bước 2: Nhìn menu bên trái, kéo xuống tìm và bấm vào mục Pages.
• Bước 3: Ở mục Branch, bấm chọn nhánh chứa code (thường là main), giữ nguyên thư mục / (root) rồi bấm nút Save.
• Bước 4: Đợi khoảng 1 đến 2 phút rồi tải lại trang, GitHub sẽ hiện ra đường link trang web của bạn (dạng https://github.io).

## Cách 2: Đưa link web trực tiếp vào trang chủ Repo cho dễ bấm

• Gắn link vào phần About: Quay lại tab <> Code, bấm vào biểu tượng bánh răng ở góc phải mục About.
• Tích chọn GitHub Pages: Tích vào ô Use your GitHub Pages website rồi bấm Save changes để lần sau chỉ cần bấm vào link đó là mở được web ngay.


                                                        ** CÁCH CHẠY WEB (KHI index.php) **


## Cách 1: Chạy trực tiếp trên trình duyệt bằng GitHub Codespaces (Dùng để code và test nhanh)

• Cách hoạt động: GitHub cung cấp cho bạn một máy tính ảo (đám mây) có cài sẵn PHP và VS Code ngay trên trình duyệt.
• Các bước thực hiện:
	• Quay lại trang chính của repository Project_Demo (tab <> Code).
	• Bấm nút màu xanh lá <> Code -> chuyển sang tab Codespaces -> bấm Create codespace on Demo_Pro1 (hoặc nhánh main).
	• Đợi khoảng 30 giây để giao diện VS Code mở ra. Bấm tổ hợp phím Ctrl +  ` (dấu huyền cạnh số 1) để mở cửa sổ Terminal ở bên dưới.
	• Gõ lệnh sau rồi nhấn Enter để bật máy chủ PHP:bash
php -S localhost:8000
Hãy thận trọng khi sử dụng mã.
	• Nếu file index.php nằm trong thư mục con (ví dụ thư mục web1), bạn gõ: php -S localhost:8000 -t web1.
	• Bấm vào nút Open in Browser hiện lên ở góc dưới bên phải màn hình để xem trang web PHP chạy thực tế.

## Cách 2: Đưa web PHP lên mạng miễn phí vĩnh viễn (Hosting miễn phí)

• Khi nào nên dùng: Khi bạn muốn có một đường link chính thức gửi cho bạn bè, giảng viên hoặc nhà tuyển dụng xem bất cứ lúc nào mà không cần tự bật server.
• Các nền tảng hỗ trợ PHP + MySQL miễn phí tốt nhất:
	• InfinityFree hoặc 000webhost: Cho phép tạo hosting chạy PHP và cơ sở dữ liệu MySQL hoàn toàn miễn phí. Bạn chỉ cần tải code từ GitHub về dạng file .zip rồi upload lên trình quản lý file của họ là chạy ngay.
	• Render hoặc Railway: Cho phép kết nối trực tiếp với tài khoản GitHub của bạn; mỗi lần bạn cập nhật code lên GitHub, trang web sẽ tự động cập nhật theo.


                                                        ** TẮT CODESPACES **


## Cách 1: Tắt ngay bên trong màn hình làm việc Codespaces (Nhanh nhất)

• Bước 1: Nhìn xuống góc dưới cùng bên trái của giao diện VS Code Web, bấm vào ô màu xanh lá/xanh dương có chữ Codespaces (kèm tên máy ảo).
• Bước 2: Một bảng menu sẽ trượt xuống ở giữa phía trên màn hình, bạn tìm và bấm vào dòng Stop Current Codespace.
• Bước 3: Đợi vài giây để máy ảo dừng lại hẳn rồi mới đóng tab trình duyệt.

## Cách 2: Tắt từ trang quản lý chung của GitHub (Khi đã lỡ đóng tab)

• Bước 1: Truy cập vào đường dẫn quản lý Codespaces của GitHub tại ://github.com (hoặc bấm vào biểu tượng 3 dấu gạch ngang góc trên bên trái GitHub -> chọn Codespaces).
• Bước 2: Tìm đến tên Codespace đang có chấm xanh (Active).
• Bước 3: Bấm vào biểu tượng dấu ba chấm (...) ở bên phải dòng đó và chọn Stop codespace (nếu không dùng nữa thì chọn Delete để xóa hẳn cho gọn).


