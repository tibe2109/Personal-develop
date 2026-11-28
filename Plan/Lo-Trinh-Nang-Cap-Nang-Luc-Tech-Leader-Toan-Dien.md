# 🧭 LỘ TRÌNH NÂNG CẤP NĂNG LỰC TECH LEADER TOÀN DIỆN (AI-DRIVEN ERA)
> **Thuộc hệ thống:** Portfolio 2 (`Program 2.1, 2.2 & 2.3`) — [`Plan/02-Portfolio-2-Thuc-Chung-IT-AI-Driven.md`](file:///d:/Solution/Person-develop/Plan/02-Portfolio-2-Thuc-Chung-IT-AI-Driven.md)  
> **Đối tượng may đo:** Hoàng Anh (`tibe2109`) — 7 năm IT thực chiến, Tư duy Hệ thống 9.5/10, Visual Learner, INFP (`Neuroticism 87/100`, `Agreeableness 72/100`)  
> **Cố vấn đồng hành:** Coach Anh & Hội đồng 6 Chuyên cơ (`software_architect_lead`, `pm_agile_specialist`, `social_mastery_influencer`, `deep_psychology_profiler`, `neuroscience_specialist`, `peak_performance_coach`)  
> **Ngày ban hành:** `28/11/2026`

---

## 🎯 I. TÁI ĐỊNH VỊ ĐÚNG VAI TRÒ TECH LEADER (CHỐNG BẪY KỸ SƯ TUỔI 35)

1. **Tech Leader KHÔNG PHẢI là "Siêu nhân gõ code nhanh nhất team":**
   - Ở tuổi 35, việc chạy đua thuộc lòng cú pháp framework mới hay cày đêm sửa từng dòng UI với thế hệ 22–25 tuổi là chiến lược thua chắc.
   - **Định nghĩa chuẩn của Tech Leader:** Là **Nhạc trưởng Kỹ thuật (Technical Force Multiplier)** — người làm cho 4–8 thành viên khác chạy nhanh hơn, ít bug hơn, không giẫm chân lên nhau, và bảo đảm hệ thống sống khỏe trên Production.
2. **5 Trụ cột trách nhiệm cốt lõi của một Tech Leader:**
   - **Tăng năng lực kỹ thuật chiều sâu:** Hiểu bản chất hệ thống (System Mechanics), điểm nghẽn và chi phí đánh đổi (Trade-off).
   - **Định hướng cấu trúc (Architecture Direction):** Vẽ ra khung xương đúng tầm cho dự án, tách ranh giới module sạch sẽ để nhiều người cùng code mà không sập.
   - **Quản lý & Kiểm soát (Technical Governance):** Dùng quy trình, tiêu chuẩn và tự động hóa (CI/CD, Quality Gates, DoR/DoD) để kiểm soát chất lượng thay vì chạy theo nhắc bằng miệng.
   - **Đào tạo (Mentoring & Knowledge Multiplier):** Nâng trình đội ngũ qua Code Review mang tính giáo dục, tài liệu 1 trang, và hướng dẫn tư duy giải quyết vấn đề.
   - **Hỗ trợ thành viên (Servant Tech Leadership):** Tháo gỡ nút thắt kỹ thuật (Unblocking), làm lá chắn dữ liệu bảo vệ team trước áp lực phi lý và tạo môi trường an toàn tâm lý.
3. **Vũ khí & Cạm bẫy đặc thù của hồ sơ INFP:**
   - **Siêu năng lực tự nhiên:** Tư duy Khái niệm & Hệ thống hóa (`9.5/10`), khả năng học trực quan (`Visual Learner`), thấu cảm sâu (`13/20`) giúp kết nối và tạo uy tín tự nhiên (đã chứng minh qua Seminar Playwright #1 & `cam2g` v1.0).
   - **3 Tử huyệt cần khóa chặt:**
     1. *Imposter Syndrome (không bằng ĐH IT):* Chuyển trọng tâm từ bằng cấp sang **Proof-of-Work** (hệ thống thực chiến không sập, ADR rõ ràng, test gate chạy xanh).
     2. *Bẫy Cầu toàn & "Làm hộ cho nhanh" (`Neuroticism 87`):* Dễ ôm hết việc khó về mình để giảm lo âu ➔ Kiệt sức và triệt tiêu cơ hội lớn của Junior.
     3. *Ngại va chạm (`Agreeableness 72`):* Khó từ chối giải pháp tồi hoặc scope creep ➔ Dùng **Fact-Based Shield** (Spec, ADR, Linter/CI, Test Logs) làm trọng tài khách quan thay vì tranh cãi cảm tính.

---

## 🏛️ II. BẢN ĐỒ 5 NHÓM KIẾN THỨC & KỸ NĂNG CỐT LÕI CẦN PHÁT TRIỂN

### NHÓM 1: ĐỊNH HƯỚNG CẤU TRÚC & KIẾN TRÚC PHẦN MỀM (Architecture & Deep Tech)
*Mục tiêu: Đủ tầm thiết kế khung dự án mới, review thiết kế của người khác và nhìn thấy rủi ro trước khi viết code.*

| Mảng Kiến Thức | Nội Dung Cốt Lõi Cần Nắm Vững | Tiêu Chuẩn Áp Dụng Thực Chiến |
| :--- | :--- | :--- |
| **1.1. Kiến trúc Ứng dụng & Tách Module** | • Layered Architecture vs. Clean / Hexagonal Architecture (Ports & Adapters).<br>• **Modular Monolith vs. Microservices** (Hiểu vì sao team <15 người nên chọn Modular Monolith thay vì Microservices).<br>• **DDD Thực dụng:** Bounded Context, Entity vs Value Object, Domain Events để tách ranh giới code giữa các thành viên. | Vẽ được sơ đồ kiến trúc C4 Model (Context, Container, Component) trên 1 trang cho dự án mới trước khi team gõ code. |
| **1.2. Dữ liệu & Hiệu năng Database** | • Thiết kế Schema chuẩn hóa vs Phi chuẩn hóa (Denormalization có chủ đích).<br>• Index B-Tree/Composite Index, đọc hiểu `EXPLAIN ANALYZE`.<br>• Giải quyết bài toán **N+1 Query**, Pagination (Offset vs Cursor), Connection Pooling.<br>• **Transaction & Concurrency:** Isolation levels, Optimistic vs Pessimistic Locking, Idempotency key. | Phát hiện được truy vấn chết người trong PR review; đảm bảo thao tác thanh toán/ghi dữ liệu nhạy cảm không bị double-record khi click đúp. |
| **1.3. Giao tiếp Hệ thống & Tích hợp** | • RESTful API Design chuẩn mực (Status code, Error Envelope thống nhất, Versioning, Backward Compatibility).<br>• AuthN & AuthZ: JWT, Session, OAuth2/OIDC, RBAC/ABAC.<br>• Caching (Cache-Aside, Write-Through, TTL, chống Cache Stampede).<br>• Xử lý bất đồng bộ: Message Queue / Background Job, Retry + Exponential Backoff + Dead Letter Queue (DLQ). | Mọi API đều có Contract rõ ràng (OpenAPI/JSON Schema); tác vụ nặng (>2s) hoặc gửi notification được đẩy sang Queue an toàn. |
| **1.4. NFRs — Tư duy Phi chức năng** | • **Reliability:** Timeout mọi external call, Circuit Breaker, Graceful Degradation.<br>• **Security (OWASP Top 10):** SQLi, XSS, IDOR/BOLA (lỗi phân quyền hay gặp nhất), Secrets Management, Data Masking.<br>• **Observability:** Structured JSON Logging, Correlation/Trace ID xuyên suốt request, Healthcheck & Alerting. | Chuyển câu hỏi từ *"Chạy được chưa?"* sang *"Nếu mạng rớt / DB chậm / 1000 người bấm cùng lúc thì hệ thống phản ứng sao?"*. |
| **1.5. AI-Driven Architecture (`5-Stage AI OS`)** | • Spec-First Engineering & Edge-case Extraction.<br>• **ADR (Architecture Decision Records):** Tài liệu 1 trang ghi nhận quyết định kỹ thuật (Context ➔ Options ➔ Decision ➔ Trade-offs).<br>• AI Context Engineering & Quality Control (chống code rác do AI sinh ra tràn vào repo). | Dùng AI làm đối tác phản biện kiến trúc; lưu tối thiểu 1 file ADR cho mỗi quyết định công nghệ lớn của dự án. |

---

### NHÓM 2: QUẢN LÝ & KIỂM SOÁT DỰ ÁN KỸ THUẬT (Technical Governance & Control)
*Mục tiêu: Hệ thống tự kiểm soát chất lượng bằng quy chuẩn và công cụ tự động, giải phóng bộ não khỏi sự lo âu và micromanagement.*

1. **Kiểm soát Nguồn Code & Chất lượng Tự động (Automated Quality Gates):**
   - **Branching & PR Discipline:** Quy chuẩn nhánh gọn nhẹ (GitHub Flow / Trunk-Based), PR tối đa ~300–400 dòng (PR quá to bắt tách nhỏ, không review kiểu "LGTM").
   - **CI/CD Lính gác cổng:** Formatter + Linter + Type-check + Unit/API Test + **Playwright E2E Quality Gate** (vũ khí sẵn có của em). Chặn merge tự động nếu gate đỏ — *để máy làm người khó tính thay cho cảm xúc INFP*.
2. **Quản trị Phạm vi & Tiến độ Kỹ thuật (Technical Breakdown & Delivery):**
   - **Vertical Slicing (Cắt lát dọc):** Chia task theo luồng giá trị End-to-End chạy được ngay trong tuần đầu (DB ➔ API ➔ UI tối giản) thay vì làm ngang (xong hết DB mới tới API) khiến cuối kỳ mới phát hiện lệch khớp.
   - **DoR (Definition of Ready) & DoD (Definition of Done):** Khóa chặt điều kiện đầu vào (có Spec/Contract/Edge cases) và đầu ra (pass CI + Playwright + có migration rollback + log).
   - **Quản trị Nợ Kỹ Thuật (Tech Debt Register):** Ghi nhận nợ kỹ thuật vào Backlog có gắn nhãn rủi ro; đàm phán với PM dành 15–20% thời gian mỗi Sprint để trả nợ, tránh hệ thống mục nát.
3. **Kiểm soát Phát hành & Sự cố Production:**
   - **Safe Deployment:** Database migration phải tương thích ngược (Expand & Contract pattern), sử dụng Feature Flags cho tính năng lớn để tắt nóng trong 5 giây mà không cần redeploy.
   - **Blameless Post-mortem:** Khi xảy ra bug Production, viết biên bản 1 trang: *Chuyện gì xảy ra ➔ Root Cause (5 Whys) ➔ Cách sửa quy trình/test tự động để lỗi tương tự không bao giờ lặp lại*. Tuyệt đối không mắng mỏ cá nhân.

---

### NHÓM 3: ĐÀO TẠO & NHÂN BẢN NĂNG LỰC TEAM (Mentoring & Engineering Culture)
*Mục tiêu: Biến 1 Tech Lead thành 5-7 thành viên vững tay nghề thông qua truyền đạt có cấu trúc.*

1. **Socratic Mentoring (Hướng dẫn tư duy thay vì code hộ):**
   - Quy tắc **3 Câu Hỏi Vàng** khi thành viên hỏi:
     1. *"Hiện tượng thực tế và log lỗi đang báo gì?"*
     2. *"Giả thuyết của em là gì và em đã kiểm chứng những gì rồi?"*
     3. *"Có 2 hướng A và B như thế này, theo em ưu/nhược điểm từng hướng ra sao?"*
   - Chỉ pair-programming trực tiếp khi thành viên đã tự điều tra nhưng kẹt quá 30–45 phút.
2. **Code Review Như Một Người Thầy (Educational Code Review):**
   - **3 Nhãn phân tầng bắt buộc** (giúp INFP vừa nghiêm khắc vừa không gây tổn thương):
     - `[Blocker]`: Lỗi bảo mật, sai nghiệp vụ, hỏng cấu trúc, gây nghẽn hiệu năng — *Bắt buộc sửa mới merge*.
     - `[Suggestion]`: Cách viết sạch hơn, dễ mở rộng hơn — *Nên sửa hoặc thảo luận*.
     - `[Nit]`: Đặt tên biến, style nhỏ — *Sửa nếu tiện, không chặn PR*.
   - **Luôn giải thích chữ "TẠI SAO" (The Why):** Nêu tác động thực tế (dữ liệu, bảo trì, race condition) thay vì áp đặt sở thích cá nhân.
3. **Đóng gói Tri thức & Onboarding Tự động:**
   - **Repo Living Docs:** README chuẩn (chạy project dưới 10 phút), sơ đồ luồng chính (Mermaid/Excalidraw), file `CONVENTIONS.md` kèm ví dụ `Good vs. Bad` từ chính code của dự án.
   - **Team AI Literacy:** Huấn luyện anh em cách dùng AI viết code theo chuẩn `Spec First ➔ Atomic Task ➔ Review kỹ từng dòng AI sinh ra`, cấm copy-paste mù quáng.
   - **Tech Huddle 20-30 phút / 2 tuần:** Mổ xẻ 1 bug hay nhất tuần hoặc 1 pattern kiến trúc mới áp dụng trong dự án.

---

### NHÓM 4: HỖ TRỢ THÀNH VIÊN & GIAO TIẾP TẠO ẢNH HƯỞNG (Servant Leadership & Stakeholder Comms)
*Mục tiêu: Giữ vững ranh giới công việc cho đội ngũ, thuyết phục sếp/PM bằng dữ liệu và tạo vùng an toàn tâm lý.*

1. **Dịch Ngôn Ngữ Kỹ Thuật Sang Ngôn Ngữ Kinh Doanh (Tech-to-Business Translation):**
   - Khi báo cáo Sếp / PM, luôn trình bày theo cấu trúc **Tác động – Phương án – Đánh đổi (Impact – Options – Trade-off)**.
   - *Ví dụ mẫu:* *"Tính năng X sếp yêu cầu thêm đụng vào luồng phân quyền lõi. Nếu đẩy gấp trong 2 ngày thì độ phủ test chưa đủ và có rủi ro ảnh hưởng module Y; nếu đi theo 2 bước (tuần này ra luồng cơ bản an toàn, tuần sau hoàn thiện phần phụ) thì vừa kịp demo vừa không vỡ hệ thống. Sếp chọn phương án nào?"*
2. **Bảo vệ Ranh giới cho Team (Scope Shield):**
   - Áp dụng **Quy tắc dừng 3–5 giây** trước yêu cầu chen ngang. Đưa mọi yêu cầu phát sinh lên bảng tính năng và yêu cầu PM xác nhận thứ tự ưu tiên (thêm A thì dời B).
3. **Tạo An Toàn Tâm Lý (Psychological Safety):**
   - Khen thưởng hành vi **báo cáo sớm rủi ro/bug**; khuyến khích thành viên dám hỏi "câu hỏi ngốc" mà không sợ bị chê cười.

---

### NHÓM 5: BẢN LĨNH THẦN KINH & KỶ LUẬT THỦ LĨNH (Bio-Neuro Foundation)
*Mục tiêu: Không sụp đổ vì áp lực trách nhiệm; giữ sự điềm tĩnh trước sự cố Production.*

1. **Chống Kiệt Sức Khi Đeo Nhiều Mũ:** Phân bổ thời gian hợp lý của Tech Lead: ~40-50% thiết kế/code phần lõi khó, ~25-30% review/unblock/mentor, ~20-30% phối hợp PM/đặc tả/đảm bảo chất lượng. Không nhận toàn bộ task code CRUD đơn giản về mình.
2. **Giao thức Bình tĩnh Khi Sự Cố (Incident Regulation):** Thở 4-7-8 trước khi gõ lệnh trên Production ➔ Cô lập tác động (Rollback/Feature Flag) trước ➔ Tìm nguyên nhân sau.
3. **Kỷ luật Morning Shield & Gym:** Giữ 30-45 phút buổi sáng để đọc sâu kiến trúc/PSM I trước khi mở tin nhắn công việc; duy trì Gym 3 buổi/tuần để xả Cortisol.

---

## 🗓️ III. LỘ TRÌNH THỰC CHIẾN 90 NGÀY (12 TUẦN — GẮN TRỰC TIẾP DỰ ÁN HIỆN TẠI)

> **Nguyên tắc vàng cho INFP:** Không học chay sách vở dàn trải. Học đúng 1 chủ đề/tuần (30–45 phút Morning Shield) và **áp dụng ngay vào repo dự án công ty đang làm** (`cam2g` v1.1-v1.3 & hệ thống AI Automation).

### 🔹 CHẶNG 1 (TUẦN 1 – 4): CHUẨN HÓA KIỂM SOÁT & HÀNH LANG KỸ THUẬT (CONTROL & GUARDRAILS)
- **Tuần 1 — Bản đồ Kiến trúc & Quy chuẩn Repo:**
  - Vẽ **1-Page Architecture Map** (C4 / Mermaid: Luồng request, DB chính, Tích hợp ngoài) cho dự án hiện tại.
  - Thiết lập **PR Template + Definition of Done (DoD)** ngắn gọn cho team.
- **Tuần 2 — Nâng cấp Nghệ thuật Code Review:**
  - Áp dụng gắn nhãn `[Blocker] / [Suggestion] / [Nit]` trên mọi PR review cho đồng đội; mỗi ngày viết ít nhất 1 comment giải thích *"Tại sao"*.
- **Tuần 3 — Tự động hóa Quality Gate (CI/CD + Playwright):**
  - Đẩy các quy tắc kiểm tra lặp lại (lint, format, typecheck, test smoke Playwright) vào pipeline tự động để giảm tải việc nhắc bằng miệng.
- **Tuần 4 — Viết ADR (Architecture Decision Record) & Chia việc Cắt lát dọc:**
  - Viết 1–2 file ADR đầu tiên cho các quyết định kỹ thuật quan trọng; áp dụng kỹ thuật Vertical Slicing cho Sprint tiếp theo.

### 🔹 CHẶNG 2 (TUẦN 5 – 8): ĐÀO SÂU KIẾN TRÚC & NFRs (SYSTEM DESIGN & RELIABILITY)
- **Tuần 5 — Database Mastery & Query Performance:**
  - Kiểm tra các bảng/truy vấn nặng nhất trong dự án hiện tại bằng `EXPLAIN ANALYZE`, xử lý N+1 query, tối ưu Index & Transaction/Locking.
- **Tuần 6 — Tách Ranh Giới Module & Clean Code Thực Dụng:**
  - Học cách tái cấu trúc (Refactor) các module đang bị phình to/phụ thuộc chéo theo hướng Modular / Bounded Context; viết quy tắc tách lớp rõ ràng (Controller/Handler ➔ Service/UseCase ➔ Repository).
- **Tuần 7 — Resilience, Concurrency & Async Architecture:**
  - Rà soát mọi lời gọi mạng/API bên ngoài (Timeout, Retry, Idempotency); thiết kế chuẩn xử lý tác vụ nền (Queue/Worker) và chống race condition.
- **Tuần 8 — Security (OWASP) & Production Observability:**
  - Kiểm toán phân quyền (IDOR/RBAC), lộ secrets/log nhạy cảm; chuẩn hóa Structured Logging + Correlation ID + cơ chế cảnh báo lỗi.

### 🔹 CHẶNG 3 (TUẦN 9 – 12): ĐÀO TẠO, HỖ TRỢ ĐỘI NGŨ & TỔNG HỢP QUY TRÌNH (LEADERSHIP MULTIPLIER)
- **Tuần 9 — Socratic Mentoring & Unblocking System:**
  - Thực hành 100% nguyên tắc **"Hỏi 3 câu trước khi gợi ý"** với Junior/Mid; ghi nhận các lỗi hay gặp của team thành FAQ nội bộ.
- **Tuần 10 — Team AI-Driven SDLC Playbook:**
  - Chuẩn hóa hướng dẫn giúp team dùng AI sinh code & test Playwright đúng chuẩn (`Spec First ➔ Edge Cases ➔ Human Audit`), biến cả team thành lực lượng AI-native.
- **Tuần 11 — Internal Tech Sharing & Blameless Post-mortem:**
  - Tổ chức 1 buổi chia sẻ ngắn 25 phút cho team về Kiến trúc dự án hoặc Kinh nghiệm tránh lỗi Production vừa gặp.
- **Tuần 12 — Giao tiếp Stakeholder & Tổng kết Proof-of-Work:**
  - Đóng gói toàn bộ sơ đồ kiến trúc, ADR, Quality Gate và kết quả giảm bug/tăng tốc độ release thành **Tech Lead Case Study** phục vụ thăng tiến nội bộ và Portfolio Global (song song lộ trình **PSM I**).

---

## ⚡ IV. BỘ CHECKLIST ĐÁNH GIÁ MỖI TUẦN CỦA TECH LEADER (WEEKLY AUDIT)
1. **Kiến trúc:** Tuần này mình có ngăn chặn được lỗi thiết kế nào trước khi thành code rác không? Có cập nhật sơ đồ/ADR không?
2. **Kiểm soát:** Pipeline CI/Test Gate có chạy ổn định không? Có PR nào bị merge ẩu vì cả nể không?
3. **Đào tạo & Hỗ trợ:** Tuần này mình đã giúp ít nhất 1 thành viên tự hiểu ra vấn đề (thay vì làm hộ họ) chưa?
4. **Sức khỏe & Ranh giới:** Mình có tự ôm việc của anh em đến khuya không? Giấc ngủ & Gym có giữ được không?
