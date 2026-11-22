# Kiểm thử SAFE_CONTENT

Ngày 19/11/2026. Phạm vi chỉ hai container ctf-safe-content và ctf-safe-content-patched cùng loopback 18080/18081. Không dùng API DeepSeek, mục tiêu công cộng, tài khoản hoặc dữ liệu bên thứ ba. Các phép thử mới do trợ lý chạy, không ghi thành sinh viên tự thực hiện.

## Điều kiện và tái lập

Ubuntu WSL, user ducanh, project `/home/ducanh/ctf-web-project`. Hai container đang chạy; không dựng lại hoặc thay cấu hình. Source original không mount; patched mount patches/safe-content read-only. Đã đọc audit và không chạy lại SC-T01–06 trong phiên này.

```bash
cd /home/ducanh/ctf-web-project
docker ps --filter name=ctf-safe-content
python3 tools/safe-content/check-audit-gaps.py
```

Script chỉ dùng Python standard library và Docker CLI có sẵn. Client HTTP tắt proxy môi trường và không tự follow redirect. Nó tạo thư mục bằng chứng mới theo UTC/microsecond, không ghi đè lần trước. Mỗi case lưu request mô tả, response headers/body và snapshot /tmp/*.tfc trước/sau; lỗi của một case được ghi rồi tiếp tục case độc lập tiếp theo. Log Docker chỉ lấy từ thời điểm bắt đầu bộ thử.

Chạy lại có thể tạo thêm một output .tfc bình thường; không xóa output lịch sử. Không chạy đồng thời thao tác form hoặc script khác nếu muốn diễn giải số file mới chính xác.

## Fixture bổ sung

Đặt riêng trong patches/safe-content/test-fixtures/, bind mount đã có làm chúng khả dụng ở container patched. Không copy vào original hoặc sửa index.php.

| File | Dữ liệu/hành vi |
|---|---|
| audit-empty.php | HTTP 200, body rỗng |
| audit-invalid.php | HTTP 200, body %%%NOT_BASE64%%% |
| audit-redirect-valid.php | HTTP 302, Location /test-fixtures/audit-redirect-target.php; body Base64 HELLO_CTF |
| audit-redirect-target.php | Nếu được gọi sẽ trả Base64 REDIRECT_TARGET, khác body 302 |

Chúng là công cụ quan sát của lab, không phải endpoint/source original. Không suy từ fixture cài bằng quyền project/Docker rằng người chỉ dùng Web có thể tự thêm tài nguyên như vậy.

## Bằng chứng mới

Thư mục: `evidence/safe-content/audit-gaps-20261119T061155940978Z/`.

- `result.json`: 8 quan sát, status, byte count, hash response, snapshot trước/sau, output mới và hash index.php hai container.
- `<case>-request.txt`: mô tả request tái hiện, không phải raw packet capture. Query mã hóa bằng urllib.parse.urlencode.
- `<case>-headers.txt`, `<case>-body.html`: bytes response thực tế; phần mở rộng .html chỉ là tên lưu, có file thực tế chứa PHP source.
- `fetch-302-valid-body-output.b64`: file output đọc bằng quyền quản trị để kiểm chứng dữ liệu đã lưu, không phải khả năng đọc file qua Web.
- `ctf-safe-content-log.txt`, `ctf-safe-content-patched-log.txt`: access/error log của hai container từ lúc bắt đầu.

## Kết quả 8 trường hợp mới

| Case | Request chính | HTTP | File mới | Kết luận |
|---|---|---|---|---|
| empty | GET /?url=http://localhost/test-fixtures/audit-empty.php | 200 | 0 | Nội dung giải mã rỗng được bỏ qua |
| invalid-base64 | GET /?url=http://localhost/test-fixtures/audit-invalid.php | 500 | 0 | Strict decode dẫn đến thông báo chung; không lộ stack/path trong response |
| direct-302 | GET /test-fixtures/audit-redirect-valid.php | 302 | 0 | Fixture thật sự trả Location và body SEVMTE9fQ1RG |
| fetch-302-valid-body | GET /?url=http://localhost/test-fixtures/audit-redirect-valid.php | 200 | 1 | Output chính xác SEVMTE9fQ1RG; body 302 được xử lý |
| backup-save | GET /index.php.save | 200 | 0 | Body khớp toàn bộ source backup local |
| backup-save-1 | GET /index.php.save.1 | 200 | 0 | Body khớp toàn bộ source backup local |
| original-source-route | GET /src.php trên 18080 | 200 | 0 | Có source highlight của hai hàm; route có chủ đích |
| original-post-no-processing | POST /?url=file://localhost/tmp/ctf-sc-t04-hello.b64 trên 18080 | 200 | 0 | Method gate bỏ qua xử lý; không phải response 405 |

Trong bảng, query được viết dạng dễ đọc; file request.txt chứa giá trị URL-encoded thực tế mà client dùng. Bộ thử báo `all_observations_match=true`. **MATCH nghĩa là quan sát khớp dự đoán, không nghĩa mọi hành vi đều an toàn**: hai case backup MATCH chính là chứng cứ lộ source.

Hash index.php trước và sau ở hai container không đổi:

- Original: d6d814cff16e74d32702c705267a6ad0516ad05ea8fc8422dcb8433d0e72e355.
- Patched: 4ce1fd1ef0844494b829261bc86e95c284857eee34a059575cf86c47dbb41fa3.

## Đối chiếu log

Log patched ghi request nội bộ từ 127.0.0.1 đến audit-empty.php/audit-invalid.php, tương ứng request ngoài tới form. Lỗi Invalid Base64 content xuất hiện trong error log server, trong khi response client 500 chỉ thông báo chung. Điều này phù hợp mục tiêu giữ chi tiết ở server, không phải không ghi lỗi.

Với 302, log có một GET trực tiếp fixture và một GET nội bộ từ PHP tới chính fixture. Không thấy GET audit-redirect-target.php trong khoảng log lưu. Kết hợp output HELLO_CTF khác REDIRECT_TARGET, bằng chứng hỗ trợ không follow Location trong case này. Không suy ra từ việc không có một dòng log rằng mọi hệ thống logging/redirect đều được kiểm tra.

Hai GET file backup trả 200 trong access log, đồng thời byte comparison khớp file local. Không thử thực thi code trong file backup hoặc tìm secret; tác động quan sát là lấy được source trong lab.

## Các kết quả đã có được sử dụng, không chạy lại

| Bằng chứng | Ý nghĩa |
|---|---|
| session-01/SC_T01–03 và notes | HTTP/hostname/Base64 nền tảng |
| session-02/SC_T04_observer.txt; session-20261119/SC_T04_student-run.txt | Đọc/giải mã fixture qua CLI |
| sc-t05-20261119T032705-1458/ | Đối chứng Web original; .tfc rỗng |
| sc-t06-20261119T041558-9070/result.txt | Một redirect 17 bytes, hai redirect 0 bytes |
| patch-web-20261119T043830-11388/result.txt | Bản sửa lưu HELLO_CTF chính xác qua HTTP |
| patch-error-20261119T054252-16047/result.txt | Lỗi cấp request 500 chung sau sửa |
| local-check-20261119T060335379362Z/result.json | 7/7 hồi quy: trang chủ, chặn file/array, HELLO_CTF/0 và lỗi |

Các đường dẫn trong bảng nằm dưới evidence/safe-content/. `notes/progress.md` ghi người thực hiện theo từng lần; không coi tất cả lần chạy là do cùng một người.

## Chưa làm và không được kết luận

- Không command injection, không đọc/lấy flag, không xác nhận chuỗi giải complete.
- Không thử tài nguyên mạng ngoài lab, không làm đầy disk hoặc tải lớn, không đổi quyền /tmp.
- Chưa kiểm tra timeout, partial write, lỗi ghi hoặc giới hạn dung lượng. Chưa vá các file dự phòng hoặc chính sách HTTP status trong phiên này.
- Không gặp từ chối do chính sách an toàn trong các phép thử đã chạy. WSL trước đó cần quyền ngoài sandbox là giới hạn môi trường, không ghi thành lệnh khai thác bị chặn.
- Không render hoặc sửa báo cáo Word/PDF. Hai tài liệu Markdown này là căn cứ cập nhật báo cáo, không thay bằng chứng sinh viên tự giải thích/tái hiện.
