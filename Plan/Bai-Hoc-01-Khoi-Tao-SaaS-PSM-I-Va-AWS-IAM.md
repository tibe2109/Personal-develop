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

### Bước 2 (10 phút): Thiết Kế 4 Bảng Lõi Phase 1 (Database Schema)
Viết 4 Entity đầu tiên trong `E2E.Domain`:
1. **`Projects`**: `Id`, `OwnerId` *(bắt buộc cho phân quyền)*, `Name`, `TargetBaseUrl`, `EnvironmentType` (`Dev`/`Staging`), `CreatedAt`.
2. **`TestAccounts`** *(Ma trận phân quyền test)*: `Id`, `ProjectId`, `RoleName` (`Admin`, `User`, `Viewer`), `Username`, `EncryptedPassword` *(mã hóa trước khi lưu)*, `TenantIdentifier`.
3. **`PrdDocuments`**: `Id`, `ProjectId`, `FileName`, `S3ObjectKey`, `Version`, `Status` (`Uploaded`, `Analyzed`), `CreatedAt`.
4. **`TestSessions` & `ClarificationQuestions`**:
   - `TestSessions`: `Id`, `ProjectId`, `PrdDocumentId`, `CurrentStep` (`01_Requirements`..`10_Report`), `Status` (`Running`, `WaitingClarification`, `Completed`, `Failed`).
   - `ClarificationQuestions`: `Id`, `TestSessionId`, `QuestionText`, `AmbiguitySeverity` (`High`/`Medium`), `UserAnswer`, `IsResolved`.

### Bước 3 (10 phút — Áp Dụng Thẳng Vào `cam2g` Ngày Mai)
Mở đúng **1 Controller** trong repo `cam2g` hiện tại của em và tự kiểm tra 2 câu hỏi:
1. Các endpoint `GET / PUT / DELETE` có đang kiểm tra `UserId / Role / Đơn vị` từ JWT Token không, hay chỉ lấy thẳng theo `id` truyền từ client?
2. Các chuỗi kết nối DB hoặc API key đang nằm ở đâu, có bị đẩy nhầm lên Git không?

---

## ⚡ CHECKLIST HOÀN THÀNH BÀI HỌC 01
- [ ] Trả lời đúng 3 câu `PSM I` và 2 câu `AWS SAA-C03` ở trên.
- [ ] Tạo xong cây thư mục `E2E-SaaS` + file `docs/DoD.md`.
- [ ] Tạo xong 4 file Entity C# cơ bản trong `E2E.Domain` (có `OwnerId / ProjectId`).
- [ ] Kiểm tra 1 Controller phân quyền trong `cam2g` bằng mắt thường.
