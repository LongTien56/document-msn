# Tài Liệu ISO 9001 & ISO 27001 — Bộ Tài Liệu Quản Lý Dự Án

Kho tài liệu quản lý dự án chuẩn hoá theo ISO 9001 (Quản lý chất lượng) và ISO 27001 (An toàn thông tin).

> ⚠️ **Tài liệu nội bộ.** Repository này chứa tài liệu dự án nội bộ (BRD, SRS, kiến trúc hệ thống, thiết kế API, test case, handover). Không chia sẻ ra ngoài khi chưa được phê duyệt.

---

## Cấu trúc

```
Quản Lý Dự Án/
├── BIO/      — Project BIO  (FEV3R Platform 2.0 on AWS)
└── BlinX/    — Project BLX  (PACO Platform 3.0 on Microsoft Azure)
```

Mỗi thư mục dự án gồm 16 tài liệu theo cùng một bộ khung, đánh số theo vòng đời dự án.

## Danh mục tài liệu (áp dụng cho cả hai dự án)

| # | Tài liệu | Giai đoạn |
|---|---|---|
| 00 | README Index | Tổng quan |
| 01 | Project Charter | Khởi tạo |
| 02 | Project Plan | Lập kế hoạch |
| 03 | BRD — Business Requirements Document | Phân tích nghiệp vụ |
| 04 | SRS — Software Requirements Specification | Phân tích yêu cầu |
| 05 | User Stories | Phân tích yêu cầu |
| 06 | Architecture Design | Thiết kế |
| 07 | API Design | Thiết kế |
| 08 | Sprint Board | Thực thi |
| 09 | Test Plan | Kiểm thử |
| 10 | Test Cases | Kiểm thử |
| 11 | Bug Report | Kiểm thử |
| 12 | Test Summary | Kiểm thử |
| 13 | Release Note | Bàn giao |
| 14 | Deployment Checklist | Bàn giao |
| 15 | Handover Document | Bàn giao |

---

## Các dự án

### BIO — FEV3R Platform 2.0 on AWS

Tái nền tảng và mở rộng quy mô nền tảng telemedicine Healthcare-as-a-Service (HaaS) FEV3R cho Bio Inteltech Sdn. Bhd. — phục vụ 300.000+ người dùng tại Malaysia, cho cả khách hàng cá nhân (B2C) và doanh nghiệp (B2B).

| Hạng mục | Chi tiết |
|---|---|
| Mã dự án | `BIO` |
| Thời gian | 01 Sep 2026 – 30 Apr 2027 (8 tháng, 16 sprint) |
| Ngân sách | USD 2.600.000 |
| Quy mô đội | 18 người |
| Mô hình | Hybrid Agile (Scrum + Stage-Gate) |
| Hạ tầng | AWS — `ap-southeast-5` (Malaysia), `ap-southeast-1` (Singapore, DR) |
| Công nghệ chính | Java 21 / Spring Boot 3.3, React 18 + TypeScript, Flutter, Amazon EKS, Aurora PostgreSQL 16, Amazon MSK |
| Phạm vi | 12 module (M01–M12) |

📄 [Xem chi tiết](Quản%20Lý%20Dự%20Án/BIO/00_README_Index.md)

### BLX — PACO Platform 3.0 on Microsoft Azure

Tái nền tảng multi-tenant cho **PACO (Patient And Care Optimiser)** — nền tảng SaaS y tế của Blinx Healthcare phục vụ NHS primary care tại Anh, mở rộng từ 180 lên 900 phòng khám GP và tích hợp sâu với EMIS Web, TPP SystmOne.

| Hạng mục | Chi tiết |
|---|---|
| Mã dự án | `BLX` |
| Thời gian | 01 Sep 2026 – 31 May 2027 (9 tháng, 18 sprint) |
| Ngân sách | GBP 1.850.000 |
| Quy mô đội | 14 người (+ 0,4 FTE Clinical Safety Officer) |
| Mô hình | Hybrid Agile (Scrum + Stage-Gate, có clinical safety gate mỗi release) |
| Hạ tầng | Microsoft Azure — `UK South` (primary), `UK West` (DR), dữ liệu lưu trú tại UK |
| Công nghệ chính | .NET 8 (C#) / ASP.NET Core, React 18 + TypeScript, NHS Design System, AKS, PostgreSQL Flexible Server 16, Azure Event Hubs |
| Phạm vi | 12 module (M01–M12) |

📄 [Xem chi tiết](Quản%20Lý%20Dự%20Án/BlinX/00_README_Index.md)

---

## Quy ước

- **Định dạng:** Markdown (`.md`), UTF-8.
- **Đặt tên file:** `<NN>_<Tên_Tài_Liệu>.md` — số thứ tự hai chữ số theo vòng đời dự án.
- **Ngôn ngữ:** tài liệu kỹ thuật viết bằng tiếng Anh; tài liệu tổng quan/điều hành viết bằng tiếng Việt.
- **Thay đổi:** mọi cập nhật đi qua commit riêng, mô tả rõ tài liệu và mục thay đổi.
