# 📘 BÀI HỌC 01: NỀN MÓNG KIẾN TRÚC SAAS, `PSM I` (EMPIRICISM & DoD) & `AWS SAA-C03` (IAM & LEAST PRIVILEGE)
> **Thời lượng:** 60–75 phút | **Áp dụng cho:** Dự án SaaS `E2E-SKILLS` (`.NET` + `React`) & Dự án công ty `cam2g`  
> **Mục tiêu sau bài học:** Hiểu rõ cách khóa phạm vi MVP bằng `PSM I`, nắm bản chất phân quyền `IAM / Least Privilege / Anti-IDOR` của `AWS SAA-C03`, và dựng xong bản thiết kế dữ liệu + khung repo đầu tiên.

---

## PHẦN 1: KIẾN THỨC `PSM I` — *EMPIRICISM, PRODUCT GOAL & DEFINITION OF DONE* (15 PHÚT)

### 1.1. Lý thuyết cốt lõi (Từ khóa Scrum Guide 2020)
1. **Empiricism (Chủ nghĩa Thực nghiệm):** Scrum dựa trên 3 trụ cột để kiểm soát rủi ro trong môi trường phức tạp:
   - **Transparency (Minh bạch):** Mọi người cùng thấy một bức tranh thật (tiến độ thật, lỗi thật, yêu cầu thật).
   - **Inspection (Thanh tra):** Thường xuyên kiểm tra kết quả và tiến độ (qua các Scrum Events) để phát hiện sai lệch sớm.
   - **Adaptation (Thích nghi):** Điều chỉnh ngay khi phát hiện sai lệch để giảm thiểu thiệt hại.
2. **Product Goal (Mục tiêu Sản phẩm):** Là cam kết (Commitment) của *Product Backlog*. Tại một thời điểm, Scrum Team chỉ tập trung vào **1 Product Goal** — đạt xong hoặc từ bỏ nó rồi mới chuyển sang mục tiêu khác.
3. **Definition of Done (DoD):** Là cam kết của *Increment*. Một tính năng chỉ được coi là "Done" khi đáp ứng đủ tiêu chuẩn chất lượng của toàn team (code sạch, có test, pass build, không lỗi bảo mật cơ bản).

### 1.2. Áp dụng ngay vào `cam2g` & Dự án SaaS
- **Tại `cam2g`:** Khi BA/PM hỏi tiến độ hay TL soi code, đó là hoạt động **Inspection** để giữ **Transparency** — không phải công kích cá nhân. Nếu thiếu *Transparency* (giấu lỗi hoặc mơ hồ API Contract với Linh FE), cả team sẽ trả giá ở cuối Sprint.
- **Tại SaaS `E2E-SKILLS`:** Chốt đúng **1 Product Goal cho Phase 1**: *"User upload được file PRD ➔ AI phân tích & hỏi điểm mơ hồ ➔ User trả lời ➔ Sinh kịch bản test & mã Playwright."* Cấm thêm tính năng ngoài mục tiêu này!

### 1.3. Câu hỏi luyện thi `PSM I` (Làm nhanh 3 phút)
1. **Câu 1:** *Which three pillars uphold every implementation of empirical process control?*
   - A. Planning, Executing, Reviewing
   - B. Transparency, Inspection, Adaptation
   - C. Trust, Courage, Focus
   - *(Đáp án: **B**)*
2. **Câu 2:** *When multiple Scrum Teams are working together on the same product, how many Product Goals and Product Backlogs should there be?*
   - A. 1 Product Backlog, 1 Product Goal (tại một thời điểm)
   - B. Mỗi team 1 Product Backlog riêng
   - *(Đáp án: **A** — Nhiều team cùng làm 1 sản phẩm chỉ có chung 1 Product Backlog và 1 Product Goal).*
3. **Câu 3 (Bẫy hay gặp):** *Who is responsible for defining the Definition of Done if it is not an organizational standard?*
   - A. Product Owner | B. Scrum Master | C. The Scrum Team (specifically Developers create a DoD appropriate for the product)
   - *(Đáp án: **C** — Nếu tổ chức chưa có chuẩn chung, **Scrum Team** phải tự tạo DoD phù hợp).*

---

## PHẦN 2: KIẾN THỨC `AWS SAA-C03` — *IAM, LEAST PRIVILEGE & MULTI-TENANT SECURITY* (20 PHÚT)

### 2.1. Lý thuyết cốt lõi & Từ khóa đề thi AWS
1. **IAM Identities (Định danh):**
   - **IAM User:** Tài khoản định danh lâu dài cho 1 người/ứng dụng (có password hoặc Access Key). *Hạn chế dùng Access Key cứng.*
   - **IAM Group:** Gom nhiều IAM Users để gán chung Policy (không thể lồng Group trong Group).
   - **IAM Role:** Cấp quyền **tạm thời (temporary credentials)** thông qua dịch vụ **AWS STS** (*Security Token Service*) cho EC2, Lambda, ECS Container hoặc tài khoản khác mượn quyền.
2. **IAM Policy:** Văn bản JSON quy định `Effect (Allow/Deny)` + `Action` + `Resource` + `Condition`. **Quy tắc vàng:** *Explicit Deny luôn thắng mọi Allow!*
3. **Principle of Least Privilege (Đặc quyền tối thiểu):** Chỉ cấp đúng quyền cần thiết để làm đúng việc đó, trên đúng tài nguyên đó.

> **Bộ giải mã từ khóa đề thi `AWS SAA-C03`:**
> - Thấy *"avoid storing long-term credentials / hardcoding access keys"* ➔ Chọn **IAM Role**.
> - Thấy *"temporary access / cross-account / federated users"* ➔ Chọn **IAM Role + AWS STS**.
> - Thấy *"minimum permissions required"* ➔ Chọn **Least Privilege IAM Policy** (tránh `AdministratorAccess` hay `"Resource": "*"`).

### 2.2. Áp dụng ngay vào `.NET` (`cam2g` & SaaS `E2E-SKILLS`)
Trong hệ thống SaaS nhiều người dùng (và cả `cam2g`), áp dụng **Least Privilege** ở tầng Code `.NET` nghĩa là:
1. **Chống IDOR (Insecure Direct Object Reference):** Khi user gọi `GET /api/projects/{projectId}/sessions`, backend `.NET` **BẮT BUỘC** lấy `userId` / `tenantId` từ `JWT Claims` (`User.FindFirst(...)`) và kiểm tra `Where(p => p.Id == projectId && p.OwnerId == currentUserId)`. Không bao giờ tin `userId` gửi từ Frontend!
2. **Bảo mật Secrets:** Không commit API Key của Claude/Gemini hay Password tài khoản test vào `appsettings.json`. Ở Local dùng `dotnet user-secrets`; lên Cloud dùng **AWS Secrets Manager** (có xoay vòng key tự động) hoặc **SSM Parameter Store** + **IAM Role**.

### 2.3. Câu hỏi luyện thi `AWS SAA-C03` (Song ngữ từ khóa)
1. **Câu 1:** *An application running on an Amazon EC2 instance needs to upload PRD files to an Amazon S3 bucket. What is the MOST secure way to grant the application access?*
   - A. Store IAM User Access Key and Secret Key in `appsettings.json`.
   - B. Create an **IAM Role** with `s3:PutObject` permission on that specific bucket and attach it to the EC2 instance.
   - *(Đáp án: **B** — Dùng IAM Role cấp token tạm thời qua STS, vừa tránh hardcode key, vừa đúng Least Privilege trên đúng bucket).*
2. **Câu 2:** *A developer has an IAM Policy allowing `s3:*`, and is also in an IAM Group that has an Explicit Deny for `s3:DeleteObject`. Can the developer delete objects in S3?*
   - *(Đáp án: **Không** — **Explicit Deny** luôn ghi đè mọi `Allow`).*

---

## PHẦN 3: THỰC HÀNH THỰC CHIẾN (30 PHÚT — RA SẢN PHẨM NGAY)

### Bước 1 (10 phút): Dựng Khung Repo SaaS & File `DoD.md`
Tạo thư mục dự án mới (ví dụ `D:\Solution\E2E-SaaS`) theo cấu trúc **Modular Monolith** chuẩn Tech Lead:
```text
E2E-SaaS/
├── docs/
│   ├── architecture-c4.md    # Sơ đồ 1 trang Control Plane - Orchestrator - Runner
│   └── DoD.md                # Definition of Done (4 điều kiện bắt buộc)
├── src/
│   ├── E2E.Api/              # .NET Web API (Controllers, Auth, SignalR)
│   ├── E2E.Application/      # Use Cases, DTOs, Interfaces
│   ├── E2E.Domain/           # Entities (Project, PrdDocument, TestSession...)
│   └── E2E.Infrastructure/   # EF Core DB, S3 Storage, LLM Client, Queue
└── web/                      # React + TypeScript + Playwright
```
*Nội dung `docs/DoD.md` cho mọi tính năng SaaS:*
1. Có API Contract (Request/Response DTO) rõ ràng và Validation đầu vào.
2. Mọi endpoint truy cập tài nguyên đều kiểm tra `OwnerId / TenantId` từ JWT (không IDOR).
3. Không hardcode secret/key trong code.
4. Chạy build xanh và test thử ít nhất 1 happy-path + 1 lỗi phân quyền (401/403).

#### 🤖 Prompt Mẫu Cho Bước 1 (Dùng trong thư mục rỗng `D:\Solution\E2E-SaaS`):
```markdown
Đóng vai Senior .NET Solution Architect. Hãy giúp tôi khởi tạo khung dự án **E2E-SaaS** theo kiến trúc Modular Monolith sạch sẽ, tối giản (không cài thừa thư viện chưa dùng).

Yêu cầu kỹ thuật:
1. Tạo Solution `.NET 8` gồm 4 project trong `src/`:
   - `E2E.Domain` (Class Library - không phụ thuộc thư viện ngoài)
   - `E2E.Application` (Class Library - tham chiếu `E2E.Domain`)
   - `E2E.Infrastructure` (Class Library - tham chiếu `E2E.Application`)
   - `E2E.Api` (ASP.NET Core Web API - tham chiếu `E2E.Application` và `E2E.Infrastructure`, có endpoint `GET /health` trả về 200 OK)
2. Tạo thư mục `web/` khởi tạo React + TypeScript bằng Vite (chỉ tạo khung cơ bản).
3. Tạo 2 file tài liệu trong `docs/`:
   - `docs/DoD.md`: Ghi rõ 4 tiêu chuẩn Definition of Done (API Contract/Validation, Check OwnerId từ JWT chống IDOR, Không hardcode Secrets, Build xanh + test happy-path & 401/403).
   - `docs/architecture-c4.md`: Vẽ sơ đồ Mermaid mô tả luồng 3 tầng (Control Plane -> Orchestration Queue -> Isolated Docker Playwright Runner).
4. Tạo `.gitignore` chuẩn cho .NET + Node/React (chặn `appsettings.Development.json`, `.env`, `bin/`, `obj/`, `node_modules/`).

Sau khi tạo xong, hãy:
- Chạy `dotnet build` để xác nhận project build xanh 100%.
- Giải thích ngắn gọn bằng tiếng Việt vai trò của từng project (`Domain`, `Application`, `Infrastructure`, `Api`) và vì sao `Domain` không được phép tham chiếu `Infrastructure`.
- Đặt cho tôi 1 câu hỏi kiểm tra để chắc chắn tôi hiểu cấu trúc vừa tạo.
```

---

### Bước 2 (10 phút): Thiết Kế 4 Bảng Lõi Phase 1 (Database Schema)
Viết các Entity đầu tiên trong `E2E.Domain`:
1. **`Projects`**: `Id`, `OwnerId` *(bắt buộc cho phân quyền)*, `Name`, `TargetBaseUrl`, `EnvironmentType` (`Dev`/`Staging`), `CreatedAt`.
2. **`TestAccounts`** *(Ma trận phân quyền test)*: `Id`, `ProjectId`, `RoleName` (`Admin`, `User`, `Viewer`), `Username`, `EncryptedPassword` *(mã hóa trước khi lưu)*, `TenantIdentifier`.
3. **`PrdDocuments`**: `Id`, `ProjectId`, `FileName`, `S3ObjectKey`, `Version`, `Status` (`Uploaded`, `Analyzed`), `CreatedAt`.
4. **`TestSessions` & `ClarificationQuestions`**:
   - `TestSessions`: `Id`, `ProjectId`, `PrdDocumentId`, `CurrentStep` (`01_Requirements`..`10_Report`), `Status` (`Running`, `WaitingClarification`, `Completed`, `Failed`).
   - `ClarificationQuestions`: `Id`, `TestSessionId`, `QuestionText`, `AmbiguitySeverity` (`High`/`Medium`), `UserAnswer`, `IsResolved`.

#### 🤖 Prompt Mẫu Cho Bước 2 (Tạo Domain Entities & Quy Chuẩn Chống IDOR):
```markdown
Đóng vai Senior .NET Tech Lead. Dựa trên cấu trúc `E2E-SaaS` vừa tạo, hãy viết các Entity cốt lõi cho Phase 1 trong `E2E.Domain/Entities/` và cấu hình EF Core cơ bản trong `E2E.Infrastructure`:

1. Tạo các Entity với Encapsulation sạch sẽ (private set, constructor hoặc factory method validate đầu vào, không để public set tùy tiện):
   - `Project` (`Id`, `OwnerId`, `Name`, `TargetBaseUrl`, `EnvironmentType` enum: Dev/Staging, `CreatedAt`)
   - `TestAccount` (`Id`, `ProjectId`, `RoleName`, `Username`, `EncryptedPassword`, `TenantIdentifier`)
   - `PrdDocument` (`Id`, `ProjectId`, `FileName`, `S3ObjectKey`, `Version`, `Status` enum, `CreatedAt`)
   - `TestSession` (`Id`, `ProjectId`, `PrdDocumentId`, `CurrentStep` enum, `Status` enum: Running/WaitingClarification/Completed/Failed, `CreatedAt`)
   - `ClarificationQuestion` (`Id`, `TestSessionId`, `QuestionText`, `Severity` enum: High/Medium, `UserAnswer`, `IsResolved`)

2. Trong `E2E.Infrastructure/Persistence/AppDbContext.cs`:
   - Cấu hình quan hệ khóa ngoại (Foreign Keys) và Index cho `Project.OwnerId` và `TestSession.ProjectId`.
   - Tuyệt đối KHÔNG hardcode Connection String trong `AppDbContext` hay `appsettings.json` (dùng cấu hình qua `IConfiguration` / User Secrets).

3. Tạo thêm 1 mẫu `ProjectRepository` minh họa cách query có kiểm tra `OwnerId` lấy từ `ICurrentUserService` (lấy từ JWT Claims) để chống lỗ hổng IDOR.

Sau khi viết xong, hãy:
- Chạy `dotnet build` xác nhận không có lỗi.
- Giải thích bằng tiếng Việt: (a) Vì sao `EncryptedPassword` không được lưu plain-text, (b) `OwnerId` và Index giúp gì cho bảo mật và hiệu năng, (c) Đặt 1 câu hỏi kiểm tra ngược về cách chặn IDOR trong `.NET`.
```

---

### Bước 3 (10 phút — Áp Dụng Thẳng Vào `cam2g` Ngày Mai)
Mở đúng **1 Controller** trong repo `cam2g` hiện tại của em và tự kiểm tra 2 câu hỏi:
1. Các endpoint `GET / PUT / DELETE` có đang kiểm tra `UserId / Role / Đơn vị` từ JWT Token không, hay chỉ lấy thẳng theo `id` truyền từ client?
2. Các chuỗi kết nối DB hoặc API key đang nằm ở đâu, có bị đẩy nhầm lên Git không?

#### 🤖 Prompt Mẫu Cho Bước 3 (Kiểm Toán Bảo Mật & Phân Quyền Trên `cam2g`):
```markdown
Đóng vai Senior .NET Security Auditor (chuyên kiểm tra theo chuẩn OWASP Top 10 & Principle of Least Privilege).

Hãy kiểm tra file Controller và Service `.NET` dưới đây (thuộc dự án nội bộ, đã ẩn danh thông tin nhạy cảm) theo đúng 4 tiêu chí sau và trình bày ngắn gọn bằng tiếng Việt:

1. **Kiểm tra lỗ hổng IDOR / Broken Access Control:** Có endpoint nào nhận `id` từ Route/Query/Body rồi truy vấn thẳng DB mà KHÔNG đối chiếu với `UserId / Role / Đơn vị` lấy từ JWT Claims không? Nếu có, chỉ rõ tên hàm/dòng code và viết giúp tôi 3-5 dòng code kiểm tra quyền an toàn.
2. **Kiểm tra Over-posting / Lộ dữ liệu:** Endpoint có trả về thẳng Entity DB hoặc nhận thẳng Entity DB làm input (thay vì DTO) dẫn đến lộ trường nhạy cảm hoặc cho phép sửa nhầm trường không?
3. **Kiểm tra Secrets & Logging:** Có chỗ nào hardcode password/key/connection string hoặc ghi log chứa token/mật khẩu/thông tin nhạy cảm không?
4. **Tóm tắt 1 điểm tôi cần hiểu nhất** trong file này để tự tin giải thích lại nếu Tech Lead hoặc đồng nghiệp hỏi trong buổi review.
```

---

## ⚡ CHECKLIST HOÀN THÀNH BÀI HỌC 01
- [ ] Trả lời đúng 3 câu `PSM I` và 2 câu `AWS SAA-C03` ở trên.
- [ ] Chạy Prompt Bước 1 tạo xong khung `E2E-SaaS` + `docs/DoD.md` + `dotnet build` xanh.
- [ ] Chạy Prompt Bước 2 tạo xong 5 Entity cốt lõi trong `E2E.Domain` + `AppDbContext` + chống IDOR.
- [ ] Chạy Prompt Bước 3 kiểm tra 1 Controller thực tế trong `cam2g`.
