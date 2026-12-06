# INT3307E_3 — Web Security CTF

Đồ án cá nhân học phần An toàn và An ninh mạng  
Trường Đại học Công nghệ — Đại học Quốc gia Hà Nội.

## 1. Tổng quan đồ án

Đồ án nghiên cứu hai challenge thuộc chủ đề Web Security trong TFC CTF 2024, tập trung vào phân tích mã nguồn, xác định điểm yếu bảo mật, thực nghiệm trong môi trường Docker cục bộ, xây dựng bản vá và kiểm thử đối chứng.

### Phạm vi thực hiện

| Challenge | Độ khó | Công nghệ |
|---|---|---|
| SAFE_CONTENT | Medium | PHP, Apache, Base64, Shell |
| PNGiphy | Hard | Go, Nginx, Chromium, Selenium |

### Phương pháp thực hiện

1. Thu thập và khảo sát mã nguồn.
2. Thiết lập môi trường thực nghiệm độc lập.
3. Phân tích luồng dữ liệu và ranh giới tin cậy.
4. Xây dựng giả thuyết và thực hiện kiểm thử.
5. Phân tích nguyên nhân và tác động bảo mật.
6. Xây dựng bản vá và kiểm thử hồi quy.
7. Lưu trữ bằng chứng, đánh giá kết quả và giới hạn nghiên cứu.

## 2. Môi trường và công cụ

- Windows và Ubuntu WSL2.
- Docker.
- Git và GitHub.
- Burp Suite.
- curl và Bash.
- PHP và Go.
- Chrome Developer Tools.
- Chromium, ChromeDriver và Selenium.

## 3. Challenge SAFE_CONTENT

### 3.1. Mô tả và nguyên nhân lỗ hổng

SAFE_CONTENT là ứng dụng PHP tiếp nhận URL, đọc tài nguyên, giải mã Base64 và xử lý dữ liệu thông qua shell.

Việc kiểm tra URL chưa đầy đủ kết hợp với sử dụng dữ liệu không đáng tin cậy trong lệnh shell dẫn đến lỗ hổng OS Command Injection.

### 3.2. Kết quả thực nghiệm

- Xác định luồng dữ liệu từ HTTP request đến điểm thực thi nguy hiểm.
- Kiểm chứng Command Injection trong môi trường Docker cục bộ.
- Xác nhận kết quả thông qua marker thử nghiệm.
- Truy xuất flag trong container local.
- Tái hiện kết quả trên môi trường Docker dựng độc lập với dữ liệu TEST_ONLY.

### 3.3. Biện pháp khắc phục

- Giới hạn scheme, hostname và port của URL.
- Kiểm tra dữ liệu Base64 ở chế độ strict.
- Loại bỏ việc thực thi lệnh shell.
- Sử dụng các hàm xử lý và ghi dữ liệu trực tiếp của PHP.
- Chuyển các file backup ra ngoài web root.

### 3.4. Kết quả kiểm thử bản vá

- Đường khai thác đã kiểm chứng không còn tạo được marker trên bản vá.
- Duy trì chức năng xử lý dữ liệu hợp lệ.
- Hai đường dẫn file backup trả HTTP 404 sau khi khắc phục.
- Bộ kiểm thử hồi quy ghi nhận 7/7 trường hợp đạt.

### 3.5. Giới hạn nghiên cứu

- Chưa xác minh độc lập flag local là flag chính thức của cuộc thi.
- Chưa đánh giá đầy đủ chính sách xử lý HTTP 3xx, giới hạn dung lượng và các trường hợp lỗi ghi dữ liệu.
- Kết quả kiểm thử không đồng nghĩa với việc bản vá an toàn trước mọi hình thức tấn công.

## 4. Challenge PNGiphy

### 4.1. Mô tả và kiến trúc

PNGiphy là ứng dụng web cho phép tải lên, hiển thị và báo cáo hình ảnh.

Kiến trúc ứng dụng gồm:

- Go backend xử lý HTTP request.
- Nginx reverse proxy và cache tài nguyên tĩnh.
- Chromium và Selenium phục vụ chức năng browser bot.

### 4.2. Phân tích và kết quả thực nghiệm

- Xác định thiếu cơ chế xác thực định dạng file upload phía backend.
- Kiểm chứng khả năng tải lên file PNG, JPG và TXT.
- Xác định HTTP 413 xuất phát từ giới hạn kích thước request của Nginx.
- Phân tích ranh giới tin cậy của browser bot và dữ liệu nhạy cảm trong cookie.
- Xác nhận cơ chế Nginx Cache hoạt động qua trạng thái EXPIRED và HIT.
- Xác định việc sử dụng log.Fatal() trong xử lý lỗi có thể ảnh hưởng đến tính sẵn sàng của ứng dụng.

### 4.3. Khắc phục lỗi môi trường

Môi trường ban đầu sử dụng Chromium 156 và ChromeDriver 126, khiến chức năng Report gặp lỗi và ứng dụng dừng hoạt động.

Biện pháp xử lý:

- Đồng bộ Chromium và ChromeDriver phiên bản 156.
- Tách riêng mã nguồn đã sửa lỗi môi trường.
- Sử dụng dữ liệu TEST_ONLY thay cho flag gốc.
- Duy trì bản upstream để phục vụ đối chiếu.

### 4.4. Biện pháp khắc phục bảo mật

- Xác thực nội dung PNG phía backend.
- Giải mã và mã hóa lại ảnh trước khi lưu.
- Giới hạn dung lượng file upload ở mức 512 KiB.
- Giới hạn chiều rộng và chiều cao ảnh ở mức 2048 pixel.
- Bổ sung giới hạn HTTP request ở mức 1 MiB tại backend.
- Thay thế log.Fatal() trong quá trình xử lý request bằng cơ chế trả lỗi.
- Bổ sung cơ chế giải phóng phiên trình duyệt khi kết thúc xử lý.

### 4.5. Kết quả kiểm thử bản vá

| Kiểm thử | Kết quả |
|---|---|
| Đối chứng upload giữa env-fixed và patched | 6/6 đạt |
| Kiểm thử hồi quy upload trên bản vá v2 | 4/4 đạt |
| Upload PNG hợp lệ | HTTP 200 |
| Upload JPG và TXT | HTTP 400 |
| Upload PNG vượt giới hạn dung lượng | HTTP 400 |
| Report thiếu ID | HTTP 400 |
| Healthcheck sau request không hợp lệ | HTTP 200 |

### 4.6. Giới hạn nghiên cứu

- Chưa kiểm chứng thành công Web Cache Poisoning.
- Chưa truy xuất flag thông qua cơ chế khai thác của challenge.
- Chưa kiểm thử độc lập nhánh xử lý lỗi Selenium và giới hạn toàn bộ HTTP request tại backend.
- Các biện pháp tăng cường bảo mật cookie, cách ly vùng lưu trữ và điều chỉnh chính sách cache mới dừng ở mức đề xuất.

## 5. Cấu trúc repository

| Đường dẫn | Nội dung |
|---|---|
| source/safe-content/ | Mã nguồn SAFE_CONTENT |
| source/upstream-safe-content/ | Mã nguồn upstream dùng để đối chiếu |
| source/pngiphy/ | PNGiphy đã sửa lỗi môi trường |
| patches/safe-content/ | Bản vá SAFE_CONTENT |
| patches/pngiphy/ | Bản vá PNGiphy |
| tools/safe-content/ | Công cụ và script kiểm thử |
| evidence/safe-content/ | Bằng chứng thực nghiệm SAFE_CONTENT |
| evidence/pngiphy/ | Log thực nghiệm PNGiphy |
| docs/ | Tài liệu phân tích và hướng dẫn tái hiện |

Mã nguồn upstream PNGiphy chứa flag gốc được giữ riêng trong môi trường local.

## 6. Môi trường thực nghiệm

| Challenge | Phiên bản | Địa chỉ local |
|---|---|---|
| SAFE_CONTENT | Original | 127.0.0.1:18080 |
| SAFE_CONTENT | Patched | 127.0.0.1:18081 |
| SAFE_CONTENT | Clean-test | 127.0.0.1:18082 |
| PNGiphy | Original | 127.0.0.1:18083 |
| PNGiphy | Env-fixed | 127.0.0.1:18084 |
| PNGiphy | Patched v1 | 127.0.0.1:18085 |
| PNGiphy | Patched v2-final | 127.0.0.1:18087 |

Các địa chỉ trên tương ứng với môi trường Docker đã sử dụng trong quá trình thực nghiệm.

## 7. Hướng dẫn tái hiện và hồ sơ bằng chứng

- Tài liệu hướng dẫn tái hiện SAFE_CONTENT được lưu trong thư mục docs/.
- Mã nguồn và Dockerfile PNGiphy được lưu riêng theo từng phiên bản.
- Các log thực nghiệm được lưu trong thư mục evidence/.
- Ảnh chụp màn hình, kết quả kiểm thử và nhận xét kỹ thuật được tổng hợp trong hồ sơ bằng chứng.

[Hồ sơ bằng chứng thực nghiệm SAFE_CONTENT và PNGiphy](https://docs.google.com/document/d/1xWRpB7a8rslbau1SehKrwzTZwEDMCLh9RRA7ZP1UPME/edit)

## 8. Tài liệu tham khảo

- [TFC CTF 2024 Challenges](https://github.com/thefewchosen/tfcctf-2024-challs)
- [PHP Documentation](https://www.php.net/docs.php)
- [Go Documentation](https://go.dev/doc/)
- [Nginx Documentation](https://nginx.org/en/docs/)
- [Selenium Documentation](https://www.selenium.dev/documentation/)
- [Docker Documentation](https://docs.docker.com/)

Commit upstream dùng để đối chiếu SAFE_CONTENT:

`3f4f4862557626a43e450e08ee107c83ac642df8`

## 9. Phạm vi an toàn và trách nhiệm

Toàn bộ thực nghiệm được thực hiện trong môi trường CTF cục bộ phục vụ mục đích học tập và nghiên cứu bảo mật.

Repository không công bố nội dung flag gốc hoặc dữ liệu nhạy cảm. Các kết quả được trình bày dựa trên thực nghiệm đã ghi nhận, đồng thời phân biệt rõ những giả thuyết và trường hợp chưa được kiểm chứng.
