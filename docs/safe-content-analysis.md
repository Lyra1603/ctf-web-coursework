# Phân tích SAFE_CONTENT

Ngày 19/11/2026. Phạm vi duy nhất là source challenge và hai container local của dự án; không làm PNGiphy hoặc truy cập hệ thống công cộng. Phân tích tiếp nối audit trong [project-status.md](project-status.md), không phải tuyên bố giải xong challenge.

## Môi trường và cách chạy hiện tại

| Thành phần | Original | Bản sửa |
|---|---|---|
| Source | source/safe-content | patches/safe-content |
| Container | ctf-safe-content | ctf-safe-content-patched |
| Địa chỉ từ WSL/Windows host | http://127.0.0.1:18080/ | http://127.0.0.1:18081/ |
| Mount | Không có | patches/safe-content → /var/www/html, read-only |
| Image | ctf-safe-content:original | Cùng image original |

Hai container đang chạy khi kiểm tra. Image ID và cấu hình chọn lọc đã được lưu trong `evidence/safe-content/local-check-20261119T060335379362Z/result.json`. Không có lỗi môi trường cần sửa trong phiên phân tích này.

Nếu container hiện có bị dừng, kiểm tra `docker ps -a` rồi dùng `docker start ctf-safe-content ctf-safe-content-patched`. Không chạy lại docker run với cùng tên hoặc xóa container để khôi phục. Với original, sửa file source WSL không tự thay mã container. Bản sửa dùng bind mount nên việc sửa trong patches có tác động trực tiếp; phiên này không sửa index.php.

Dockerfile đối chiếu: `source/upstream-safe-content/Dockerfile:2` dùng php:7.4-apache; dòng 6–8 COPY hai PHP và flag.txt, dòng 11–13 tạo templates_c/quyền www-data, dòng 20 đặt WorkingDir, dòng 23 chạy Apache. Tag chưa pin digest, upstream local còn thiếu flag.txt; chưa có bộ dựng sạch được xác minh. Quyền templates_c không phải quyền của /flag.txt hoặc /tmp. Không đọc nội dung flag trong phiên này.

## Entry point và route

Không có framework/router trong hai file PHP gốc đã đọc. Apache phục vụ file dưới /var/www/html.

| Route | Hành vi và căn cứ |
|---|---|
| `/`, `/index.php` | Entry PHP/form; HTML form method GET tại source/safe-content/index.php:76–79; nhánh xử lý tham số ở dòng 115–124. Route `/` đã kiểm tra, tên `/index.php` suy từ file được triển khai, chưa gửi riêng trong bộ kiểm tra mới. |
| `/?url=...` | GET query do PHP đưa vào $_GET; backend kiểm tra host, đọc/giải mã, có thể xử lý tiếp. |
| POST tới `/` | Nhánh GET bị bỏ qua; thử POST có query trong bộ mới trả 200, không thêm .tfc. Không kết luận POST được chặn bằng 405. |
| `/src.php` trên original | source/safe-content/src.php:4 hiển thị index.php rồi exit. Đã nhận HTTP 200 có hai tên hàm gốc. Đây là chức năng cung cấp source của challenge, không tự coi là lỗi ngoài ý đồ bài. |
| `/test-fixtures/*` trên patched | Tài nguyên phục vụ kiểm thử được bổ sung trong lab. Không phải route challenge nguyên bản. |
| `/index.php.save`, `/index.php.save.1` trên patched | File dự phòng nằm trong web root mount. Đã thử và nhận nguyên source qua HTTP, xem SC-F03. |

Chưa kiểm kê toàn bộ cấu hình Apache hoặc mọi alias; không suy ra rằng ngoài các route trên không tồn tại đường dẫn khác. Bản mount patched không chứa src.php trong danh sách file đã đọc; chưa gửi request để khẳng định status của route đó trên patched.

## Luồng dữ liệu gốc

```mermaid
flowchart TD
    A[GET query url] --> B[Host bằng chuỗi localhost?]
    B -->|Không| C[Trả form, bỏ qua xử lý]
    B -->|Có| D[file_get_contents URL gốc]
    D --> E[base64_decode không strict]
    E --> F[Kiểm tra truthiness]
    F -->|Truthy| G[Nối chuỗi echo và pipe base64]
    G --> H[exec gọi shell]
    H --> I[Tạo file tmp nhưng stdout cuối tới dev null]
```

1. **Input:** `source/safe-content/index.php:115–117`. GET có url được lấy trực tiếp; không kiểm tra kiểu trước parse_url trong bản gốc. Thuộc tính required ở form chỉ giúp nhập liệu trên trình duyệt, không thay kiểm tra server.
2. **Validation:** dòng 90–97. parse_url tách URL và so sánh chuỗi host với localhost. Không thấy ràng buộc scheme/port/path hoặc userinfo trong hàm. Không có bước phân giải rồi so IP.
3. **Đọc tài nguyên:** dòng 100–110. URL nguyên gốc được chuyển vào file_get_contents với HTTP timeout=5; @ ẩn warning của biểu thức, nhưng Exception vẫn có thể phát sinh. Không đặt giới hạn byte đọc hoặc cấu hình follow redirect rõ ràng trong bản gốc.
4. **Decode:** dòng 112. Base64 không strict và không phải biện pháp làm dữ liệu an toàn với shell.
5. **Gate:** dòng 122. Truthiness không phải validation nội dung; chuỗi "0" cũng falsy trong PHP. Chưa chạy riêng chuỗi 0 qua original trong phiên này.
6. **Sink:** dòng 123–124. Nội dung được ghép vào lệnh mà không có xử lý ranh giới shell; exec gọi chuỗi đó. Đường đi nguy hiểm xác định từ source; mức kiểm soát nội dung bởi người chỉ có quyền HTTP chưa được chứng minh đầy đủ.

Đầu vào query URL là dữ liệu người gọi điều khiển. Nội dung tài nguyên là giá trị thứ hai, phụ thuộc URL được chấp nhận và tài nguyên có sẵn/khả năng đưa dữ liệu vào. Quyền Docker đặt fixture không tương đương quyền người truy cập Web. Trong lab localhost của request tới server là host máy người học; localhost ở file_get_contents là môi trường mạng container.

## Luồng bản sửa

`patches/safe-content/index.php:91–105` kiểm tra kiểu chuỗi, scheme http, host localhost, port 80 và không user/pass. Dòng 111–113 đặt timeout và tắt follow redirect. Dòng 117 vẫn đọc bằng file_get_contents; dòng 122–125 strict decode và ném RuntimeException khi sai.

Dòng 135 chấp nhận nội dung khác chuỗi rỗng, nên "0" không bị bỏ qua. Dòng 136–138 tạo tên random và ghi Base64 bằng PHP, bỏ sink shell. Dòng 1 bật buffer; dòng 144–148 bắt Throwable, xóa output buffer, trả 500/thông báo chung và ghi lỗi log. Bộ hồi quy audit trước đã xác nhận chức năng HELLO_CTF/0 và xử lý lỗi trên code hiện tại.

## Các phát hiện và giới hạn chứng minh

### SC-F01 Chính sách URL của original cho phép file wrapper

- Vị trí: source/safe-content/index.php:90–97 và 107.
- Thuộc tính được đánh giá: chỉ so host không bảo đảm tài nguyên được đọc thuộc HTTP hoặc endpoint dự kiến.
- **Đã thực nghiệm:** SC-T04 đọc fixture file://localhost trong CLI; SC-T05 qua Web có tác dụng phụ với host localhost và không có với đối chứng 127.0.0.1.
- **Chưa chứng minh:** đọc nội dung file tùy ý ra HTTP, SSRF tới mục tiêu ngoài lab, đưa fixture từ xa hoặc truy cập bí mật. Dữ liệu thử được người vận hành đặt sẵn.
- Disposition: `reportable` cho thiếu ràng buộc scheme đã xác nhận trong lab; không gán nhãn arbitrary-file-exfiltration/RCE đã thành công. Confidence cao cho hành vi wrapper, trung bình cho tác động xa hơn vì thiếu mắt xích kiểm soát/đầu ra.

### SC-F02 Dữ liệu giải mã đi vào shell ở original

- Vị trí: source/safe-content/index.php:112, 120, 122–124.
- **Từ source:** nhánh đọc được ghép vào cú pháp shell và exec. Ranh giới cần chứng minh là dữ liệu nội dung trở thành cú pháp lệnh của người truy cập Web.
- **Đã thực nghiệm trước:** SC-T05 với chuỗi vô hại tạo file; SC-T06 xác nhận hai redirect làm file rỗng trong shell container.
- **Chưa thực hiện:** command injection, PoC điều khiển lệnh hoặc lấy flag. Không suy từ việc dùng exec rằng chuỗi khai thác qua HTTP đã hoàn thành.
- Disposition: `deferred` cho tuyên bố khai thác RCE hoàn chỉnh; confidence cao về source-to-sink, còn thiếu đường kiểm soát nội dung từ vị trí HTTP. Nếu chứng minh được, tác động có thể nghiêm trọng trong quyền tiến trình Web; chưa gán mức critical chỉ từ dòng code.
- Counterevidence/phòng vệ: bản sửa đã loại bỏ sink shell; không có exec trong file patched đang phân tích. Điều đó xử lý nguyên nhân cấu trúc tại sink, không chứng minh mọi vấn đề khác đã được vá.

### SC-F03 File dự phòng bản sửa bị phục vụ như source

- Vị trí gốc cấu hình: patches/safe-content/index.php.save, index.php.save.1 dưới thư mục mount /var/www/html. Dòng nội dung PHP cụ thể không gây lỗi; vị trí file và Apache phục vụ file mới là điều kiện.
- **Vừa xác minh:** GET hai đường dẫn trả HTTP 200, body chứa <?php và khớp byte-for-byte với file local, không phải HTML đã thực thi. Bằng chứng trong audit-gaps-20261119T061155940978Z.
- Người có thể truy cập listener local không cần quyền Docker để tải các route này. Không thử các máy khác; chỉ bind loopback.
- Disposition: `reportable` cho cấu hình lab/đóng gói, confidence cao. Ảnh hưởng được xác nhận là lộ source bản lưu; mức thấp trong bối cảnh loopback, chưa phát hiện bí mật hoặc chứng minh chiếm quyền. Không gọi /src.php có chủ đích của original là cùng một lỗi.
- Chưa sửa/xóa file. Hướng khắc phục: giữ backup ngoài web root hoặc deny phục vụ file dự phòng, rồi kiểm thử HTTP không trả nội dung PHP và chức năng vẫn đúng. Cần bảo toàn file lịch sử thay vì xóa tùy tiện.

### SC-F04 Không follow redirect nhưng vẫn xử lý body 302

- Vị trí: patches/safe-content/index.php:111–113, 117, 122–126 và 133–137; không kiểm tra HTTP status trước decode/ghi.
- **Vừa xác minh:** fixture có status 302, Location tới body khác và body hiện tại SEVMTE9fQ1RG. Khi fetch fixture qua form, ứng dụng trả 200, tạo đúng một .tfc chứa SEVMTE9fQ1RG. Không phải Base64 của REDIRECT_TARGET. Log có request nội bộ tới fixture 302 và không ghi request tới target trong khoảng thử.
- Kết luận: không tự đi theo Location trong phép thử, nhưng chấp nhận body của 302. Test redirect cũ trả 500 vì body sai Base64, không phải vì mọi 3xx bị chặn.
- Disposition: `deferred` cho một lỗ hổng an ninh độc lập vì chưa có tác động vượt chính sách URL; đây là khoảng trống hợp đồng xử lý HTTP cần quyết định. Nếu chính sách yêu cầu chỉ nhận 200/2xx, bản hiện tại chưa đáp ứng. Không gọi đây là redirect bypass/SSRF ngoài container.

### SC-F05 Các giới hạn chưa đo

Thiếu giới hạn đọc byte, endpoint/path và tổng số output là nhận xét từ source, không phải DoS đã thực nghiệm. Chỉ so file_put_contents với false chưa bao phủ ghi thiếu byte; chưa gây lỗi quyền/disk full. Timeout=5 đã có cấu hình nhưng chưa đo thời gian thực. Không thực hiện thử tải lớn, làm đầy đĩa hoặc thay quyền tài nguyên đang dùng.

Disposition: `deferred` cho các tác động chưa có bằng chứng; ưu tiên xác định yêu cầu chức năng và harness nhỏ tách biệt trước khi sửa/đánh giá.

## Kết luận cho báo cáo

SAFE_CONTENT hoạt động trong lab; phân tích xác định rõ input → validation → đọc → decode → sink và giới hạn quyền từng bước. Đã có chứng cứ wrapper, redirect stdout, chức năng bản sửa, lỗi chung và lộ source backup. Chưa hoàn thành challenge/flag hoặc clean build. Chi tiết request, response, log và cách tái lập ở [safe-content-testing.md](safe-content-testing.md). Không sửa Word/PDF trong phiên này; cập nhật nội dung sau dựa trên các kết luận đúng phạm vi trên.
