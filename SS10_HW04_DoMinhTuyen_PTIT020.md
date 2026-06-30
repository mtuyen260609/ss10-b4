# Bài 4: Xây Dựng Yêu Cầu Phi Chức Năng (NFR)

## 1. Prompt thiết kế cho Antigravity

```text
# Vai trò (Role)
Act as a Senior Solution Architect và System Analyst có kinh nghiệm xây dựng tài liệu Software Requirement Specification (SRS) theo chuẩn IEEE cho các hệ thống Spring Boot sử dụng MySQL và JWT Authentication.

# Mục tiêu (Objective)
Xây dựng phần Non-Functional Requirements (NFR) cho hệ thống Guai-api nhằm đảm bảo hệ thống đáp ứng các yêu cầu về hiệu năng, khả năng mở rộng và bảo mật khi phục vụ lượng truy cập lớn.

# Ngữ cảnh (Context)
Guai-api là hệ thống Web API phát triển bằng Spring Boot.
Hệ thống sử dụng:
- MySQL làm cơ sở dữ liệu.
- JWT để xác thực người dùng.
- RESTful API.
- Các endpoint tra cứu sản phẩm được sử dụng với tần suất cao.
Khách hàng mong muốn hệ thống hoạt động ổn định trong các đợt traffic lớn.

# Ràng buộc (Constraints)
Phải xây dựng các yêu cầu phi chức năng có chỉ tiêu kỹ thuật rõ ràng cho các nội dung sau:

1. Response Time
- Đề xuất thời gian phản hồi tối đa cho các endpoint tra cứu sản phẩm.
- Xác định ngưỡng hiệu năng chấp nhận được khi số lượng người dùng tăng cao.

2. Database Performance
- Đề xuất chiến lược tối ưu MySQL.
- Đưa ra các cột cần tạo Index.
- Giải thích lợi ích của chiến lược Indexing đối với hiệu năng truy vấn.

3. JWT Security
- Đề xuất yêu cầu về thời gian xử lý khi cấp phát và xác thực JWT.
- Đưa ra yêu cầu về bảo mật token.
- Đề xuất thời gian hết hạn token phù hợp.
- Đề xuất các biện pháp bảo vệ chống giả mạo và đánh cắp JWT.

Các yêu cầu phải có chỉ số định lượng, rõ ràng và có thể kiểm thử.

# Định dạng (Format)
Xuất kết quả bằng bảng Markdown gồm các cột:
- ID
- Category
- Non-Functional Requirement
- Technical Metric
- Acceptance Criteria
```

---

## 2. Bảng NFR do AI sinh ra

# Tài Liệu Đặc Tả Yêu Cầu Phi Chức Năng (NFR) - Hệ Thống Guai-api

**Vai trò thực hiện:** Senior Solution Architect & System Analyst
**Công nghệ:** Spring Boot, MySQL, JWT Auth
**Mục tiêu:** Đảm bảo hiệu năng, khả năng mở rộng và bảo mật trong điều kiện lưu lượng truy cập lớn (High Traffic).

---

## Bảng Đặc Tả NFR

| ID             | Category (Danh mục)      | Non-Functional Requirement (Yêu cầu Phi chức năng)                                                                               | Technical Metric (Chỉ tiêu Kỹ thuật)                                                                                                                    | Acceptance Criteria (Tiêu chí Nghiệm thu)                                                                                                                             |
| :------------- | :----------------------- | :------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **NFR-RT-01**  | **Response Time**        | Các Endpoint tra cứu/tìm kiếm sản phẩm (Product Lookup) phải phản hồi nhanh để đảm bảo trải nghiệm mua sắm mượt mà.              | - **P95 Response Time:** `< 150ms`.<br>- **P99 Response Time:** `< 300ms`.                                                                              | Kết quả công cụ Load Testing (JMeter/K6) ghi nhận dưới 5% số request vượt quá 150ms khi mô phỏng tải 5,000 CCU (Concurrent Users).                                    |
| **NFR-RT-02**  | **Response Time**        | Ngưỡng chịu tải (Throughput) khi số lượng người dùng tăng đột biến (Spike Traffic).                                              | Hệ thống duy trì Throughput ổn định ở mức `> 5,000 Requests/Second` với Error Rate `< 0.1%`.                                                            | Load Testing không ghi nhận lỗi `503 Service Unavailable` hoặc `502 Bad Gateway` khi duy trì mức tải cực đại trong 30 phút.                                           |
| **NFR-DB-01**  | **Database Performance** | Thời gian truy vấn đọc (Read Queries) của MySQL phải được duy trì ở mức thấp để không tạo ra hiệu ứng thắt cổ chai (Bottleneck). | - Thời gian thực thi trung bình: `< 20ms`.<br>- Thời gian truy vấn tối đa (Max Execution Time): `< 100ms`.                                              | Tính năng **Slow Query Log** của MySQL không ghi nhận bất kỳ truy vấn đọc nào vượt qua ngưỡng 100ms trong quá trình kiểm thử tải.                                     |
| **NFR-DB-02**  | **Database Performance** | Tối ưu hóa cấu trúc Bảng Sản phẩm (`products`) thông qua chiến lược Indexing hiệu quả để tăng tốc độ tìm kiếm.                   | **Cột cần tạo Index:**<br>1. Composite Index: `(category_id, status, created_at)`<br>2. B-Tree Index: `sku`                                             | Chạy lệnh `EXPLAIN` trên các câu query phổ biến phải hiển thị cột `type` là `ref` hoặc `range` thay vì `ALL` (Full Table Scan).                                       |
| **NFR-SEC-01** | **JWT Security**         | Độ trễ do quá trình giải mã (decode) và xác thực chữ ký (validate signature) JWT tại Security Filter phải ở mức tối thiểu.       | Thời gian trễ tại Filter Chain (Overhead): `< 5ms` cho mỗi request hợp lệ.                                                                              | Sử dụng công cụ APM (như Datadog hoặc Spring Boot Actuator) để xác nhận thời gian xử lý tại tầng Filter không làm tăng đáng kể Response Time.                         |
| **NFR-SEC-02** | **JWT Security**         | Giảm thiểu cửa sổ rủi ro (Risk Window) nếu Token bị rò rỉ thông qua vòng đời (Lifecycle) ngắn.                                   | - **Access Token:** Hết hạn sau `15 phút`.<br>- **Refresh Token:** Hết hạn sau `7 ngày`.                                                                | Access Token tự động trả về `401 Unauthorized` ngay lập tức ở phút thứ 15 và 1 giây; Refresh Token tự động trả về lỗi vào đúng ngày thứ 7.                            |
| **NFR-SEC-03** | **JWT Security**         | Bảo vệ cấu trúc của Token chống lại việc làm giả (Tampering) và bảo vệ Client chống bị đánh cắp Token (XSS/CSRF).                | - **Chữ ký số:** Sử dụng thuật toán bất đối xứng `RS256`.<br>- **Lưu trữ:** Set Access Token dưới dạng **`HttpOnly, Secure, SameSite=Strict` Cookies**. | - Thay đổi 1 ký tự trong JWT payload khiến request bị từ chối 100%.<br>- Mã Javascript phía Client (`document.cookie`) không thể đọc được Token (chống tấn công XSS). |

---

## Lời giải thích kỹ thuật (Dành cho Developer/DBA)

**Lợi ích của chiến lược Indexing (NFR-DB-02):**

- **Composite Index `(category_id, status, created_at)`:** Đa số các truy vấn lấy danh sách sản phẩm trong thương mại điện tử sẽ có dạng `WHERE category_id = ? AND status = 'ACTIVE' ORDER BY created_at DESC`. Một Composite Index sắp xếp theo đúng thứ tự này giúp MySQL lọc trực tiếp từ Index Tree và lấy ra dữ liệu đã được sắp xếp (tránh được vòng lặp "Using filesort" vô cùng tốn tài nguyên).
- **Tránh Full Table Scan:** Khi dữ liệu đạt hàng triệu bản ghi, việc thiếu Index sẽ buộc MySQL phải quét toàn bộ bảng (`type: ALL`). Chiến lược Indexing chuyển đổi thao tác này thành quét cây nhị phân, giảm độ phức tạp từ `O(N)` xuống `O(log N)`.
- _Lưu ý:_ Tránh lạm dụng tạo Index trên các cột có Cardinality thấp (như boolean, gender) vì chúng làm chậm quá trình `INSERT/UPDATE` mà không đem lại nhiều hiệu quả tìm kiếm.