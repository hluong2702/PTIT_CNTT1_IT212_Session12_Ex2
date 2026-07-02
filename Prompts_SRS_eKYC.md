# FILE 01: PROMPT TẠO TÀI LIỆU SRS – TÍNH NĂNG eKYC (ABC BANK)

> Cách dùng: Chạy lần lượt từng prompt trong Antigravity (hoặc Claude/ChatGPT). Prompt #0 là prompt khởi tạo bối cảnh — chạy đầu tiên và giữ nguyên trong cùng 1 phiên/thread để AI nhớ context xuyên suốt các prompt sau. Nhớ dán kèm nội dung/kết quả của Bài 01 (phân tích nghiệp vụ) vào chỗ [DÁN DỮ LIỆU BÀI 01 VÀO ĐÂY].

---

## PROMPT #0 — Khởi tạo bối cảnh (Context Setting)

```
Bạn là một Business Analyst (BA) cấp cao đang làm việc cho ABC Bank, có kinh nghiệm viết tài liệu SRS (Software Requirements Specification) theo chuẩn IEEE 830 cho các hệ thống ngân hàng số.

Nhiệm vụ: Dựa trên kết quả phân tích nghiệp vụ (Business Analysis) ở Bài 01 dưới đây, hãy giúp tôi soạn thảo tài liệu SRS chính thức cho tính năng "eKYC - Định danh khách hàng điện tử" để bàn giao (handover) cho đội Development và QA.

Yêu cầu chung xuyên suốt:
- Văn phong: chuyên nghiệp, rõ ràng, đúng thuật ngữ ngành ngân hàng và IT.
- Ngôn ngữ: tiếng Việt, các thuật ngữ chuyên ngành giữ nguyên tiếng Anh kèm giải thích (VD: OCR - Optical Character Recognition).
- Cấu trúc: tuân thủ chuẩn IEEE 830, đánh số mục rõ ràng (1.1, 1.2, 2.1...).
- Mỗi yêu cầu chức năng phải có mã số (VD: FR-01, FR-02) để dễ truy vết (traceability) sang test case sau này.
- Tôi sẽ yêu cầu bạn viết từng phần một (Introduction, Overall Description, Functional Requirements, Non-Functional Requirements, Diagram). Ở mỗi phần, hãy hỏi lại tôi nếu thiếu thông tin quan trọng, thay vì tự bịa số liệu.

Dữ liệu đầu vào từ Bài 01 (Business Analysis Report):
[DÁN DỮ LIỆU BÀI 01 VÀO ĐÂY]

Xác nhận bạn đã hiểu bối cảnh và liệt kê ngắn gọn những thông tin còn thiếu (nếu có) trước khi tôi giao prompt tiếp theo.
```

---

## PROMPT #1 — Phần 1: Introduction

```
Dựa trên bối cảnh đã cung cấp, hãy viết Phần 1 - Introduction của tài liệu SRS, gồm:

1.1. Purpose (Mục đích tài liệu)
- Nêu rõ tài liệu này dùng để làm gì, dành cho đối tượng đọc nào (Dev, QA, PM, đối tác vận hành...).

1.2. Scope (Phạm vi hệ thống eKYC)
- Mô tả phạm vi tính năng eKYC trong hệ thống Mobile Banking/Internet Banking của ABC Bank.
- Nêu rõ những gì THUỘC phạm vi (in-scope) và KHÔNG thuộc phạm vi (out-of-scope) của lần triển khai này, dựa theo scope đã chốt ở Bài 01.

1.3. Definitions, Acronyms, Abbreviations
- Lập bảng thuật ngữ gồm ít nhất các mục: eKYC, OCR, Liveness Check, CCCD, NFC, FR (Functional Requirement), NFR (Non-Functional Requirement), API, SLA.
- Mỗi thuật ngữ: tên đầy đủ (tiếng Anh) + giải thích ngắn gọn bằng tiếng Việt, trình bày dạng bảng (Thuật ngữ | Giải thích).

Trình bày dưới dạng Markdown có tiêu đề mục rõ ràng để tôi dễ chuyển sang Word.
```

---

## PROMPT #2 — Phần 2: Overall Description

```
Tiếp tục viết Phần 2 - Overall Description của tài liệu SRS, gồm:

2.1. Product Perspective (Góc nhìn sản phẩm)
- Mô tả eKYC là một module con nằm trong hệ thống nào (Mobile Banking App của ABC Bank).
- Vẽ sơ đồ tổng quan (dạng mô tả text hoặc bảng) thể hiện các hệ thống liên quan mà eKYC tương tác: Core Banking, hệ thống OCR/AI bên thứ 3, Cơ sở dữ liệu quốc gia về dân cư (nếu có), hệ thống chống gian lận (Anti-Fraud).

2.2. User Classes and Characteristics (Đặc điểm người dùng)
- Liệt kê các nhóm người dùng: Khách hàng mới (New Customer) đăng ký tài khoản, Nhân viên vận hành/kiểm duyệt (Back-office Operator), Quản trị viên hệ thống (Admin).
- Với mỗi nhóm: mô tả đặc điểm, trình độ công nghệ, tần suất sử dụng, quyền hạn liên quan tính năng eKYC.

2.3. Constraints (Các giới hạn)
- Giới hạn pháp lý: tuân thủ quy định của Ngân hàng Nhà nước Việt Nam về định danh điện tử (Thông tư liên quan đến eKYC), quy định bảo vệ dữ liệu cá nhân (Nghị định 13/2023/NĐ-CP).
- Giới hạn công nghệ: nền tảng phải chạy trên iOS/Android, yêu cầu camera có độ phân giải tối thiểu, kết nối tới nhà cung cấp OCR/Liveness bên thứ 3.
- Giới hạn về thời gian, ngân sách nếu có đề cập ở Bài 01.

Trình bày Markdown, có bảng nếu phù hợp.
```

---

## PROMPT #3 — Phần 3: Specific Functional Requirements

```
Tiếp tục viết Phần 3 - Specific Functional Requirements của tài liệu SRS.

Yêu cầu bắt buộc phải chia theo 4 module sau, mỗi module trình bày dưới dạng bảng gồm các cột: Mã yêu cầu | Tên chức năng | Mô tả chi tiết | Input | Output | Điều kiện tiên quyết (Pre-condition) | Kết quả mong đợi (Post-condition) | Ngoại lệ (Exception handling):

3.1. Module Đăng ký tài khoản (Account Registration)
- Nhập số điện thoại/email, xác thực OTP, đồng ý điều khoản.

3.2. Module Upload & Đọc CCCD - OCR (ID Card Upload & OCR Recognition)
- Chụp/upload ảnh mặt trước - mặt sau CCCD, đọc tự động thông tin (họ tên, số CCCD, ngày sinh, ngày hết hạn...), đối chiếu tính hợp lệ.

3.3. Module Xác thực khuôn mặt (Face Authentication / Liveness Check)
- Chụp ảnh/video khuôn mặt real-time, kiểm tra liveness (chống giả mạo bằng ảnh/video), so khớp khuôn mặt với ảnh trên CCCD.

3.4. Module Kích hoạt tài khoản (Account Activation)
- Tổng hợp kết quả các bước trên, đối chiếu với hệ thống Anti-Fraud/Core Banking, kích hoạt hoặc từ chối tài khoản, gửi thông báo kết quả cho khách hàng.

Mỗi module đánh số yêu cầu theo format FR-[Module]-[STT], ví dụ FR-OCR-01, FR-FACE-01, FR-REG-01, FR-ACT-01.
```

---

## PROMPT #4 — Phần 4: Non-Functional Requirements

```
Tiếp tục viết Phần 4 - Non-Functional Requirements của tài liệu SRS, trình bày dạng bảng: Mã NFR | Tiêu chí | Mô tả chi tiết | Chỉ số đo lường (Metric/SLA).

Bắt buộc bao gồm tối thiểu các nhóm sau, mỗi nhóm ít nhất 2-3 yêu cầu cụ thể:

4.1. Security (Bảo mật dữ liệu cá nhân)
- Mã hóa dữ liệu CCCD/khuôn mặt khi lưu trữ và truyền tải (at-rest & in-transit).
- Tuân thủ Nghị định 13/2023/NĐ-CP về bảo vệ dữ liệu cá nhân.
- Quy định thời gian lưu trữ, xóa dữ liệu sinh trắc học.
- Kiểm soát truy cập (access control, audit log) cho nhân viên back-office.

4.2. Performance (Thời gian phản hồi API)
- Thời gian phản hồi tối đa cho API OCR, API Liveness Check, API kích hoạt tài khoản (đưa ra số liệu cụ thể, ví dụ < 3 giây/request ở mức P95).
- Khả năng chịu tải đồng thời (concurrent users) trong giờ cao điểm.

4.3. Availability (Tính sẵn sàng hệ thống)
- Tỷ lệ uptime cam kết (VD: 99.9%).
- Cơ chế fallback/dự phòng khi hệ thống OCR/Liveness bên thứ 3 gặp sự cố.
- Thời gian khôi phục sự cố tối đa (RTO/RPO).

Nếu Bài 01 có số liệu cụ thể, hãy dùng số liệu đó; nếu không có, hãy đề xuất số liệu hợp lý theo thông lệ ngành ngân hàng và ghi chú rõ đây là số liệu đề xuất cần Business xác nhận lại.
```

---

## PROMPT #5 — Phần 5: Visual Diagram (Mermaid Use Case Diagram)

```
Dựa trên toàn bộ các chức năng đã liệt kê ở Phần 3, hãy sinh mã Mermaid để vẽ Use Case Diagram mô tả luồng thao tác giữa Actor và System cho tính năng eKYC.

Yêu cầu:
- Actor chính: Khách hàng (Customer).
- Actor phụ (nếu có tương tác): Hệ thống OCR bên thứ 3, Hệ thống Liveness Check, Nhân viên kiểm duyệt (Operator), Hệ thống Core Banking/Anti-Fraud.
- Use case tối thiểu: Đăng ký tài khoản, Xác thực OTP, Upload CCCD, Đọc thông tin OCR, Xác thực khuôn mặt (Liveness Check), Đối chiếu Anti-Fraud, Kích hoạt tài khoản, Nhận thông báo kết quả.
- Sử dụng cú pháp Mermaid hợp lệ dạng "graph" hoặc "flowchart" kết hợp ký hiệu thể hiện quan hệ include/extend nếu Mermaid hỗ trợ (Mermaid không có use-case diagram chuẩn UML, nên dùng flowchart TD/LR mô phỏng lại use case với các node hình oval cho use case và node actor riêng biệt).
- Sau khi đưa ra code Mermaid, giải thích ngắn gọn ý nghĩa từng luồng chính (happy path) và luồng ngoại lệ (VD: OCR đọc thất bại, Liveness Check không khớp).

Chỉ xuất ra: (1) khối code Mermaid, (2) phần giải thích luồng bên dưới.
```

---

## PROMPT #6 (Tùy chọn) — Tổng hợp & Xuất file hoàn chỉnh

```
Bây giờ hãy tổng hợp toàn bộ 5 phần trên (Introduction, Overall Description, Functional Requirements, Non-Functional Requirements, Visual Diagram) thành MỘT tài liệu SRS hoàn chỉnh, có:
- Trang bìa: Tên tài liệu, Dự án (ABC Bank - eKYC), Phiên bản, Ngày, Người soạn thảo.
- Mục lục (Table of Contents).
- Đánh số trang, đánh số mục nhất quán theo chuẩn IEEE 830.
- Định dạng Markdown chuẩn để tôi export sang Word/PDF.

Sau khi tổng hợp xong, liệt kê danh sách các điểm còn giả định (assumption) mà đội Dev/QA cần xác nhận lại với Business trước khi bắt đầu code.
```

---

## GHI CHÚ KHI LÀM BÀI

1. **Thứ tự chạy:** Prompt #0 → #1 → #2 → #3 → #4 → #5 → #6 (giữ cùng 1 thread để AI nhớ ngữ cảnh).
2. **File 01 nộp bài:** chính là file này (các prompt trên).
3. **File 02 (SRS hoàn chỉnh):** copy toàn bộ output của AI, paste vào Word, render riêng đoạn code Mermaid ở Phần 5 thành ảnh (dùng https://mermaid.live hoặc extension Mermaid trong VSCode) rồi chèn ảnh vào vị trí tương ứng, sau đó export PDF/DOCX.
4. **File 03:** chụp màn hình quá trình chat với AI (Antigravity) ở từng bước prompt.
