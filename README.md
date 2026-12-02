# Phân hệ đóng học phí iBanking theo kiến trúc Microservices

Đồ án giữa kỳ môn Kiến trúc Hướng Dịch vụ (504070), học kỳ 1 năm học 2026-2027, Khoa Công nghệ Thông tin, Trường Đại học Tôn Đức Thắng.

## 1. Thông tin nhóm

Nhóm 11. Giảng viên hướng dẫn: Dương Hữu Phúc.

| STT | Họ và tên | MSSV |
|:-:|---|---|
| 1 | Lê Nam Giang | 523H0020 |
| 2 | Nguyễn Gia Nhật Khánh | 523H0149 |
| 3 | Nguyễn Hoàng Thanh Minh | 519H0194 |

## 2. Giới thiệu

Hệ thống mô phỏng chức năng đóng học phí trong ứng dụng iBanking. Người dùng đăng nhập bằng username/password, nhập MSSV để tra cứu học phí, xác nhận giao dịch rồi nhập mã OTP được gửi qua email. Khi OTP hợp lệ, hệ thống trừ số dư, gạch nợ học phí, lưu lịch sử giao dịch và gửi email xác nhận cho người nộp tiền.

Các điểm chính của hệ thống:

- 6 microservice và 1 API Gateway, mỗi service có database riêng.
- Luồng thanh toán đi qua nhiều service được điều phối theo mô hình saga: nếu một bước lỗi thì chạy bước bù trừ (hoàn tiền). Giao dịch bị treo giữa chừng được job đối soát xử lý lại.
- Hai tình huống đồng thời của đề bài được xử lý bằng khoá dòng (`SELECT ... FOR UPDATE`) kết hợp ràng buộc trong database.
- OTP 6 chữ số gắn với một giao dịch, hiệu lực 5 phút, chỉ dùng được một lần, bị khoá sau 5 lần nhập sai.
- Có unit test, integration/E2E test, concurrency test và distributed tracing (OpenTelemetry, Jaeger).

## 3. Công nghệ sử dụng

| Thành phần | Công nghệ |
|---|---|
| Backend | Python 3.11, FastAPI, SQLAlchemy 2, Pydantic 2 |
| Cơ sở dữ liệu | PostgreSQL 16 |
| Giao diện | HTML, CSS, JavaScript thuần, chạy trên nginx |
| Email | SMTP, dùng MailHog để nhận email khi chạy thử |
| Tracing | OpenTelemetry, Jaeger |
| Triển khai | Docker, Docker Compose |
| Kiểm thử | pytest, httpx |

## 4. Kiến trúc hệ thống

```mermaid
flowchart LR
    W["Web App<br/>:3000"] --> G["API Gateway<br/>:8080"]
    G --> A["auth<br/>:8001"] & B["account<br/>:8002"] & T["tuition<br/>:8003"] & P["payment<br/>:8004"]
    P --> B & T & O["otp<br/>:8005"] & N["notification<br/>:8006"]
    O --> N --> M["MailHog<br/>:8025"]
    A --- DB[("PostgreSQL<br/>6 database riêng")]
    B --- DB
    T --- DB
    P --- DB
    O --- DB
    N --- DB
```

| Service | Cổng | Trách nhiệm | Database |
|---|---|---|---|
| api-gateway | 8080 | Điểm vào duy nhất: định tuyến, xác thực JWT, chặn `/internal/*`, gắn request id | Không có |
| auth-service | 8001 | Đăng nhập (mật khẩu băm bcrypt), phát hành JWT, thông tin người dùng | `authdb` |
| account-service | 8002 | Số dư, trừ/hoàn tiền có khoá dòng, sổ cái giao dịch | `accountdb` |
| tuition-service | 8003 | Sinh viên, khoản học phí, tra cứu theo MSSV, gạch nợ | `tuitiondb` |
| payment-service | 8004 | Điều phối saga: OTP, trừ tiền, gạch nợ, biên lai, bù trừ khi lỗi, job đối soát | `paymentdb` |
| otp-service | 8005 | Sinh và xác thực OTP: không trùng, hạn 5 phút, dùng một lần | `otpdb` |
| notification-service | 8006 | Gửi email qua SMTP (OTP và biên lai) | `notificationdb` |

Trình duyệt chỉ gọi tới nginx (cổng 3000). nginx chuyển các request `/api` sang API Gateway nên web và API cùng origin. Gateway kiểm tra JWT rồi chuyển tiếp request tới service tương ứng. `payment-service` gọi các service còn lại qua REST, dùng các endpoint `/internal/*` được bảo vệ bằng internal token. Sơ đồ kiến trúc và phần giải thích chi tiết nằm ở `docs/02-kien-truc-microservices.md`.

## 5. Cấu trúc thư mục

```
.
├── docker-compose.yml         # 11 container: 7 service, PostgreSQL, MailHog, Jaeger, web
├── setup.sh                   # cài đặt và khởi chạy bằng một lệnh
├── .env.example               # cấu hình mẫu
├── pytest.ini                 # cấu hình pytest
├── db/init/                   # SQL tạo 6 database
├── services/
│   ├── Dockerfile             # dùng chung cho mọi service (chọn service bằng build-arg SERVICE)
│   ├── requirements.txt
│   ├── common/                # mã dùng chung: cấu hình, DB, lỗi, gọi HTTP nội bộ, JWT, logging/tracing
│   ├── api-gateway/
│   ├── auth-service/
│   ├── account-service/
│   ├── tuition-service/
│   ├── payment-service/
│   ├── otp-service/
│   └── notification-service/
├── web/
│   ├── nginx.conf             # phục vụ file tĩnh và proxy /api sang gateway
│   └── html/                  # index.html, styles.css, app.js
├── scripts/seed_demo.py       # tạo thêm lịch sử giao dịch mẫu
├── tests/                     # integration/E2E, concurrency, recovery test
│   └── unit/                  # unit test, không cần Docker
└── docs/                      # tài liệu thiết kế, báo cáo, slide, minh chứng kiểm thử
```

Mỗi service nằm trong `services/<tên-service>/app/` gồm `main.py` (API), `models.py` (bảng dữ liệu), `schemas.py` (request/response) và `seed.py` (dữ liệu mẫu) tuỳ service.

## 6. Cài đặt và khởi chạy

### 6.1. Yêu cầu

- Docker Desktop (hoặc Docker Engine) có Docker Compose v2.
- Khoảng 3 GB RAM trống cho 11 container.
- Python 3.11 nếu muốn chạy test tự động (không cần để chạy hệ thống).
- Các cổng còn trống: `3000`, `8080`, `8001`-`8006`, `5433`, `1025`, `8025`, `16686`.

### 6.2. Cách 1: chạy bằng script

Giải nén file nộp, mở Terminal tại thư mục dự án rồi chạy:

```bash
bash setup.sh
```

Script lần lượt:

1. Kiểm tra Docker (trên macOS tự mở Docker Desktop nếu đang tắt).
2. Tạo file `.env` từ `.env.example` nếu chưa có.
3. Build 7 image, khởi chạy 11 container và chờ đến khi tất cả sẵn sàng.
4. Nếu máy có Python 3.11 trở lên: tạo môi trường `.venv`, cài thư viện kiểm thử và tạo thêm lịch sử giao dịch mẫu.

Lần chạy đầu cần mạng để tải image và thư viện, mất khoảng 2-4 phút. Trên Windows, chạy lệnh trong Git Bash hoặc WSL.

### 6.3. Cách 2: chạy bằng Docker Compose

```bash
cp .env.example .env
docker compose up -d --build --wait
```

Bước tạo `.env` có thể bỏ qua vì mọi biến đều có giá trị mặc định. Kiểm tra hệ thống sau khi chạy:

```bash
docker compose ps
curl -s http://localhost:8080/health/services
```

Hệ thống sẵn sàng khi tất cả service đều `UP`:

```json
{"status":"UP","services":{"auth-service":"UP","account-service":"UP","tuition-service":"UP","payment-service":"UP","otp-service":"UP","notification-service":"UP"}}
```

### 6.4. Cấu hình

Các biến môi trường đặt trong file `.env` (xem mẫu ở `.env.example`):

| Biến | Mặc định | Ý nghĩa |
|---|---|---|
| `POSTGRES_USER`, `POSTGRES_PASSWORD` | `ibanking`, `ibanking` | Tài khoản PostgreSQL |
| `JWT_SECRET` | `tdtu-soa-midterm-jwt-secret` | Khoá ký JWT |
| `JWT_EXPIRES_MIN` | `60` | Thời hạn access token (phút) |
| `INTERNAL_TOKEN` | `tdtu-soa-internal-token` | Token cho lời gọi giữa các service |
| `OTP_TTL_SECONDS` | `300` | Thời hạn OTP, 5 phút theo đề bài |
| `OTP_MAX_ATTEMPTS` | `5` | Số lần nhập sai OTP tối đa |
| `LOCK_HOLD_MS` | `150` | Giữ khoá lâu hơn một chút để dễ quan sát tranh chấp khi demo; đặt `0` khi đo hiệu năng |
| `RECONCILE_INTERVAL_SECONDS` | `30` | Chu kỳ chạy job đối soát (giây) |
| `RECONCILE_STUCK_AFTER_SECONDS` | `60` | Giao dịch ở trạng thái PROCESSING lâu hơn mức này thì được đối soát |
| `SMTP_HOST`, `SMTP_PORT` | `mailhog`, `1025` | Máy chủ gửi email; đổi sang SMTP thật nếu muốn gửi email ra ngoài |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | `http://jaeger:4318` | Địa chỉ nhận trace của Jaeger |

Sau khi sửa `.env`, chạy lại `docker compose up -d --wait` để áp dụng.

### 6.5. Địa chỉ truy cập

| Thành phần | Địa chỉ |
|---|---|
| Giao diện web | http://localhost:3000 |
| API Gateway (Swagger) | http://localhost:8080/docs |
| Swagger của từng service | http://localhost:8001/docs đến http://localhost:8006/docs |
| MailHog (xem email OTP và biên lai) | http://localhost:8025 |
| Jaeger (xem trace) | http://localhost:16686 |
| PostgreSQL | `localhost:5433`, user/password `ibanking` |

Để thử các API cần đăng nhập trên Swagger: gọi `POST /api/v1/auth/login` ở Swagger của auth-service (http://localhost:8001/docs) để lấy `access_token`, sau đó mở Swagger của service cần thử (ví dụ payment-service ở http://localhost:8004/docs), bấm **Authorize** và nhập `Bearer <access_token>`.

### 6.6. Dừng và khởi động lại

```bash
docker compose stop                       # dừng, giữ nguyên dữ liệu
docker compose up -d --wait               # chạy lại
docker compose logs -f payment-service    # xem log của một service
docker compose down -v                    # xoá container và toàn bộ dữ liệu
```

`docker compose down -v` xoá luôn database. Lần chạy sau hệ thống tự nạp lại dữ liệu mẫu ban đầu, dùng khi muốn đưa dữ liệu về trạng thái gốc.

## 7. Hướng dẫn sử dụng

### 7.1. Dữ liệu mẫu

Tài khoản đăng nhập, mật khẩu chung `123456`:

| Username | Số dư ban đầu | Ghi chú |
|---|---|---|
| `minhnguyen` | 50.000.000 đ | Tài khoản chính để demo |
| `thuha` | 20.000.000 đ | Dùng cùng `minhnguyen` khi demo hai người đóng một khoản học phí |
| `quocbao` | 15.000.000 đ | |
| `itdu` | 1.000.000 đ | Số dư thấp, dùng để thử trường hợp không đủ tiền |

Ngoài ra còn 6 tài khoản phụ (`ngoclan`, `ducthinh`, `hoangyen`, `giahan`, `tuananh`, `camtu`) dùng để tạo sẵn lịch sử giao dịch.

MSSV dùng để tra cứu:

| MSSV | Học phí | Trạng thái |
|---|---|---|
| `522H0001` | 9.500.000 đ | Chưa đóng |
| `522H0002` | 8.750.000 đ | Chưa đóng |
| `522H0003` | 10.200.000 đ | Chưa đóng |
| `522H0004` | 7.300.000 đ | Đã đóng |
| `522H0005` | 11.000.000 đ | Chưa đóng |

Danh sách đầy đủ ở `docs/05-huong-dan-su-dung-va-demo.md`. Số dư và trạng thái học phí sẽ thay đổi sau khi demo hoặc chạy test.

### 7.2. Thanh toán học phí

1. Mở http://localhost:3000 và đăng nhập bằng `minhnguyen` / `123456`.
2. Thông tin người nộp tiền (họ tên, số điện thoại, email) được lấy từ tài khoản đang đăng nhập và không sửa được.
3. Nhập MSSV `522H0001`, bấm **Tra cứu**. Hệ thống hiện tên sinh viên và số tiền cần đóng.
4. Đánh dấu đồng ý điều khoản rồi bấm **Xác nhận giao dịch**. Nút này chỉ bật khi khoản học phí chưa đóng và số dư đủ để thanh toán.
5. Mở MailHog (http://localhost:8025), lấy mã OTP 6 chữ số trong email vừa nhận, nhập vào hộp thoại OTP và bấm **Xác nhận**. Mã có hiệu lực 5 phút; bấm **Gửi lại mã** thì mã cũ mất hiệu lực.
6. Hệ thống hiển thị kết quả giao dịch và số dư mới; email biên lai được gửi về MailHog.
7. Tab **Lịch sử giao dịch** hiển thị các giao dịch đã thực hiện và biến động số dư.

Kịch bản demo đầy đủ, gồm các trường hợp lỗi (OTP sai, học phí đã đóng, không đủ số dư) và hai tình huống đồng thời, nằm ở `docs/05-huong-dan-su-dung-va-demo.md`.

## 8. Kiểm thử tự động

### 8.1. Cài môi trường test

Nếu đã chạy `setup.sh` trên máy có Python 3.11 thì `.venv` đã có sẵn, bỏ qua bước này.

```bash
python3.11 -m venv .venv
.venv/bin/python -m pip install -r tests/requirements.txt
```

Trên Windows, thay `.venv/bin/python` bằng `.venv\Scripts\python`.

### 8.2. Chạy test

```bash
.venv/bin/python -m pytest tests/unit -v
.venv/bin/python -m pytest -v
.venv/bin/python -m pytest tests/test_03_concurrency.py -v
```

Lệnh thứ nhất chỉ chạy unit test, không cần Docker. Lệnh thứ hai chạy toàn bộ test và cần hệ thống đang chạy. Lệnh thứ ba chạy riêng hai tình huống đồng thời của đề bài.

| File | Nội dung | Số test |
|---|---|:-:|
| `tests/unit/` | Logic OTP, JWT, template email, quyết định đối soát, tracing | 42 |
| `tests/test_01_payment_flow.py` | Đăng nhập, phân quyền, tra cứu, luồng thanh toán đầu-cuối, thiếu số dư, học phí đã đóng, idempotency | 11 |
| `tests/test_02_otp.py` | OTP sai, dùng một lần, gắn đúng giao dịch, gửi lại mã, khoá sau 5 lần sai, hết hạn | 7 |
| `tests/test_03_concurrency.py` | Nhiều giao dịch trên một tài khoản, nhiều tài khoản cùng đóng một khoản học phí, xác nhận trùng lặp | 3 |
| `tests/test_04_reconciliation.py` | Job đối soát: phục hồi giao dịch treo, hoàn tiền, khoá dòng, nhiều worker chạy song song | 15 |
| `tests/test_05_tracing.py` | Trace xuyên các service trên Jaeger | 1 |
| `tests/test_06_saga_recovery.py` | Mất phản hồi sau khi service khác đã commit, service phụ thuộc lỗi rồi phục hồi | 5 |
| `tests/test_07_migration_and_idempotency.py` | Nâng cấp schema database và idempotency của sổ cái | 5 |

Lưu ý khi chạy test:

- Integration test gọi hệ thống qua API Gateway như một client thật và đọc mã OTP từ MailHog, nên phải chạy `docker compose up -d --wait` trước.
- Các test dùng chung tài khoản demo nên không chạy nhiều lượt test cùng lúc, và không vừa chạy test vừa thao tác trên giao diện. Test làm thay đổi số dư của tài khoản demo.
- Test OTP hết hạn (`test_otp_het_han_bi_tu_choi`) được bỏ qua ở cấu hình mặc định vì phải chờ đủ 5 phút. Muốn chạy riêng thì tạm giảm thời hạn OTP, chạy test, rồi trả lại cấu hình cũ:

```bash
OTP_TTL_SECONDS=8 docker compose up -d --no-deps --wait otp-service
OTP_TTL_SECONDS=8 .venv/bin/python -m pytest tests/test_02_otp.py::test_otp_het_han_bi_tu_choi -v
docker compose up -d --no-deps --wait otp-service
```

### 8.3. Kết quả

Lượt chạy ghi trong báo cáo (14/09/2026): 88 passed, 1 skipped. Test OTP hết hạn chạy riêng với thời hạn 8 giây: 1 passed. File JUnit XML của hai lượt chạy nằm trong `docs/report-assets/`.

Kiểm tra lại trên chính bản nộp này (03/12/2026): giải nén vào thư mục mới, chạy `bash setup.sh` rồi chạy toàn bộ test, kết quả 88 passed, 1 skipped trong 45 giây; test OTP hết hạn chạy riêng: 1 passed.

## 9. Xem dữ liệu trong PostgreSQL

Mở `psql` có sẵn trong container, không cần cài PostgreSQL trên máy:

```bash
docker compose exec postgres psql -U ibanking -d tuitiondb
```

Một số lệnh trong `psql`:

```sql
\dt
SELECT student_code, amount, status FROM tuition_fees ORDER BY student_code;
\q
```

Có thể kết nối bằng DBeaver hoặc pgAdmin: host `localhost`, port `5433`, database `postgres`, user/password `ibanking` (bật tuỳ chọn hiển thị tất cả database).

| Database | Bảng chính |
|---|---|
| `authdb` | `users` |
| `accountdb` | `accounts`, `ledger_entries` |
| `tuitiondb` | `students`, `tuition_fees` |
| `paymentdb` | `payments`, `payment_events` |
| `otpdb` | `otp_codes` |
| `notificationdb` | `email_logs` |

## 10. Tài liệu kèm theo

| Tài liệu | Nội dung |
|---|---|
| `docs/01-phan-tich-nghiep-vu.md` | Use Case Diagram, đặc tả use case, sơ đồ trạng thái, ERD, ràng buộc dữ liệu |
| `docs/02-kien-truc-microservices.md` | Microservices Architecture Diagram, trách nhiệm từng service, cách giao tiếp, sequence diagram |
| `docs/03-thiet-ke-rest-api.md` | Thiết kế REST API: URI, method, request/response, status code, mã lỗi |
| `docs/04-transaction-concurrency.md` | Transaction, saga bù trừ, khoá dòng, hai tình huống đồng thời, job đối soát |
| `docs/05-huong-dan-su-dung-va-demo.md` | Dữ liệu mẫu, hướng dẫn sử dụng, kịch bản demo, câu hỏi thường gặp |
| `docs/BaoCao.docx`, `docs/BaoCao.pdf` | Báo cáo đồ án |
| `docs/Slide.pptx` | Slide thuyết trình |
| `docs/report-assets/` | Ảnh minh hoạ và kết quả chạy test |

## 11. Đối chiếu với yêu cầu đề bài

| Yêu cầu | Cách hiện thực | Kiểm chứng |
|---|---|---|
| Đăng nhập bằng username/password | `auth-service`, bcrypt và JWT | `test_login_*` |
| Quản lý họ tên, SĐT, email, số dư, lịch sử giao dịch | `auth-service` và `account-service` | Giao diện, `test_luong_thanh_toan_*` |
| Tra cứu học phí theo MSSV | `GET /api/v1/tuitions/{mssv}` | `test_tra_cuu_*` |
| Chỉ thanh toán toàn bộ học phí | API không nhận số tiền, luôn lấy đúng số tiền của khoản học phí | `docs/03` |
| Số dư phải lớn hơn hoặc bằng số tiền | Kiểm tra lúc tạo giao dịch và kiểm tra lại khi trừ tiền (trong khoá) | `test_khong_du_so_du_*` |
| OTP gửi qua email, hiệu lực 5 phút | `otp-service`, `notification-service`, SMTP | `test_otp_co_han_dung_5_phut` |
| OTP gắn giao dịch, dùng một lần, không trùng | Partial unique index, chuyển `ACTIVE` sang `USED` trong khoá | `test_otp_chi_dung_duoc_mot_lan`, `test_otp_gan_voi_dung_mot_giao_dich` |
| Kiểm tra lại dữ liệu trước khi trừ tiền | `SELECT ... FOR UPDATE` rồi mới so sánh số dư | `docs/04` mục 4.2 |
| Không chi tiêu vượt số dư khi có giao dịch đồng thời | Khoá dòng tài khoản và `CHECK (balance >= 0)` | `test_51_nhieu_giao_dich_tren_cung_mot_tai_khoan` |
| Một khoản học phí chỉ được thanh toán thành công một lần | Khoá dòng học phí, partial unique index, hoàn tiền cho giao dịch thua | `test_52_nhieu_tai_khoan_thanh_toan_cung_mot_hoc_phi` |
| Số dư, học phí, lịch sử giao dịch nhất quán | Transaction cục bộ trong từng service và saga có bù trừ | `docs/04`, tab lịch sử trên giao diện |
| REST API đầy đủ | 11 API nghiệp vụ, 3 endpoint hệ thống, 14 API nội bộ; tài liệu OpenAPI sinh tự động | `docs/03`, Swagger |
| Database phù hợp | PostgreSQL, 6 database riêng, có constraint | `docs/01` mục 1.4 |
| Kiến trúc Microservices | 6 service và API Gateway, mỗi service một container và database riêng | `docs/02` |
| Web Application | HTML/CSS/JavaScript gọi API thật qua gateway | http://localhost:3000 |
| Tài liệu cài đặt, khởi chạy, sử dụng | README này và 5 tài liệu trong `docs/` | Mục 6 và 7 |

Phần mở rộng thêm: API Gateway, idempotency cho các thao tác tiền, saga có bù trừ và job đối soát giao dịch treo, OpenTelemetry/Jaeger và log JSON có request id, tài liệu OpenAPI, unit/integration/E2E/concurrency/recovery test, Docker Compose có health check.

Hạn chế: Jaeger lưu trace trong bộ nhớ nên mất khi khởi động lại; hệ thống chưa dùng message broker hay outbox; các giới hạn của job đối soát và khoá trong saga được trình bày ở `docs/04` mục 4.7.

## 12. Xử lý sự cố

| Hiện tượng | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| `port is already allocated` | Cổng đang bị chương trình khác dùng | Tắt chương trình đó hoặc đổi cổng host trong `docker-compose.yml` |
| Service ở trạng thái `unhealthy` khi mới khởi động | PostgreSQL chưa sẵn sàng | Chờ thêm khoảng 30 giây, xem `docker compose logs <tên-service>` |
| Không thấy email OTP | MailHog hoặc notification-service chưa chạy | `docker compose ps mailhog`, `docker compose logs notification-service` |
| Đăng nhập báo lỗi kết nối | API Gateway chưa chạy | `curl http://localhost:8080/health` |
| Test báo hệ thống chưa sẵn sàng | Chưa khởi động Docker Compose | `docker compose up -d --wait` rồi chạy lại test |
| `./setup.sh: Permission denied` | File mất quyền thực thi khi giải nén | Chạy `bash setup.sh` |
| Muốn quay về dữ liệu mẫu ban đầu | Dữ liệu đã thay đổi sau khi demo hoặc chạy test | `docker compose down -v` rồi `docker compose up -d --wait` |
