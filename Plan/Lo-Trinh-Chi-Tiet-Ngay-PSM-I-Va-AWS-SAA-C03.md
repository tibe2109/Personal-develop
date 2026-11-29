# 🎯 KẾ HOẠCH CHI TIẾT: SONG HÀNH `PSM I` & `AWS SAA-C03` GẮN THỰC CHIẾN `CAM2G`
> **Dành riêng cho:** Hoàng Anh (`tibe2109`) — 7 năm IT (2-3 năm PM, hiện làm `.NET` `cam2g` + React FE với Linh), Tiếng Anh đọc hiểu còn hạn chế, quỹ thời gian **60–75 phút/sáng** (`Morning Shield`).  
> **Chiến lược đã chốt (`29/11/2026`):** Học **song song cả 2 mạch** theo nhịp bền vững để **áp dụng ngay vào `cam2g` và team mỗi ngày**, không ép thi cấp tốc gây sập nguồn.  
> - **Mục tiêu thi `PSM I`:** Cuối **Tháng 01/2027** (~8 tuần học Thứ 3–5 + Thứ 7).  
> - **Mục tiêu thi `AWS SAA-C03`:** Cuối **Tháng 03 – Đầu Tháng 04/2027** (~14–16 tuần học Thứ 2–4–6 + Thứ 7, bật `ESL +30`).

---

## 🚀 0. LỊCH SONG HÀNH 4 TUẦN ĐẦU TIÊN ("ĐAU ĐÂU CHỮA ĐÓ" TRÊN `CAM2G`)

| Ngày trong tuần | Mạch Học (60–75 phút sáng) | Bài Học Ưu Tiên Trước Nhất | Áp Dụng Ngay Vào `cam2g` Trong Ngày |
| :--- | :--- | :--- | :--- |
| **Thứ 2 – 4 – 6** | **Kỹ thuật `.NET` + `AWS SAA-C03`**<br>*(30p giải phẫu code + 35p AWS)* | • **Tuần 1:** `IAM & Security` (Least Privilege, Auth, Secrets).<br>• **Tuần 2:** `S3 & Presigned URL` (Lưu trữ ảnh/file).<br>• **Tuần 3:** `RDS, Indexing & Redis Caching`.<br>• **Tuần 4:** `VPC Networking & SQS/Async Worker`. | • Soi lại `[Authorize]`, JWT, chống IDOR & giấu secrets trong `.NET`.<br>• Thiết kế API upload/xem ảnh khảo sát mượt cho FE của Linh.<br>• Tối ưu EF Core N+1 query, Index SQL & tác vụ nền. |
| **Thứ 3 – 5** | **Quản trị `PSM I` + Giao tiếp Team**<br>*(35p Scrum + 30p áp dụng)* | • **Tuần 1:** Vai trò Team & *Empiricism* (Minh bạch – Thanh tra – Thích nghi).<br>• **Tuần 2:** *Definition of Done (DoD)* & *Refinement*.<br>• **Tuần 3:** *Sprint Planning*, *Daily Scrum* & chặn Scope Creep.<br>• **Tuần 4:** *Sprint Review*, *Retrospective* & *EBM*. | • Phân rõ vai trò BA/PM vs Dev/TL để hết tự ái vô cớ.<br>• Chốt **API Contract** rõ với Linh (FE) & BA trước khi code.<br>• Thương lượng lại task phát sinh bằng dữ liệu thay vì im lặng ấm ức. |
| **Thứ 7** | **Tổng hợp & Thực hành (60p)** | Làm 15–20 câu quiz + Vẽ sơ đồ 1 luồng của `cam2g`. | Tự tin nắm toàn bộ luồng dữ liệu dự án. |
| **Chủ Nhật** | **Phục hồi & Kết nối** | Nghỉ học kỹ thuật, Gym/Pickleball, dành thời gian bình an cho Linh. | Bảo vệ thần kinh & giữ năng lượng cả tuần. |

---

## 🌐 I. CHIẾN LƯỢC VƯỢT RÀO TIẾNG ANH CHO TỪNG KỲ THI

### 1. Kỳ thi `PSM I` (Scrum.org)
- **Thông số chuẩn:** 80 câu trắc nghiệm (Multiple Choice, Multiple Answer, True/False) | **60 phút** (45 giây/câu) | Đạt **85% (68/80 câu)** | Phí **\$200 USD** | Thi online tại nhà.
- **Lợi thế lớn:** Scrum.org **chính thức cho phép** dùng extension **Google Translate trên trình duyệt Chrome** trong lúc thi nếu tiếng Anh không phải tiếng mẹ đẻ.
- **Bẫy chết người:** 45 giây/câu trôi rất nhanh. Nếu câu nào cũng bấm dịch cả đoạn sẽ **không kịp giờ**.
- **Cách khắc chế:** Học **Scrum Guide 2020 bản song ngữ Anh–Việt** trong 5 ngày đầu để thuộc mặt chữ ~50 thuật ngữ Scrum (*Product Backlog, Sprint Goal, Increment, Definition of Done, Empiricism, Self-managing, Cross-functional...*). Khi thi chỉ dùng Google Translate cho câu nào có cấu trúc ngữ pháp khó.

### 2. Kỳ thi `AWS SAA-C03` (Solutions Architect – Associate)
- **Thông số chuẩn:** 65 câu tình huống dài | **130 phút** | Điểm đạt **720/1000** | Phí **\$150 USD** | Thi qua **Pearson VUE** (KHÔNG có tiếng Việt, **TUYỆT ĐỐI CẤM** dùng Google Translate).
- **Vũ khí hợp pháp bắt buộc bật (`ESL +30 MINUTES`):**
  - Trước khi đặt lịch thi (**bắt buộc phải xin TRƯỚC khi book & thanh toán**), vào tài khoản AWS Certification (`Request Exam Accommodations`) chọn **`ESL +30 MINUTES`** (không cần nộp giấy tờ).
  - Thời gian thi tự động tăng từ 130 phút lên **160 phút (~2.5 phút/câu)** — đủ thời gian đọc chậm và phân tích kỹ!
- **Cách đọc đề khi yếu Tiếng Anh:** Đề thi AWS không kiểm tra văn chương, chỉ lặp đi lặp lại các **cụm từ khóa định hướng đáp án**:
  - *"Most cost-effective"* (Tiết kiệm chi phí nhất) ➔ S3 Lifecycle, Spot Instance, Serverless/Lambda, Fargate.
  - *"Least operational overhead"* (Ít tốn công vận hành nhất) ➔ Managed services (RDS, Aurora, DynamoDB, Lambda, ECS Fargate) thay vì tự cài trên EC2.
  - *"Decouple / Loose coupling"* (Tách rời thành phần) ➔ SQS, SNS, EventBridge.
  - *"High availability / Fault-tolerant"* (Sẵn sàng cao / Chịu lỗi) ➔ Multi-AZ, Auto Scaling Group, ELB, Route 53.
  - *"Least privilege"* (Quyền tối thiểu) ➔ IAM Role, IAM Policy cụ thể, không dùng root / wildcard `*`.
  - *"Encrypt at rest / in transit"* (Mã hóa lưu trữ / truyền tải) ➔ KMS, S3 SSE-KMS, TLS/SSL (ACM).

---

## 📅 II. LỘ TRÌNH CHI TIẾT 30 NGÀY CHINH PHỤC `PSM I` (`29/11 – 28/12/2026`)
*Quỹ thời gian: **60 phút/ngày** (45 phút sáng học/làm đề + 15 phút tối ôn lại câu sai).*

### 🔹 Tuần 1 (`29/11 – 05/12`): Nền Tảng Scrum Guide 2020 (Song Ngữ Anh–Việt)
- **Ngày 1 (`29/11`):** Tải *Scrum Guide 2020* (bản tiếng Anh + bản tiếng Việt). Đọc phần *Definition of Scrum, Empiricism (Transparency, Inspection, Adaptation) & Scrum Values*.
- **Ngày 2 (`30/11`):** Đọc kỹ phần *Scrum Team* (Accountabilities: Developers, Product Owner, Scrum Master — phân biệt rõ **Scrum Master KHÔNG PHẢI Project Manager**).
- **Ngày 3 (`01/12`):** Đọc kỹ phần *Scrum Events*: Sprint & Sprint Planning (3 câu hỏi: *Why, What, How*).
- **Ngày 4 (`02/12`):** Đọc phần *Daily Scrum, Sprint Review, Sprint Retrospective* (nắm rõ ai bắt buộc tham gia, timebox, mục đích từng buổi).
- **Ngày 5 (`03/12`):** Đọc phần *Scrum Artifacts & Commitments*: Product Backlog (*Product Goal*), Sprint Backlog (*Sprint Goal*), Increment (*Definition of Done*).
- **Ngày 6 (`04/12`):** Làm thử *Scrum Open Assessment* trên `scrum.org` (30 câu, miễn phí) dùng Chrome + Google Translate để quen giao diện và tốc độ.
- **Ngày 7 (`05/12`):** Tổng hợp toàn bộ các câu sai ở Ngày 6; đối chiếu lại đúng câu chữ trong *Scrum Guide 2020*.

### 🔹 Tuần 2 (`06/12 – 12/12`): Khóa Chặt Tư Duy Scrum Master & Luyện Đề Mikhail Lapshin
- **Ngày 8 (`06/12`):** Làm *Product Owner Open* & *Scrum Developer Open* (miễn phí trên `scrum.org`) để nắm góc nhìn đa chiều.
- **Ngày 9 (`07/12`):** Luyện 40 câu đầu bộ đề **Mikhail Lapshin (PSM I Quiz - Learning Mode)**; ghi sổ tay các từ khóa tiếng Anh hay gặp.
- **Ngày 10 (`08/12`):** Luyện 40 câu tiếp theo trên Mikhail Lapshin; chú ý các bẫy *"Must / Should / May"* trong Scrum Guide.
- **Ngày 11 (`09/12`):** Đọc chuyên đề *Evidence-Based Management (EBM)* & *Scaling Scrum (Nexus cơ bản)* — thường có 4–6 câu trong đề thật.
- **Ngày 12 (`10/12`):** Luyện 40 câu dạng tình huống: *"Scrum Master nên làm gì khi Product Owner ép thêm việc giữa Sprint / khi sếp yêu cầu báo cáo tiến độ?"*.
- **Ngày 13 (`11/12`):** Làm bài thi thử **Real Mode (80 câu / 60 phút)** lần 1 trên Mikhail Lapshin (bấm giờ thật, chỉ bật dịch câu quá khó).
- **Ngày 14 (`12/12`):** Phân tích 100% các câu sai và câu phân vân ở Ngày 13.

### 🔹 Tuần 3 (`13/12 – 19/12`): Tăng Tốc Độ Đọc Hiểu & Phá Bẫy Đề Thi
- **Ngày 15 (`13/12`):** Luyện 50 câu *Multiple Answer* ("Choose 2" / "Choose 3") — đây là dạng hay mất điểm nhất.
- **Ngày 16 (`14/12`):** Ôn lại 15 câu kinh điển về *Definition of Done (DoD)*, *Product Backlog Refinement*, và *Burn-down chart* (không bắt buộc trong Scrum nhưng hay hỏi).
- **Ngày 17 (`15/12`):** Làm lại *Scrum Open Assessment* trên `scrum.org` — mục tiêu **100% trong dưới 15 phút**.
- **Ngày 18 (`16/12`):** Thi thử **80 câu / 60 phút** lần 2 (bộ đề TheScrumMaster.co.uk hoặc Mikhail Lapshin). Mục tiêu: **≥ 88%**.
- **Ngày 19 (`17/12`):** Rà soát lỗi sai lần 2, lập danh sách **20 câu bẫy hay sai nhất của riêng mình**.
- **Ngày 20 (`18/12`):** Thi thử **80 câu / 60 phút** lần 3. Mục tiêu: **≥ 90%**.
- **Ngày 21 (`19/12`):** Nghỉ nhẹ nhàng, đọc lướt lại *Scrum Guide 2020* bản tiếng Anh (lúc này sẽ thấy đọc rất nhanh vì đã quen từ vựng).

### 🔹 Tuần 4 (`20/12 – 28/12`): Chạy Nước Rút & Thi Thật `PSM I`
- **Ngày 22–24 (`20–22/12`):** Mỗi ngày làm 1 đề **80 câu / 60 phút** + rà lỗi sai. Khi đạt **3 lần liên tiếp ≥ 92–95%** là đủ độ chín.
- **Ngày 25 (`23/12`):** Mua voucher thi `PSM I` (\$200) trên `scrum.org`, kiểm tra kỹ Chrome + Google Translate extension + mạng ổn định.
- **Ngày 26–27 (`24–25/12`):** Ôn nhẹ danh sách 20 câu bẫy hay sai, giữ giấc ngủ đủ 7.5–8 tiếng.
- **Ngày 28 (`26/12` – hoặc 27–28/12):** **THI THẬT `PSM I`!** (Hoàn thành trước `31/12/2026`, chính thức có chứng chỉ quốc tế vĩnh viễn trong năm 2026!).

---

## ☁️ III. LỘ TRÌNH CHI TIẾT 56 NGÀY CHINH PHỤC `AWS SAA-C03` (`01/2027 – 02/2027`)
*Bắt đầu ngay sau khi đỗ `PSM I` (hoặc học song song nhẹ nhàng vào cuối tuần). Quỹ thời gian: **60–75 phút/sáng**.*
*Tài liệu khuyên dùng cho người yếu Tiếng Anh: Khóa **Stephane Maarek (Udemy)** có phụ đề + bộ đề luyện thi **Tutorials Dojo (Jon Bonso)** có giải thích siêu chi tiết.*

### 🔹 Giai đoạn 1 (Tuần 1 – 2): Nền Tảng Bảo Mật, Compute & Storage
- **Ngày 1–3:** **IAM** (Users, Groups, Roles, Policies, STS, Cross-account, MFA, Principle of Least Privilege).
- **Ngày 4–6:** **EC2 & EBS & EFS** (Instance types, Security Groups vs NACL, User Data, EBS Snapshots, EFS cho Linux multi-EC2 vs FSx).
- **Ngày 7–9:** **ELB (ALB, NLB, GWLB) & Auto Scaling Group (ASG)** (Target groups, Health checks, Sticky sessions, Scaling policies).
- **Ngày 10–12:** **Amazon S3** (Storage Classes: Standard/IA/Glacier, Lifecycle Rules, Versioning, Pre-signed URLs, CORS, Bucket Policy, Replication).
- **Ngày 13–14:** Ôn tập + làm 30 câu quiz phần IAM/EC2/S3 (lập sổ tay từ khóa tiếng Anh).

### 🔹 Giai đoạn 2 (Tuần 3 – 4): Database, Networking & Decoupling (Phần hay ra thi nhất)
- **Ngày 15–18:** **VPC Networking** (CIDR, Public/Private Subnet, Route Table, IGW, NAT Gateway, VPC Peering, Transit Gateway, VPC Endpoints — phân biệt Gateway vs Interface Endpoint).
- **Ngày 19–22:** **Databases** (RDS Multi-AZ vs Read Replica, Aurora Global Database, ElastiCache Redis/Memcached, DynamoDB Partition Key/Sort Key/DAX/TTL).
- **Ngày 23–25:** **Decoupling & Serverless** (SQS Standard vs FIFO, DLQ, Visibility Timeout; SNS Fan-out; EventBridge; API Gateway; AWS Lambda).
- **Ngày 26–28:** **DNS, CDN & Containers** (Route 53 Routing Policies, CloudFront + OAC, ECS Fargate vs EKS).

### 🔹 Giai đoạn 3 (Tuần 5 – 6): Security, Monitoring, Migration & Cost Optimization
- **Ngày 29–31:** **Security nâng cao** (KMS, Secrets Manager vs Parameter Store, WAF, Shield, GuardDuty, Macie, Inspector).
- **Ngày 32–34:** **Observability & Audit** (CloudWatch Metrics/Logs/Alarms, CloudTrail, AWS Config, VPC Flow Logs).
- **Ngày 35–37:** **Data Transfer & Hybrid** (Storage Gateway, DataSync, Snowball, Direct Connect vs Site-to-Site VPN).
- **Ngày 38–42:** Rà soát 4 Pillars của *AWS Well-Architected Framework* + Làm hết các bài *Section Quizzes*.

### 🔹 Giai đoạn 4 (Tuần 7 – 8): Luyện Đề Tutorials Dojo & Xin `ESL +30` Thi Thật
- **Ngày 43–44:** Vào AWS Certification Portal **xin `ESL +30 MINUTES` trước khi đặt lịch thi**.
- **Ngày 45–52:** Làm 4–5 bộ đề thi thử **Tutorials Dojo (65 câu / 160 phút)**. Sau mỗi đề dành **2 buổi sáng** chỉ để đọc giải thích *tại sao đáp án đúng và tại sao 3 đáp án kia sai*.
- **Ngày 53–55:** Ôn lại các câu sai; đảm bảo điểm thi thử ổn định **78%–85%** (cao hơn mức 72% của đề thật).
- **Ngày 56:** **THI THẬT `AWS SAA-C03`!**
