# Nguồn SAFE_CONTENT đã đối chiếu

Nguồn là https://github.com/thefewchosen/tfcctf-2024-challs/tree/3f4f4862557626a43e450e08ee107c83ac642df8/web/safe_content tại commit 3f4f4862557626a43e450e08ee107c83ac642df8. Đọc qua GitHub connector ngày 19/11/2026.

Đã lưu index.php, src.php và Dockerfile vào thư mục đối chiếu này. index.php và src.php khớp bản phục hồi local khi chuẩn hóa xuống dòng và bỏ khoảng trắng đầu/cuối toàn file. Byte của index.php chưa khớp tuyệt đối do cách xuống dòng/khoảng trắng. Không suy ra image local được build từ commit này chỉ dựa trên đối chiếu mã.

README gốc ghi safe_content tác giả skyv3il, mức Medium. PNGiphy cùng kho, tác giả Mtib, mức Hard.

Dockerfile dùng php:7.4-apache và COPY flag.txt tới /flag.txt. Thư mục đối chiếu hiện chưa có flag.txt. Chưa build lại từ bộ file này, chưa xác nhận flag của container local khớp dữ liệu trong kho công khai. Không chạy Dockerfile thiếu dữ liệu rồi kết luận đã tái hiện.
