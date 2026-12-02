# Phân hệ đóng học phí iBanking theo kiến trúc Microservices

Đồ án giữa kỳ môn Kiến trúc Hướng Dịch vụ (504070), học kỳ 1 năm học 2026-2027, Khoa Công nghệ Thông tin, Trường Đại học Tôn Đức Thắng.

## 1. Thông tin nhóm

Nhóm 11. Giảng viên hướng dẫn: Dương Hữu Phúc.

| STT | Họ và tên | MSSV |
|:-:|---|---|
| 1 | Lê Nam Giang | 523H0020 |
| 2 | Nguyễn Gia Nhật Khánh | 523H0149 |
| 3 | Nguyễn Hoàng Thanh Minh | 519H0194 |

## Cài đặt và khởi chạy

Mở Docker Desktop (hoặc Docker Engine với Compose v2). Mở Terminal trong thư mục vừa giải nén và chạy `bash setup.sh`. Trên Windows, chạy lệnh trong Git Bash hoặc WSL. Lần đầu cần có mạng để tải các image.

## Thanh toán thử

1. Mở http://localhost:3000 và đăng nhập bằng `minhnguyen` / `123456`.
2. Thông tin người nộp tiền (họ tên, số điện thoại, email) được lấy từ tài khoản đang đăng nhập và không sửa được.
3. Nhập MSSV `522H0001`, bấm **Tra cứu**. Hệ thống hiện tên sinh viên và số tiền cần đóng.
4. Đánh dấu đồng ý điều khoản rồi bấm **Xác nhận giao dịch**. Nút này chỉ bật khi khoản học phí chưa đóng và số dư đủ để thanh toán.
5. Mở MailHog (http://localhost:8025), lấy mã OTP 6 chữ số trong email vừa nhận, nhập vào hộp thoại OTP và bấm **Xác nhận**. Mã có hiệu lực 5 phút; bấm **Gửi lại mã** thì mã cũ mất hiệu lực.
6. Hệ thống hiển thị kết quả giao dịch và số dư mới; email biên lai được gửi về MailHog.
7. Tab **Lịch sử giao dịch** hiển thị các giao dịch đã thực hiện và biến động số dư.

Dừng hệ thống bằng `docker compose stop`. Chạy lại bằng `docker compose up -d --wait`. Hai lệnh này giữ nguyên dữ liệu.

Báo cáo và slide thuyết trình nằm trong thư mục `docs/`.
