# Selenium_Lab_Testing
# BÁO CÁO DỰ ÁN KIỂM THỬ TỰ ĐỘNG END-TO-END (AUTOMATION TESTING)

* **Môn học:** Đánh giá và kiểm định chất lượng phần mềm
* **Sinh viên thực hiện:** Hoàng Như Quỳnh
* **Mã số sinh viên:** 23010027
* **Công cụ sử dụng:** Selenium WebDriver & JUnit 5 Nền tảng Java
* **Hệ thống thử nghiệm:** Website thương mại điện tử Giả lập SauceDemo (`https://www.saucedemo.com/`)


## I. GIỚI THIỆU VÀ MỤC TIÊU DỰ ÁN

Dự án tập trung vào việc tự động hóa chu trình kiểm thử chức năng diện rộng (End-to-End Testing) đối với hành vi cốt lõi của người tiêu dùng trên nền tảng mua sắm SauceDemo. Việc ứng dụng mã nguồn tự động giúp thay thế hoàn toàn các thao tác thủ công, tăng tốc độ kiểm tra hồi quy hệ thống và đảm bảo độ chính xác tuyệt đối của luồng dữ liệu.

### Môi trường và Công nghệ tích hợp:
* **Ngôn ngữ lập trình:** Java (JDK 23 tối ưu hóa cấu trúc)
* **Thư viện Automation:** Selenium Java Client WebDriver (v4.18.1)
* **Khung kiểm thử (Test Framework):** JUnit 5 / JUnit Jupiter API
* **Trình quản lý Driver:** WebDriverManager (Hỗ trợ cấu hình tự động ChromeDriver nội bộ)
* **Công cụ đóng gói:** Apache Maven


## II. THIẾT KẾ KỊCH BẢN KIỂM THỬ CH TIẾT

Kịch bản kiểm thử được thiết kế dưới dạng luồng xử lý liên tục (Sequential Test Flow) gồm 03 giai đoạn trọng tâm:

| Mã Kịch Bản | Chức năng kiểm thử | Các bước thực thi (Steps) | Tiêu chí đánh giá (Pass Conditions) |
| :---: | :---: | :--- | :--- |
| **TC_01** | **Xác thực Đăng nhập** | 1. Truy cập trang chủ.<br>2. Nhập tài khoản `standard_user`.<br>3. Điền mật khẩu hệ thống.<br>4. Nhấn nút Login. | Đăng nhập thành công, URL chuyển hướng khớp với trang danh sách sản phẩm `/inventory.html`. |
| **TC_02** | **Tương tác Giỏ hàng** | 1. Định vị sản phẩm "Sauce Labs Backpack".<br>2. Kích hoạt hành động "Add to cart". | Hệ thống cập nhật trạng thái thời gian thực, hiển thị số lượng giỏ hàng tại badge bằng "1". |
| **TC_03** | **Đăng xuất Hệ thống** | 1. Gọi Sidebar Menu ẩn.<br>2. Sử dụng thực thi JavaScript để tối ưu hóa việc click.<br>3. Chọn Logout. | Phiên làm việc bị hủy bỏ ngay lập tức, trả người dùng về giao diện đăng nhập ban đầu. |


## III. MINH CHỨNG THỰC THI VÀ KẾT QUẢ (IMAGES & LOGS)

### 1. Hình ảnh ghi nhận quá trình kiểm thử tự động

* **Bước 1:** Hệ thống tự động điền thông tin và đăng nhập:
<img width="1906" height="963" alt="login" src="https://github.com/user-attachments/assets/8a833e5b-9203-4d57-9c4b-fd0c296e564d" />

* **Bước 2:** Tự động tương tác thêm sản phẩm thành công vào giỏ hàng:
<img width="1906" height="1001" alt="add-to-cart" src="https://github.com/user-attachments/assets/afd808e0-7ad8-4db4-a152-d5074206ced3" />

* **Bước 3:** Thực thi side menu và chọn đăng xuất:
<img width="1912" height="1007" alt="logout" src="https://github.com/user-attachments/assets/3b910d92-9faf-4b1a-a74c-0cac99899127" />

* **Bước 4:** Trở về màn hình gốc an toàn sau khi kết thúc phiên:
<img width="1905" height="1003" alt="complete-logout" src="https://github.com/user-attachments/assets/64b20e62-76f3-4892-a597-5989819dadd1" />

### 2. Nhật ký hệ thống trả về (Console Log Terminal)
Khi chạy kịch bản trên IntelliJ IDEA, bộ kiểm thử JUnit 5 đã chạy hoàn tất toàn bộ các tiến trình và in thông số trạng thái Pass:
<img width="1906" height="1014" alt="terminal-result" src="https://github.com/user-attachments/assets/63c8b18c-5d06-4637-a961-cbc53a11c69d" />


## IV. CÁC GIẢI PHÁP KỸ THUẬT NÂNG CAO ĐÃ SỬ DỤNG

Nhằm tối ưu hóa chất lượng mã nguồn kiểm thử và ngăn ngừa hiện tượng lỗi kiểm thử không mong muốn (Flaky Tests), dự án đã áp dụng các kỹ thuật cấu trúc:
1. **Đợi động thông minh (Explicit Wait):** Áp dụng `WebDriverWait` kết hợp `ExpectedConditions` giúp mã nguồn chủ động chờ đợi phần tử giao diện hiển thị (`visible`) hoặc sẵn sàng tương tác (`clickable`) thay vì dừng luồng cứng nhắc, tăng tốc thời gian chạy Test tối đa.
2. **JavascriptExecutor:** Giải quyết dứt điểm vấn đề phần tử bị ẩn sau hiệu ứng mờ/trượt (Overlay Animation) của ReactJS trên Sidebar Menu, giúp lệnh Click ăn ngay lập tức.
3. **Bộ định vị bền vững (Data-test Selectors):** Ưu tiên định vị thẻ qua thuộc tính `[data-test='...']` giúp bảo vệ script kiểm thử không bị hỏng kể cả khi đội ngũ thiết kế thay đổi cấu trúc CSS Class hoặc mã XPath của trang web.
