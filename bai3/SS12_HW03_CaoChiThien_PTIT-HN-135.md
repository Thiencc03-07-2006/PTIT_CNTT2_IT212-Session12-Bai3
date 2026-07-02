# eKYC Account Service — ABC Bank

> **Hệ thống Mở Tài Khoản Số eKYC** (Simplified Onboarding)
> Spring Boot Backend — REST API

---

## 📋 Mô tả

Dự án Spring Boot cung cấp API đăng ký tài khoản mới cho hệ thống eKYC của ABC Bank.
Xây dựng theo kiến trúc phân tầng (Layered Architecture) với đầy đủ validation,
exception handling, và tuân thủ nguyên tắc Clean Code / SOLID.

---

## 🏗️ Architecture Diagram

```mermaid
flowchart LR
    Client([👤 Client / Mobile App])
    Controller[🎯 Controller Layer\nAccountController]
    Service[⚙️ Service Layer\nAccountServiceImpl]
    Repository[📦 Repository Layer\nAccountRepository]
    Database[(🗄️ Database\nH2 In-Memory)]

    Client -->|HTTP POST\n/api/v1/accounts/register| Controller
    Controller -->|Delegate| Service
    Service -->|CRUD Operations| Repository
    Repository -->|JPA / Hibernate| Database

    style Client fill:#e1f5fe,stroke:#0288d1
    style Controller fill:#fff3e0,stroke:#f57c00
    style Service fill:#e8f5e9,stroke:#388e3c
    style Repository fill:#fce4ec,stroke:#c62828
    style Database fill:#f3e5f5,stroke:#7b1fa2
```

---

## 🔄 Sequence Diagram — Registration Flow

```mermaid
sequenceDiagram
    actor Client as 👤 Client
    participant Controller as 🎯 AccountController
    participant Validator as ✅ Bean Validation
    participant Service as ⚙️ AccountServiceImpl
    participant Repository as 📦 AccountRepository
    participant Database as 🗄️ H2 Database

    Client->>Controller: POST /api/v1/accounts/register<br/>{fullName, phone, email, citizenId}

    Controller->>Validator: @Valid - Kiểm tra dữ liệu đầu vào
    
    alt ❌ Validation thất bại
        Validator-->>Controller: MethodArgumentNotValidException
        Controller-->>Client: 400 Bad Request + chi tiết lỗi
    end

    Validator-->>Controller: ✅ Dữ liệu hợp lệ

    Controller->>Service: registerAccount(request)

    Service->>Repository: existsByCitizenId(citizenId)
    Repository->>Database: SELECT COUNT(*) WHERE citizen_id = ?
    Database-->>Repository: Result
    Repository-->>Service: true / false

    alt ❌ CCCD đã tồn tại (BR-001)
        Service-->>Controller: IllegalArgumentException
        Controller-->>Client: 409 Conflict
    end

    Service->>Service: generateUniqueAccountNumber()
    Service->>Repository: existsByAccountNumber(number)
    Repository->>Database: SELECT COUNT(*) WHERE account_number = ?
    Database-->>Repository: false (chưa tồn tại)
    Repository-->>Service: Số tài khoản duy nhất

    Service->>Service: Build AccountEntity<br/>(status = PENDING)
    Service->>Repository: save(entity)
    Repository->>Database: INSERT INTO accounts
    Database-->>Repository: Saved entity (with UUID)
    Repository-->>Service: AccountEntity

    Service->>Service: Map Entity → ResponseDTO
    Service-->>Controller: RegisterAccountResponse

    Controller-->>Client: 201 CREATED<br/>{accountId, accountNumber, status: "PENDING"}
```

---

## 📁 Cấu trúc dự án

```
ekyc-account-service/
├── pom.xml
├── README.md
├── src/
│   └── main/
│       ├── java/com/abcbank/ekyc/
│       │   ├── EkycAccountServiceApplication.java     # Khởi động ứng dụng
│       │   ├── controller/
│       │   │   └── AccountController.java             # REST API endpoint
│       │   ├── dto/
│       │   │   ├── RegisterAccountRequest.java        # DTO đầu vào
│       │   │   └── RegisterAccountResponse.java       # DTO đầu ra
│       │   ├── entity/
│       │   │   ├── AccountEntity.java                 # JPA Entity
│       │   │   └── AccountStatus.java                 # Enum trạng thái
│       │   ├── exception/
│       │   │   ├── ErrorResponse.java                 # DTO lỗi chuẩn hóa
│       │   │   └── GlobalExceptionHandler.java        # Xử lý ngoại lệ toàn cục
│       │   ├── repository/
│       │   │   └── AccountRepository.java             # JPA Repository
│       │   ├── service/
│       │   │   ├── AccountService.java                # Interface nghiệp vụ
│       │   │   └── AccountServiceImpl.java            # Triển khai nghiệp vụ
│       │   └── validation/
│       │       ├── ValidCitizenId.java                # Custom annotation CCCD
│       │       └── CitizenIdValidator.java            # Logic validate CCCD
│       └── resources/
│           └── application.properties                 # Cấu hình ứng dụng
```

---

## 🚀 Hướng dẫn chạy dự án

### Yêu cầu hệ thống
- **Java** 17 trở lên
- **Maven** 3.8 trở lên

### Bước 1: Di chuyển vào thư mục dự án
```bash
cd ekyc-account-service
```

### Bước 2: Build dự án
```bash
mvn clean compile
```

### Bước 3: Chạy ứng dụng
```bash
mvn spring-boot:run
```

Ứng dụng khởi động tại: **http://localhost:8080**

### Bước 4: Truy cập H2 Console (xem database)
- URL: **http://localhost:8080/h2-console**
- JDBC URL: `jdbc:h2:mem:ekyc_db`
- Username: `sa`
- Password: *(để trống)*

---

## 🧪 Test API bằng cURL

### ✅ Đăng ký thành công
```bash
curl -X POST http://localhost:8080/api/v1/accounts/register \
  -H "Content-Type: application/json" \
  -d '{
    "fullName": "Nguyễn Văn A",
    "phone": "0901234567",
    "email": "nguyenvana@email.com",
    "citizenId": "012345678901"
  }'
```

**Response (201 CREATED):**
```json
{
    "accountId": "550e8400-e29b-41d4-a716-446655440000",
    "accountNumber": "1234567890",
    "status": "PENDING"
}
```

### ❌ Lỗi validation — CCCD sai định dạng
```bash
curl -X POST http://localhost:8080/api/v1/accounts/register \
  -H "Content-Type: application/json" \
  -d '{
    "fullName": "Nguyễn Văn B",
    "phone": "0901234568",
    "email": "invalid-email",
    "citizenId": "12345"
  }'
```

**Response (400 BAD REQUEST):**
```json
{
    "timestamp": "2026-07-02T22:20:00",
    "status": 400,
    "error": "Bad Request",
    "message": "Dữ liệu đầu vào không hợp lệ. Vui lòng kiểm tra lại.",
    "details": {
        "email": "Email không đúng định dạng",
        "citizenId": "Số CCCD phải đúng 12 chữ số"
    }
}
```

### ❌ Lỗi nghiệp vụ — CCCD đã đăng ký (BR-001)
```bash
# Gọi lại với cùng citizenId
curl -X POST http://localhost:8080/api/v1/accounts/register \
  -H "Content-Type: application/json" \
  -d '{
    "fullName": "Trần Thị C",
    "phone": "0907654321",
    "email": "tranthic@email.com",
    "citizenId": "012345678901"
  }'
```

**Response (409 CONFLICT):**
```json
{
    "timestamp": "2026-07-02T22:21:00",
    "status": 409,
    "error": "Conflict",
    "message": "Số CCCD đã được đăng ký tài khoản. Mỗi CCCD chỉ được mở 1 tài khoản (BR-001)."
}
```

---

## 📐 Business Rules triển khai

| Mã quy tắc | Mô tả | Triển khai |
| :--- | :--- | :--- |
| **BR-001** | Mỗi CCCD chỉ mở 1 tài khoản | `existsByCitizenId()` + unique constraint |
| **Validation** | CCCD đúng 12 chữ số | Custom `@ValidCitizenId` annotation |
| **Validation** | Email đúng định dạng | `@Email` annotation |
| **Validation** | Các trường bắt buộc | `@NotBlank` annotation |
| **Default** | Trạng thái mặc định PENDING | `AccountStatus.PENDING` trong Service |

---

## 🛠️ Công nghệ sử dụng

| Công nghệ | Phiên bản | Vai trò |
| :--- | :--- | :--- |
| **Spring Boot** | 3.3.5 | Framework chính |
| **Spring Data JPA** | — | ORM / Repository |
| **Hibernate Validator** | — | Bean Validation (JSR 380) |
| **H2 Database** | — | Database nhúng (dev/demo) |
| **Lombok** | — | Giảm boilerplate code |
| **Java** | 17 | Ngôn ngữ lập trình |

---

*Tài liệu được xây dựng bởi Cao Chi Thien — PTIT-HN-135*
