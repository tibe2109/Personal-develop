# 🏗️ KIẾN TRÚC SẢN PHẨM SAAS: AI E2E PLAYWRIGHT TESTING PLATFORM
> **Chuyển hóa từ:** [`D:\Solution\E2E-SKILLS`](file:///D:/Solution/E2E-SKILLS) (`e2e-00-orchestrator` ➔ `e2e-10-reporting-ci`)  
> **Tech Stack thống nhất với công ty:** `.NET` Web API + `React` + `PostgreSQL/SQL Server` + `Redis` + `S3/MinIO` + `Queue (SQS/RabbitMQ)` + `Docker Playwright Runner`  
> **Mục tiêu kép:** Thực hành làm **Tech Lead / Solution Architect** từ trang giấy trắng (áp dụng 100% kiến thức `AWS SAA-C03` & `PSM I`), đồng thời tạo sản phẩm **Proof-of-Work & Thương mại hóa (Portfolio 2 & 3)**.

---

## 1. CHUYỂN ĐỔI MÔ HÌNH: TỪ `SKILL.md` CỤC BỘ ➔ `MULTI-TENANT SAAS`

| Thành phần trong `E2E-SKILLS` (v5 Local) | Chuyển đổi sang Kiến trúc SaaS Production |
| :--- | :--- |
| `e2e/e2e.config.json` & biến môi trường | **Workspace & Secrets Vault:** Lưu DB theo `TenantId/ProjectId`; mật khẩu tài khoản test mã hóa bằng KMS/AES-256 trước khi lưu. |
| `state.json` + `e2e_state.py` | **Workflow State Machine (DB + Queue):** Lưu trạng thái từng bước (`PENDING`, `RUNNING`, `WAITING_CLARIFICATION`, `STALE`, `DONE`, `FAILED`) trong DB; điều phối qua `SQS/RabbitMQ`. |
| `e2e-01-requirements` (đọc PRD & hỏi mơ hồ) | **PRD Parser + Human-in-the-Loop UI:** Upload PRD lên `S3` qua Presigned URL ➔ AI phân tích ➔ Dừng DAG đẩy danh sách câu hỏi mơ hồ lên UI React để BA/PM/QA xác nhận. |
| `e2e-02..05` (Risk, Test Design, Recon, Static Audit) | **AI Agent Workers:** Chạy song song bước `01` và `04`; sinh Test Plan, Ma trận phân quyền (RBAC), Test Cases chuẩn có Oracle truy vết về Business Rule (`BR`). |
| `e2e-06..07` (Sinh code Playwright & Spec Review) | **Code Generator + Static Gate:** Sinh POM + Spec `.ts`, chạy `tsc --noEmit` & lint tự động trước khi đẩy sang Runner. |
| `e2e-08-execution` (Chạy test & Resume) | **Isolated Docker Playwright Runner:** Mỗi lượt chạy bật Container Playwright riêng (cô lập CPU/RAM/Network), Pre-flight check môi trường trước khi chạy, stream tiến độ qua SignalR/SSE. |
| `e2e-09-triage-healing` (Phân loại 3 lỗi & tự vá) | **3-Way Triage Loop:** Phân loại tự động: *(1) Test/Locator Bug* ➔ Self-heal tối đa 3 lần; *(2) System Under Test Bug* ➔ Tạo Bug Report kèm Trace/Video/Network Log; *(3) Env Not Ready / Build thiếu* ➔ Dừng & cảnh báo ngay. |
| `e2e-10-reporting-ci` & `evals/shop-lite` | **Quality Gate Dashboard + Benchmark:** Báo cáo độ phủ `REQ -> TC -> Result` trên React UI; dùng chính bộ `evals/shop-lite` (14 bug mẫu) làm Regression Suite kiểm chứng chất lượng AI của sản phẩm. |

---

## 2. SƠ ĐỒ KIẾN TRÚC 3 TẦNG (3-PLANE ARCHITECTURE)

```
┌─────────────────────────────────────────────────────────────────────────┐
│ 1. CONTROL PLANE (.NET Web API + React FE + PostgreSQL + Redis + S3)    │
│    • AuthN/AuthZ (JWT, RBAC, Multi-Tenant Isolation - chống IDOR)       │
│    • Upload PRD (S3 Presigned URL) & Quản lý Config/Secrets (KMS)       │
│    • Human-in-the-loop Clarification Inbox & Real-time Dashboard (SSE)  │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │ Push Job (SQS / RabbitMQ)
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ 2. ORCHESTRATION & AI PLANE (.NET Background Worker + LLM Gateway)      │
│    • DAG Engine (e2e-00 -> e2e-10) & State Machine                      │
│    • Model Routing (Model nhanh cho Parse/Triage, Model mạnh cho Design)│
│    • Structured Output (JSON Schema) + Token/Quota Tracking per Tenant  │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │ Dispatch Run
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ 3. ISOLATED EXECUTION PLANE (Docker Playwright Sandbox / Self-Hosted)   │
│    • Ephemeral Container (mcr.microsoft.com/playwright) cho mỗi lần chạy│
│    • Pre-flight Healthcheck (chặn chạy khi môi trường SUT chưa sẵn sàng)│
│    • Đẩy Trace, Screenshot, Video, JSONL Results về S3 -> Hủy Container │
│    • (Phase 4) Self-hosted CLI Runner cho hệ thống nội bộ/VPN công ty   │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. LỘ TRÌNH XÂY DỰNG 4 PHASE (KHÔNG NGỢP — 2 BUỔI/TUẦN)

- **Phase 1 (Tuần 1–4 — Core MVP):** Dựng khung `.NET` + `React` + `PostgreSQL` + `S3`. Làm trọn luồng: *Upload PRD ➔ AI tìm điểm mơ hồ & hỏi lại User trên UI ➔ Sinh Kịch bản Test chi tiết + Ma trận phân quyền + Code Playwright tải về*.
- **Phase 2 (Tuần 5–8 — Sandbox Runner & 3-Way Triage):** Dựng **Docker Playwright Runner** + Pre-flight Check môi trường + Vòng lặp **Tự phân tích 3 loại lỗi** (Self-heal test ≤ 3 lần vs. Báo Real Bug vs. Báo Env chưa sẵn sàng).
- **Phase 3 (Tuần 9–12 — Real-time Portal & Quality Gate):** Streaming kết quả qua SignalR/SSE, trình xem Trace/Screenshot ngay trên Web, mã hóa Secrets tài khoản test chuẩn KMS, chạy kiểm chứng bằng bộ `evals/shop-lite`.
- **Phase 4 (Mở rộng thương mại):** Self-hosted Runner (kết nối WebSocket cho mạng nội bộ doanh nghiệp), tích hợp GitHub/GitLab CI Webhook & gói tính phí theo lượt chạy/tài nguyên.
