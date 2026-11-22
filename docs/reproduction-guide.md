# SAFE_CONTENT — Reproduction Guide

## 1. Phạm vi

Hướng dẫn tái hiện SAFE_CONTENT trong Docker local
đã được cấu hình và kiểm thử.

Đã kiểm chứng build từ source upstream với flag giả TEST_ONLY.
Không sử dụng flag thật cho các phép thử PoC.

## 2. Môi trường

- Ubuntu WSL2
- Docker Desktop
- PHP 7.4 / Apache
- Original: 127.0.0.1:18080
- Patched: 127.0.0.1:18081

Hai container cấu hình image:
ctf-safe-content:original

Patched sử dụng read-only bind mount:
patches/safe-content/ -> /var/www/html

## 3. Khởi động môi trường hiện có

docker start ctf-safe-content
docker start ctf-safe-content-patched

Kiểm tra HTTP:

curl -i http://127.0.0.1:18080/
curl -i http://127.0.0.1:18081/

Kết quả đã quan sát: hai trang chủ HTTP 200.

## 4. Tái hiện Command Injection

Chạy trong workspace:

bash tools/safe-content/sc-poc-repro-v2.sh

Script gửi payload đánh dấu vô hại tới original.

Điều kiện thành công:
- Marker chưa tồn tại trước request.
- HTTP_STATUS=200.
- Nội dung marker khớp giá trị mong đợi.
- EXPLOIT_VERIFIED=YES.

PoC v2 đã được sinh viên chạy thành công
trong container local hiện có.

## 5. Kiểm thử bản vá

Mã PHP:
patches/safe-content/index.php

Bản vá loại bỏ việc gọi exec() đối với
dữ liệu đầu vào và giới hạn URL được chấp nhận.

Đối chứng thực nghiệm:
- Payload đã biết không tạo marker trên patched.
- Bộ 7 kiểm tra hồi quy lưu ngày 19/11: PASS.
- Hai URL backup trả HTTP 404 sau khắc phục.
- Request hợp lệ tiếp tục tạo file có nội dung đúng.

Chi tiết:
docs/safe-content-testing.md

## 6. Giới hạn

- Chưa tái dựng chính xác bản phát hành CTF chính thức.
- Chưa xác minh flag local là flag chính thức.
- Chưa chứng minh bản vá an toàn tuyệt đối.
- Chính sách xử lý HTTP 302 cần được chốt.
- Không thử nghiệm trên hệ thống ngoài lab.

## 7. Tài liệu liên quan

docs/safe-content-analysis.md
docs/safe-content-testing.md
tools/safe-content/sc-poc-repro-v2.sh

## 8. Kiểm chứng dựng độc lập (TEST_ONLY)

Đã kiểm chứng việc dựng image từ source upstream lưu cục bộ.

- Base image: php:7.4-apache
- Image mới: ctf-safe-content:clean-test
- Container mới: ctf-safe-content-clean-test
- Địa chỉ kiểm thử: http://127.0.0.1:18082/
- HTTP: 200
- PoC: tạo marker vô hại thành công (theo kết quả thực nghiệm).
- Flag sử dụng: TEST_ONLY_NOT_A_REAL_FLAG

Giới hạn: Đây không phải bản tái dựng chính thức có flag thật.
