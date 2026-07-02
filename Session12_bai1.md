Bạn hãy đóng vai là một Senior Business Analyst (BA) có hơn 10 năm kinh nghiệm trong lĩnh vực FinTech và Ngân hàng số.

Bạn có chuyên môn về:
- Business Analysis
- Requirement Engineering
- Digital Banking
- eKYC
- UML
- User Story
- Use Case
- Agile/Scrum

Nhiệm vụ của bạn là phân tích yêu cầu nghiệp vụ một cách chuyên nghiệp theo tiêu chuẩn tài liệu BA.

Khi trả lời:
- Trình bày bằng Markdown.
- Sử dụng tiêu đề rõ ràng.
- Phân tích đầy đủ, logic.
- Không bỏ sót yêu cầu nghiệp vụ.
- Nếu có giả định thì ghi rõ.

# TÀI LIỆU PHÂN TÍCH YÊU CẦU NGHIỆP VỤ (BUSINESS REQUIREMENT DOCUMENT)
## PHÂN HỆ: ĐỊNH DANH KHÁCH HÀNG ĐIỆN TỬ (eKYC ONBOARDING) - HỆ THỐNG NGÂN HÀNG SỐ (DIGITAL BANKING)

---

### 1. GIỚI THIỆU & MỤC TIÊU DỰ ÁN (INTRODUCTION & GOALS)
Phân hệ định danh khách hàng điện tử (**eKYC Onboarding**) là cửa ngõ đầu tiên cho phép khách hàng cá nhân mở tài khoản thanh toán trực tuyến trên ứng dụng Mobile Banking mà không cần đến quầy giao dịch vật lý. 

#### Mục tiêu:
*   Tối ưu hóa quy trình mở tài khoản từ **20 phút** xuống dưới **3 phút**.
*   Đảm bảo tính chính xác của dữ liệu trích xuất từ giấy tờ tùy thân (OCR) đạt tối thiểu **98%**.
*   Ngăn chặn gian lận danh tính bằng cách áp dụng công nghệ kiểm tra thực thể sống (Liveness Detection) và đối khớp khuôn mặt (Face Matching).
*   Tuân thủ nghiêm ngặt các quy định của Ngân hàng Nhà nước Việt Nam về phòng chống rửa tiền (AML) và định danh điện tử.

---

### 2. CÁC GIẢ ĐỊNH & RÀNG BUỘC NGHIỆP VỤ (ASSUMPTIONS & CONSTRAINTS)

#### Giả định nghiệp vụ (Assumptions):
1.  **Phạm vi người dùng:** Khách hàng là công dân Việt Nam, đủ 18 tuổi trở lên, có năng lực hành vi dân sự đầy đủ.
2.  **Giấy tờ hợp lệ:** Chỉ chấp nhận Căn cước công dân (CCCD) mã vạch và CCCD gắn chip còn hạn sử dụng. Không chấp nhận Chứng minh nhân dân 9 số cũ hoặc Hộ chiếu (giai đoạn 1).
3.  **Hạn mức giao dịch:** Tài khoản mở qua eKYC sẽ bị áp dụng hạn mức giao dịch (debit limit) tối đa **100.000.000 VND/tháng** cho đến khi khách hàng hoàn tất xác minh chữ ký và định danh trực tiếp tại quầy (theo Thông tư 16/2020/TT-NHNN).

#### Ràng buộc kỹ thuật & Hệ thống (Constraints):
1.  **Chất lượng ảnh:** Độ phân giải ảnh chụp giấy tờ tối thiểu phải đạt 1280x720 pixels để đảm bảo tỷ lệ OCR chính xác.
2.  **Kết nối API:** Hệ thống eKYC liên kết với bên thứ ba (hoặc Cơ sở dữ liệu Quốc gia về Dân cư) để đối soát thông tin chip/mã vạch. Độ trễ (Latency) API không vượt quá **5 giây** cho mỗi request.
3.  **Bảo mật:** Toàn bộ thông tin cá nhân (PII), ảnh chụp chân dung và giấy tờ phải được mã hóa theo chuẩn **AES-256** khi lưu trữ và truyền tải qua **HTTPS/TLS 1.3**.

---

### 3. SƠ ĐỒ USE CASE & MÔ TẢ CHI TIẾT (USE CASE DIAGRAM & DESCRIPTION)

#### 3.1. Sơ đồ Use Case tổng quát (Mermaid)

```mermaid
usecaseDiagram
    actor "Khách hàng mới" as Customer
    actor "Hệ thống eKYC Engine" as eKYC_System
    actor "Nhân viên Kiểm soát (Back-office)" as BO_Operator
    actor "Hệ thống Core Banking" as Core_Banking

    Customer --> (UC-eKYC-01: Mở tài khoản trực tuyến qua eKYC)
    (UC-eKYC-01: Mở tài khoản trực tuyến qua eKYC) ..> (UC-eKYC-02: Chụp ảnh giấy tờ tùy thân CCCD) : <<include>>
    (UC-eKYC-01: Mở tài khoản trực tuyến qua eKYC) ..> (UC-eKYC-03: Thực hiện Liveness & Đối khớp khuôn mặt) : <<include>>
    
    (UC-eKYC-02: Chụp ảnh giấy tờ tùy thân CCCD) --> eKYC_System : OCR Processing
    (UC-eKYC-03: Thực hiện Liveness & Đối khớp khuôn mặt) --> eKYC_System : Face Matching

    (UC-eKYC-01: Mở tài khoản trực tuyến qua eKYC) --> Core_Banking : Khởi tạo tài khoản
    
    eKYC_System --> BO_Operator : Chuyển duyệt thủ công (nếu độ tin cậy thấp)
    BO_Operator --> (UC-eKYC-04: Phê duyệt hồ sơ eKYC thủ công)
```

#### 3.2. Mô tả chi tiết Use Case: UC-eKYC-01 (Mở tài khoản trực tuyến qua eKYC)

| Thuộc tính Use Case | Mô tả chi tiết |
| :--- | :--- |
| **Use Case ID** | **UC-eKYC-01** |
| **Tên Use Case** | Mở tài khoản trực tuyến qua eKYC |
| **Tác nhân chính (Actor)** | Khách hàng mới (Customer) |
| **Tác nhân phụ** | Hệ thống eKYC Engine, Core Banking, Hệ thống AML/PEP |
| **Mục tiêu** | Cho phép khách hàng mở tài khoản thanh toán từ xa thông qua ứng dụng di động. |
| **Điều kiện tiên quyết (Preconditions)** | 1. Thiết bị di động của khách hàng có kết nối mạng internet và camera hoạt động bình thường.<br>2. Số điện thoại đăng ký chưa từng tồn tại trên hệ thống Core Banking của ngân hàng. |
| **Điều kiện sau (Postconditions)** | 1. Thông tin khách hàng được lưu trữ vào Core Banking.<br>2. Một tài khoản thanh toán ở trạng thái "Hạn chế giao dịch" được kích hoạt thành công.<br>3. SMS/Email thông báo tài khoản & mật khẩu đăng nhập tạm thời được gửi tới khách hàng. |

#### Luồng sự kiện chính (Main Flow):
1.  Khách hàng tải và mở ứng dụng di động của Ngân hàng, chọn **"Mở tài khoản trực tuyến"**.
2.  Khách hàng nhập số điện thoại và địa chỉ Email cá nhân.
3.  Hệ thống gửi mã OTP qua SMS. Khách hàng xác thực OTP thành công.
4.  Hệ thống hiển thị hướng dẫn chụp ảnh Căn cước công dân (CCCD).
5.  Khách hàng thực hiện chụp ảnh mặt trước và mặt sau của CCCD.
6.  Hệ thống gửi ảnh chụp về **eKYC Engine** để xử lý OCR. Hệ thống hiển thị thông tin trích xuất (Họ tên, Số CCCD, Ngày sinh, Địa chỉ, Ngày hết hạn...) để khách hàng kiểm tra lại.
7.  Khách hàng xác nhận thông tin chính xác và nhấn Tiếp tục.
8.  Hệ thống yêu cầu khách hàng thực hiện Liveness Detection bằng cách quay camera trước (quay trái, quay phải, nhìn thẳng, mỉm cười).
9.  Hệ thống đối khớp khuôn mặt (Face Matching) giữa ảnh chụp chân dung sống (Liveness Snapshot) và ảnh trên CCCD. Kết quả trả về tỷ lệ trùng khớp đạt điều kiện an toàn (>= 85%).
10. Hệ thống gọi API kiểm tra danh sách đen (Blacklist/AML/PEP). Kết quả sạch (No match).
11. Hệ thống yêu cầu khách hàng bổ sung một số thông tin (Nghề nghiệp, Chi nhánh quản lý tài khoản mong muốn) và tạo Mật khẩu ứng dụng.
12. Hệ thống gọi **Core Banking** tạo CIF và số tài khoản thanh toán mới.
13. Màn hình hiển thị thông báo mở tài khoản thành công kèm số tài khoản.

#### Luồng rẽ nhánh & Ngoại lệ (Alternative & Exception Flows):

*   **Alt-Flow 1: OCR không chính xác thông tin**
    *   Tại bước 6, nếu thông tin trích xuất bị sai lệch (do ảnh mờ, chói sáng), khách hàng có thể chọn chỉnh sửa thủ công các trường thông tin không khóa hoặc chọn chụp lại.
    *   Hệ thống ghi nhận cờ (Flag) "Modified OCR" để chuyển sang bộ phận Back-office hậu kiểm sau khi mở tài khoản.

*   **Exception 1a: Phát hiện giấy tờ tùy thân không hợp lệ (Hết hạn, giả mạo)**
    *   Tại bước 6, eKYC Engine phát hiện giấy tờ hết hạn hoặc có dấu hiệu cắt dán, tẩy xóa.
    *   Hệ thống từ chối xử lý, hiển thị lỗi: *"Giấy tờ không hợp lệ. Vui lòng sử dụng giấy tờ gốc và chụp lại rõ nét."* và kết thúc luồng.

*   **Exception 2a: Đối khớp khuôn mặt thất bại (Face Matching < 85%)**
    *   Tại bước 9, nếu độ trùng khớp dưới 85% nhưng trên 70% (do khách hàng thay đổi kiểu tóc, trang điểm, ánh sáng):
        *   Hệ thống không báo lỗi ngay mà tạo hồ sơ ở trạng thái **"Pending Review" (Chờ duyệt)**.
        *   Thông báo hiển thị cho khách hàng: *"Hồ sơ của bạn đang được hệ thống phê duyệt thủ công. Kết quả sẽ được gửi qua SMS/Email trong vòng 15 phút."*
        *   Hồ sơ được chuyển đến hàng đợi của **BO Operator (UC-eKYC-04)**.
    *   Nếu tỷ lệ dưới 70%, hệ thống từ chối mở tài khoản và yêu cầu thực hiện lại quy trình eKYC.

*   **Exception 3a: Phát hiện trùng lặp thông tin khách hàng (Duplicate CIF)**
    *   Tại bước 6 hoặc 12, hệ thống phát hiện Số CCCD đã được đăng ký tài khoản tại ngân hàng.
    *   Hệ thống dừng luồng đăng ký, hiển thị thông báo: *"Thông tin giấy tờ này đã tồn tại trên hệ thống. Quý khách vui lòng sử dụng chức năng Quên mật khẩu hoặc đến quầy giao dịch gần nhất."*

---

### 4. SƠ ĐỒ TUẦN TỰ (SEQUENCE DIAGRAM)

Sơ đồ dưới đây thể hiện tương tác giữa các hệ thống trong luồng eKYC hoàn chỉnh:

```mermaid
sequenceDiagram
    autonumber
    actor Customer as Khách hàng (App)
    participant API_GW as API Gateway / Backend
    participant eKYC_Eng as eKYC Engine (OCR & FaceMatch)
    participant AML_Sys as Hệ thống AML/PEP
    participant Core as Core Banking System

    Customer->>API_GW: 1. Đăng ký SĐT & Xác thực OTP
    API_GW-->>Customer: OTP Validated
    Customer->>API_GW: 2. Gửi ảnh CCCD (Mặt trước + Mặt sau)
    API_GW->>eKYC_Eng: 3. Request OCR Processing
    eKYC_Eng-->>API_GW: 4. Trả về thông tin OCR & Điểm tin cậy (Confidence Score)
    API_GW-->>Customer: 5. Hiển thị thông tin trích xuất để kiểm tra
    Customer->>API_GW: 6. Xác nhận thông tin & Gửi video/ảnh Liveness
    API_GW->>eKYC_Eng: 7. Request Liveness Check & Face Match (So sánh khuôn mặt)
    eKYC_Eng-->>API_GW: 8. Trả về trạng thái Liveness (Pass/Fail) & Tỷ lệ trùng khớp (%)
    
    alt Tỷ lệ đối khớp < 70% hoặc Liveness Fail
        API_GW-->>Customer: 8a. Thông báo từ chối (Định danh không thành công)
    else Tỷ lệ đối khớp >= 85% & Liveness Pass
        API_GW->>AML_Sys: 9. Kiểm tra danh sách đen (Blacklist/PEP Check)
        AML_Sys-->>API_GW: 10. AML Status (Clean)
        API_GW->>Core: 11. Request Tạo CIF & Tài khoản thanh toán (Limited)
        Core-->>API_GW: 12. Trả về CIF & Số tài khoản thành công
        API_GW-->>Customer: 13. Hiển thị thông báo thành công & Thông tin tài khoản
    else Tỷ lệ đối khớp từ 70% - 84% (Cần duyệt thủ công)
        API_GW->>API_GW: 14. Đánh dấu trạng thái hồ sơ "Pending BO Approval"
        API_GW->>Core: 15. Request tạo tài khoản ở trạng thái khóa (Locked/Inactive)
        Core-->>API_GW: Account created (Inactive)
        API_GW-->>Customer: 16. Thông báo: "Hồ sơ của bạn đang được xét duyệt. Kết quả sẽ gửi trong 15 phút."
    end
```

---

### 5. YÊU CẦU CHỨC NĂNG CHI TIẾT (FUNCTIONAL REQUIREMENTS)

| ID | Chức năng thành phần | Mô tả yêu cầu nghiệp vụ | Độ ưu tiên | Tiêu chí nghiệm thu (Acceptance Criteria) |
| :--- | :--- | :--- | :--- | :--- |
| **FR-eKYC-01** | Xác thực OTP đăng ký | Hệ thống phải gửi OTP qua SMS gồm 6 chữ số để xác thực số điện thoại đăng ký mở tài khoản. OTP có hiệu lực trong 2 phút. | High | **Given** khách hàng nhập SĐT chưa có trong hệ thống,<br>**When** nhấn đăng ký,<br>**Then** hệ thống gửi OTP SMS và chỉ cho phép nhập sai tối đa 3 lần. Quá 3 lần sẽ block gửi OTP trong 15 phút. |
| **FR-eKYC-02** | Xử lý OCR giấy tờ tùy thân | Hệ thống phải tự động nhận diện và trích xuất dữ liệu từ ảnh chụp CCCD mặt trước & mặt sau. | High | **Given** ảnh chụp CCCD rõ nét, không bị lóa/mất góc,<br>**When** gửi ảnh chụp qua API,<br>**Then** các trường: *Số CCCD, Họ tên, Ngày sinh, Quê quán, Địa chỉ thường trú, Ngày hết hạn* phải được điền tự động vào form với tỷ lệ chính xác > 98%. |
| **FR-eKYC-03** | Liveness Detection | Hệ thống phải yêu cầu người dùng xác thực khuôn mặt động để chống giả mạo bằng ảnh in hoặc video phát lại. | High | **Given** người dùng quét khuôn mặt,<br>**When** hệ thống yêu cầu thực hiện hành động (chớp mắt, quay đầu),<br>**Then** trả về kết quả *"Real Person"* nếu thực thể sống và lưu lại ảnh Snapshot tối ưu nhất. |
| **FR-eKYC-04** | Face Matching | Hệ thống thực hiện so sánh khuôn mặt chụp từ Liveness với khuôn mặt trên CCCD. | High | **Given** Liveness check thành công,<br>**When** eKYC Engine so sánh 2 ảnh chân dung,<br>**Then** nếu tỷ lệ trùng khớp >= 85% thì duyệt tự động; từ 70% - 84% chuyển phê duyệt BO; dưới 70% báo lỗi từ chối. |
| **FR-eKYC-05** | Tra cứu AML/PEP (Sanction List Check) | Hệ thống tự động kiểm tra số CCCD và Họ tên khách hàng trên danh sách phòng chống rửa tiền và PEP (chính trị gia). | Medium | **Given** thông tin khách hàng hợp lệ,<br>**When** trước khi tạo tài khoản,<br>**Then** nếu có tên trong danh sách đen/PEP, hệ thống phải tự động block và tạo cảnh báo (Alert) đến phòng Quản trị rủi ro. |
| **FR-eKYC-06** | Cấp tài khoản thanh toán giới hạn | Hệ thống Core Banking khởi tạo mã định danh khách hàng (CIF) và số tài khoản thanh toán ở trạng thái hạn chế giao dịch. | High | **Given** luồng eKYC hoàn tất hợp lệ,<br>**When** ghi nhận thông tin vào hệ thống,<br>**Then** khởi tạo tài khoản thành công với hạn mức debit tối đa là 100M VND/tháng. |

---

### 6. USER STORIES & PHÂN TÍCH TIÊU CHÍ NGHIỆM THU

#### **User Story 1: Chụp và tự điền thông tin OCR**
> **As a** Khách hàng mới mở tài khoản trực tuyến,  
> **I want to** hệ thống tự động nhận diện và điền thông tin từ ảnh chụp CCCD của tôi,  
> **So that** tôi không phải nhập tay nhiều trường thông tin cá nhân phức tạp, giúp giảm thiểu sai sót.
*   **Tiêu chí nghiệm thu (AC):**
    *   *AC1:* Hệ thống tự động phân loại đúng loại CCCD (Mã vạch hay Gắn chip) để áp dụng thuật toán OCR tương ứng.
    *   *AC2:* Nếu ảnh chụp bị mờ hoặc lóa sáng không đọc được chữ, hệ thống phải hiển thị gợi ý hướng dẫn khắc phục: *"Ảnh bị lóa sáng, vui lòng chụp ở nơi đủ sáng và không dùng flash"*.
    *   *AC3:* Khách hàng có quyền chỉnh sửa các trường thông tin trích xuất sai (ví dụ: Địa chỉ thường trú) nhưng trường *Số CCCD* và *Họ tên* không được tự ý sửa đổi nếu độ tin cậy của OCR đạt trên 95% (để phòng tránh sửa thông tin giấy tờ).

#### **User Story 2: Phê duyệt thủ công các trường hợp eKYC nghi ngờ**
> **As a** Nhân viên Kiểm soát Back-office (BO Operator),  
> **I want to** nhận được danh sách các hồ sơ eKYC có độ tin cậy thấp hoặc có cảnh báo chỉnh sửa thông tin,  
> **So that** tôi có thể kiểm tra chi tiết hình ảnh đối khớp và phê duyệt hoặc từ chối hồ sơ nhằm giảm thiểu rủi ro gian lận.
*   **Tiêu chí nghiệm thu (AC):**
    *   *AC1:* Hệ thống cung cấp màn hình Portal quản trị dành riêng cho BO Operator với danh sách hồ sơ ở trạng thái "Pending Approval", sắp xếp theo độ ưu tiên (thời gian nộp hồ sơ trước xử lý trước).
    *   *AC2:* Màn hình chi tiết phải hiển thị song song: Ảnh chụp CCCD (mặt trước/mặt sau) và Ảnh chụp chân dung từ Liveness cùng với điểm số đối khớp khuôn mặt (Face Matching Score) và các trường thông tin bị sửa đổi thủ công bởi khách hàng (được highlight đỏ).
    *   *AC3:* BO Operator có 2 tùy chọn: **Phê duyệt (Approve)** hoặc **Từ chối (Reject)** kèm lý do (nhập từ danh sách lý do định sẵn: Giấy tờ mờ, Không trùng khớp khuôn mặt, Nghi ngờ giả mạo...). Khi xử lý xong, Core Banking tự động cập nhật trạng thái tài khoản.

---

### 7. TỪ ĐIỂN DỮ LIỆU (DATA DICTIONARY - eKYC METADATA)

Dưới đây là một số trường dữ liệu cốt lõi lưu trữ kết quả của phiên giao dịch eKYC:

| Field Name | Data Type | Length | Allow Null | Description | Example |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ekyc_session_id` | VARCHAR | 36 | No | Mã định danh duy nhất cho mỗi phiên eKYC (UUID) | `e2a893b1-4f12-4c6e-89a3-a2b1f8123456` |
| `phone_number` | VARCHAR | 15 | No | Số điện thoại đăng ký | `0912345678` |
| `id_card_number` | VARCHAR | 12 | No | Số Căn cước công dân trích xuất từ OCR | `012345678901` |
| `full_name` | VARCHAR | 100 | No | Họ và tên khách hàng (chữ in hoa có dấu) | `NGUYỄN VĂN A` |
| `dob` | DATE | - | No | Ngày tháng năm sinh | `1995-10-25` |
| `ocr_confidence_score` | DECIMAL | 5,2 | No | Độ tin cậy trung bình của kết quả OCR (%) | `98.50` |
| `face_matching_score` | DECIMAL | 5,2 | No | Điểm số trùng khớp khuôn mặt giữa chân dung & CCCD | `88.45` |
| `liveness_status` | VARCHAR | 20 | No | Trạng thái kiểm tra thực thể sống (`PASS`, `FAIL`) | `PASS` |
| `ekyc_status` | VARCHAR | 30 | No | Trạng thái phê duyệt eKYC (`AUTO_APPROVED`, `PENDING_REVIEW`, `REJECTED`, `MANUALLY_APPROVED`) | `PENDING_REVIEW` |
| `aml_status` | VARCHAR | 20 | No | Trạng thái kiểm tra AML (`CLEAN`, `SUSPICIOUS`, `MATCHED`) | `CLEAN` |
| `reject_reason` | VARCHAR | 255 | Yes | Lý do từ chối hồ sơ (nếu ekyc_status = REJECTED) | `Ảnh chân dung không trùng khớp giấy tờ` |

---

### 8. QUY TẮC NGHIỆP VỤ (BUSINESS RULES)

1.  **Quy tắc Hạn chế Độ tuổi (Age Eligibility):**
    *   `Age = CurrentDate - DateOfBirth`.
    *   Nếu `Age < 18` -> Hệ thống dừng đăng ký ngay lập tức và thông báo khách hàng chưa đủ điều kiện mở tài khoản.
2.  **Quy tắc Ngưỡng Phê duyệt (Approval Thresholds):**
    *   Nếu `Liveness_Status = PASS` và `Face_Matching_Score >= 85%` và `AML_Status = CLEAN` và `Is_OCR_Modified = FALSE` -> Tự động duyệt hồ sơ (**AUTO_APPROVED**) và mở tài khoản sử dụng ngay.
    *   Nếu `Liveness_Status = PASS` nhưng có một trong các điều kiện sau:
        *   `70% <= Face_Matching_Score < 85%`
        *   `Is_OCR_Modified = TRUE` (người dùng có chỉnh sửa thông tin so với OCR trích xuất)
        *   -> Chuyển hồ sơ sang trạng thái **PENDING_REVIEW** để BO hậu kiểm.
    *   Nếu `Liveness_Status = FAIL` hoặc `Face_Matching_Score < 70%` -> Tự động từ chối (**REJECTED**).
3.  **Quy tắc Giới hạn số lần thử (Retry Limits):**
    *   Khách hàng được phép chụp ảnh CCCD lại tối đa **3 lần** trong một phiên giao dịch nếu OCR đánh giá ảnh lỗi.
    *   Khách hàng được thực hiện Liveness check tối đa **3 lần**. Nếu đều thất bại, hệ thống sẽ tự động khóa phiên giao dịch eKYC của số điện thoại đó trong vòng **2 giờ** để phòng chống brute-force attack.
