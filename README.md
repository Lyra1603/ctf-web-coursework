# INT3307E_3 — Web Security CTF

Đồ án cá nhân học phần An toàn và an ninh mạng,
Trường Đại học Công nghệ — ĐHQGHN.

## 1. Phạm vi

Chủ đề: Web Exploitation.

Hai challenge:
- SAFE_CONTENT — TFC CTF 2024 (Medium)
- PNGiphy — TFC CTF 2024 (Hard)

Trạng thái:
- SAFE_CONTENT: đã khai thác thành công trên lab local;
  đã xây dựng và kiểm thử bản vá.
- PNGiphy: chưa thực nghiệm.

## 2. SAFE_CONTENT

### 2.1. Nguyên nhân lỗ hổng

Ứng dụng PHP nhận URL từ HTTP GET, sau đó:

1. Phân tích URL bằng parse_url().
2. Kiểm tra hostname là localhost.
3. Đọc tài nguyên bằng file_get_contents().
4. Giải mã Base64.
5. Ghép dữ liệu vào lệnh shell và gọi exec().

Việc không giới hạn URL scheme kết hợp với thực thi
dữ liệu không đáng tin cậy trong shell dẫn tới
Command Injection.

### 2.2. Kết quả

- Chứng minh Command Injection qua HTTP.
- Truy xuất flag từ container local.
- Tái hiện PoC vô hại trên container hiện có.
- Kiểm thử đối chứng original và patched.
- Khắc phục lỗi lộ mã nguồn backup qua HTTP.

Chưa xác minh độc lập flag local là flag chính thức
của challenge gốc.

### 2.3. Cấu trúc tài liệu

- source/safe-content/: mã PHP gốc phục hồi.
- source/upstream-safe-content/: mã upstream đối chiếu.
- patches/safe-content/: mã PHP đã sửa.
- tools/safe-content/: PoC và script kiểm thử.
- fixtures/safe-content/: dữ liệu thử nghiệm.
- evidence/safe-content/: kết quả thực nghiệm.
- docs/: tài liệu phân tích và kiểm thử.
- notes/: nhật ký tiến độ.

### 2.4. Nguồn tham khảo

Upstream:
https://github.com/thefewchosen/tfcctf-2024-challs

Commit đối chiếu:
3f4f4862557626a43e450e08ee107c83ac642df8

## 3. Hướng dẫn tái hiện

Đang chuẩn hóa quy trình khởi tạo môi trường,
chạy PoC và kiểm thử bản vá.

Các phép thử hiện tại đã được thực hiện trong
Docker local. Chưa xác minh build sạch từ đầu.

## 4. Hồ sơ bằng chứng

https://docs.google.com/document/d/1xWRpB7a8rslbau1SehKrwzTZwEDMCLh9RRA7ZP1UPME/edit

## 5. Phạm vi an toàn

Chỉ thực nghiệm trong môi trường CTF local được phép.
Không công bố nội dung flag hoặc dữ liệu nhạy cảm.
