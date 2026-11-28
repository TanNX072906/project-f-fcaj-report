# Bộ Hồ Sơ Báo Cáo & Đánh Giá Đồ Án Cuối Khóa AWS FCAJ — Project F

Thư mục này chứa trọn bộ **Báo cáo Đánh giá Tuân thủ Tiêu chuẩn FCAJ** và các **Tài liệu Bàn giao Bắt buộc (Song ngữ Tiếng Việt & Tiếng Anh)** cho dự án **Project F — Multi-Season Student Club Event Management System on AWS**.

---

## Cấu Trúc Thư Mục (`docs/fcaj-report/`)

```text
docs/fcaj-report/
├── README.md                                        # Mục lục & Hướng dẫn nộp bài trên FCAJ Portal
├── 00-FCAJ_COMPLIANCE_EVALUATION.md                 # Báo cáo Đánh giá Hệ thống Project F theo Rubric FCAJ
├── 01-group-submission/                             # [DÀNH CHO LEADER NỘP LÊN FCAJ SUBMISSION]
│   ├── FCAJ_GROUP_SUMMARY.md                        # File tổng hợp nhóm (.md) song ngữ VI/EN
│   └── project-f-architecture.xml                   # File sơ đồ kiến trúc chuẩn AWS (.xml Draw.io)
├── 02-proposal/                                     # [NỘI DUNG NHÓM DÙNG CHUNG — PROPOSAL]
│   ├── PROPOSAL.vi.md                               # Bản Tiếng Việt (Đầy đủ Cost Estimation & Risk)
│   └── PROPOSAL.en.md                               # Bản Tiếng Anh (English Version)
├── 03-workshop/                                     # [NỘI DUNG KỸ THUẬT CHÍNH — WORKSHOP LAB GUIDE]
│   ├── WORKSHOP.vi.md                               # Hướng dẫn Lab End-to-End, Testing & Clean-up (VI)
│   └── WORKSHOP.en.md                               # End-to-End Reproducible Lab, Testing & Clean-up (EN)
├── 04-blogs/                                        # [04 BÀI BLOG CHIA SẺ AWS STUDY GROUP]
│   ├── BLOG_01_LOAD_BALANCER_ON_AWS.vi.md           # Blog 1 (VI): HTTP, HTTPS & Load Balancer
│   ├── BLOG_01_LOAD_BALANCER_ON_AWS.en.md           # Blog 1 (EN)
│   ├── BLOG_02_FINOPS_ECS_FARGATE_OPTIMIZATION.vi.md# Blog 2 (VI): Tối ưu chi phí FinOps cho ECS Fargate & RDS
│   ├── BLOG_02_FINOPS_ECS_FARGATE_OPTIMIZATION.en.md# Blog 2 (EN)
│   ├── BLOG_03_BEDROCK_TIER_ROUTING_FALLBACK.vi.md  # Blog 3 (VI): Định tuyến AI đa tầng trên Amazon Bedrock
│   ├── BLOG_03_BEDROCK_TIER_ROUTING_FALLBACK.en.md  # Blog 3 (EN)
│   ├── BLOG_04_S3_PRESIGNED_URL_UPLOAD.vi.md        # Blog 4 (VI): Upload S3 trực tiếp & trách nhiệm Backend
│   └── BLOG_04_S3_PRESIGNED_URL_UPLOAD.en.md        # Blog 4 (EN)
├── 05-individual-template/                          # [KHUNG CÁ NHÂN TỰ VIẾT — KHÔNG ĐƯỢC TRÙNG LẶP]
│   ├── INDIVIDUAL_REPORT_TEMPLATE.vi.md             # Thông tin SV, Worklog 12 tuần, 3 Events, Self-eval (VI)
│   └── INDIVIDUAL_REPORT_TEMPLATE.en.md             # Individual Report Template: Worklog, Events, Self-eval (EN)
├── 06-PERSONAL_HUGO_WORKSHOP_AUDIT.md               # Báo cáo kiểm toán chi tiết kho Hugo cá nhân (../workshop)
└── 07-aws-configs/                                  # Bộ cấu hình JSON/Draw.io chuẩn hóa đi kèm bài Lab
```

---

## Quy Tắc Sử Dụng Khi Nộp Bài (Theo Quy Định Chính Thức FCAJ)

1. **Phần dùng chung cho cả 3 thành viên** *(được phép copy nguyên văn sang Hugo/Web Workshop cá nhân)*:
   - `02-proposal/PROPOSAL.vi.md` & `PROPOSAL.en.md`
   - `03-workshop/WORKSHOP.vi.md` & `WORKSHOP.en.md`
   - `04-blogs/BLOG_01...`, `BLOG_02...`, `BLOG_03...`, `BLOG_04...` *(Kho có 4 bài tham khảo; khi nộp cần đủ ít nhất 3 bài đã đăng lên Facebook Group [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj) và dán link từng bài đăng vào báo cáo)*.
2. **Phần bắt buộc từng cá nhân tự cá nhân hóa** *(tuyệt đối không copy giống hệt nhau)*:
   - Mở `05-individual-template/INDIVIDUAL_REPORT_TEMPLATE.vi.md` & `.en.md` và viết riêng theo đúng vai trò từng người (**Thành viên 1**: Core/VPC/ECS/OIDC; **Thành viên 2**: Finance/RDS/CloudWatch/SNS/CloudTrail; **Thành viên 3**: Storage/Media/Knowledge/CloudFront/Bedrock) cho 4 mục: **Worklog (Week 1 → Week 12)**, **Events Participated (≥ 3 sự kiện kèm ảnh check-in rõ mặt)**, **Self-evaluation** và **Sharing & Feedback**.
3. **Phần dành riêng cho Trưởng nhóm (Team Leader)**:
   - Nộp thêm `01-group-submission/FCAJ_GROUP_SUMMARY.md` và `01-group-submission/project-f-architecture.xml` tại mục **FCAJ Submission**.
