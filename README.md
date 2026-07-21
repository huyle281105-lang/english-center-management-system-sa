# Hệ thống Quản lý Trung tâm Ngoại ngữ

> Đồ án môn **Thực hành Phân tích Thiết kế Hệ thống** — Phân tích và thiết kế hệ thống thông tin quản lý trung tâm ngoại ngữ (quản lý học viên, khóa học, lớp học, giảng viên, học phí, kết quả học tập).

## Giới thiệu

Dự án khảo sát nghiệp vụ thực tế của một trung tâm ngoại ngữ và xây dựng đầy đủ các mô hình phân tích thiết kế hướng đối tượng: sơ đồ Use Case (nghiệp vụ và hệ thống), sơ đồ hoạt động, sơ đồ tương tác, sơ đồ lớp chi tiết, sơ đồ tuần tự, thiết kế cơ sở dữ liệu và giao diện người dùng — áp dụng UML theo quy trình phân tích thiết kế hệ thống hướng đối tượng.

Hệ thống bao gồm 19+ chức năng nghiệp vụ, phục vụ 4 nhóm người dùng chính: **Học viên**, **Giảng viên**, **Nhân viên/Giáo vụ**, **Thu ngân**.

## Vai trò của tôi trong nhóm

Nhóm gồm 4 thành viên. Tôi phụ trách **phân tích và thiết kế chi tiết 6/19 chức năng nghiệp vụ** thuộc nhóm chức năng dành cho Học viên:

1. Đăng ký học
2. Đăng nhập
3. Xem kết quả
4. Thanh toán học phí
5. Xem lịch học
6. Vào lớp / Điểm danh

Với mỗi chức năng, tôi thực hiện:
- Thiết kế **sơ đồ lớp chi tiết** (detailed class diagram) — mô tả các lớp đối tượng, thuộc tính, phương thức và quan hệ liên quan đến chức năng
- Thiết kế **sơ đồ tuần tự** (sequence diagram) — mô tả luồng tương tác giữa các đối tượng theo thời gian
- Thiết kế **giao diện người dùng** (UI mockup) tương ứng

👉 Xem chi tiết phần việc của tôi tại: [`03-thiet-ke-chi-tiet/`](./03-thiet-ke-chi-tiet)

## Cấu trúc thư mục

```
├── 01-phan-tich-nghiep-vu/     # Ch.1 — Khảo sát & quy trình nghiệp vụ (chung)
├── 02-use-case-he-thong/       # Ch.2 — Use case, sơ đồ hoạt động, sơ đồ tương tác (chung)
├── 03-thiet-ke-chi-tiet/       # ⭐ Phần tôi phụ trách — 6 chức năng, sơ đồ lớp chi tiết + tuần tự
│   ├── 01-dang-ky-hoc/
│   ├── 02-dang-nhap/
│   ├── 03-xem-ket-qua/
│   ├── 04-thanh-toan/
│   ├── 05-xem-lich-hoc/
│   └── 06-vao-lop-diem-danh/
├── 04-csdl/                    # Sơ đồ lớp & thiết kế CSDL (chung)
├── 05-giao-dien/               # Thiết kế giao diện toàn hệ thống theo vai trò (chung)
└── bao-cao-day-du.pdf          # Báo cáo đầy đủ của cả nhóm
```

Các thư mục `01`, `02`, `04`, `05` là phần chung của cả nhóm (trích trực tiếp từ báo cáo tổng hợp), giúp người xem hiểu bối cảnh toàn hệ thống. Riêng `03-thiet-ke-chi-tiet/` là phần do cá nhân tôi thực hiện.

## Công cụ / Phương pháp sử dụng

- UML (Use Case Diagram, Activity Diagram, Sequence Diagram, Class Diagram)
- Phân tích thiết kế hướng đối tượng (OOAD)
- Thiết kế cơ sở dữ liệu quan hệ

