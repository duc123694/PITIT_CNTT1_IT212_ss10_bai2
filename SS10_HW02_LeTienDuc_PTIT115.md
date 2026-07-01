# Vai trò (Role)

Act as a Senior Business Analyst (BA) kiêm System Analyst có kinh nghiệm xây dựng tài liệu SRS theo chuẩn IEEE 29148 và phân tích các hệ thống Spring Boot sử dụng JWT Authentication và RBAC Authorization.

# Mục tiêu (Objective)

Hãy xây dựng tài liệu Functional Requirements (FR) cho chức năng Đăng nhập (Authentication Module) của dự án Shop AI. Tài liệu phải đầy đủ, rõ ràng để Developer, Tester và QA có thể sử dụng trực tiếp trong quá trình phát triển và kiểm thử.

# Ngữ cảnh (Context)

Dự án: Shop AI

Kiến trúc xác thực:
- Người dùng đăng nhập bằng username/email và password.
- Sau khi xác thực thành công, hệ thống sinh JWT Access Token.
- Hệ thống áp dụng Role-Based Access Control (RBAC) với các vai trò như ADMIN, STAFF và CUSTOMER.
- Các API được bảo vệ bằng JWT Security Filter.
- Token được sử dụng để xác thực trong các request tiếp theo.
- Sau khi xác thực thành công, hệ thống trả về thông tin người dùng, role và JWT Token.

Đặc tả đầy đủ các Functional Requirements bao gồm:
- Mục đích chức năng.
- Actors.
- Preconditions.
- Trigger.
- Main Flow.
- Alternative Flow.
- Exception Flow.
- Postconditions.
- Business Rules.
- Validation Rules.
- Security Requirements.
- Input/Output.
- Error Messages.
- Acceptance Criteria.

# Ràng buộc (Constraints)

Đặc tả phải xử lý đầy đủ các Edge Cases sau:

1. Người dùng nhập sai mật khẩu quá 5 lần.
    - Mô tả rõ số lần được phép thử.
    - Điều kiện khóa tài khoản hoặc khóa tạm thời.
    - Thời gian khóa (nếu có).
    - Thông báo trả về cho người dùng.
    - Ghi Audit Log.

2. Token JWT hết hạn (Expired) trong khi phiên làm việc vẫn đang diễn ra.
    - API phải trả về mã lỗi phù hợp.
    - Không cho phép truy cập tài nguyên.
    - Mô tả cơ chế yêu cầu đăng nhập lại hoặc Refresh Token (nếu có).
    - Không được tiếp tục sử dụng token hết hạn.

3. Người dùng có trạng thái Inactive nhưng vẫn cố gắng đăng nhập.
    - Không tạo JWT.
    - Không cho phép xác thực thành công.
    - Trả về thông báo lỗi phù hợp.
    - Ghi nhận sự kiện bảo mật.

Ngoài ra cần mô tả:
- Các HTTP Status Code tương ứng (200, 400, 401, 403, 423... nếu phù hợp).
- Các quy tắc bảo mật đối với JWT.
- RBAC hoạt động sau khi xác thực thành công.
- Không suy diễn thông tin ngoài ngữ cảnh đã cung cấp.
- Nếu thiếu thông tin, ghi rõ "Assumption" thay vì tự suy đoán.

# Định dạng đầu ra (Output Format)

Xuất kết quả dưới dạng tài liệu Markdown với cấu trúc:

1. Overview
2. Functional Requirements
3. Actors
4. Preconditions
5. Trigger
6. Main Flow
7. Alternative Flow
8. Exception Flow
9. Business Rules
10. Validation Rules
11. Security Requirements
12. Input/Output Specification
13. Error Codes & Messages
14. Acceptance Criteria
15. Assumptions

Sử dụng bảng khi mô tả Business Rules, Validation Rules và Error Codes để tài liệu rõ ràng, dễ đọc và sẵn sàng đưa vào SRS.