# Traceability Matrix — TMS

Ma trận truy vết được lập từ 8 GitHub Issues hiện có trong repository. Các liên kết sử dụng số Issue thực tế để mở trực tiếp yêu cầu tương ứng.

| REQ ID | NEED | FEAT | UC | SUPL | Status | Sprint |
|---|---|---|---|---|---|---|
| #3 | NEED-01 — Tự động hóa đăng ký môn học | — | — | — | Open / needs-analysis | Chưa gán |
| #4 | NEED-02 — Minh bạch thông tin đào tạo | — | — | — | Open / needs-analysis | Chưa gán |
| #1 | NEED-01 | FEAT-01 — Đăng ký môn học trực tuyến | #2, #7, #8 | — | Open / needs-analysis | Chưa gán |
| #5 | NEED-01 | FEAT-02 — Xếp thời khóa biểu tự động | Chưa có Issue UC riêng | — | Open / needs-analysis | Chưa gán |
| #6 | NEED-02 | FEAT-03 — Tra cứu thông tin đào tạo | Chưa có Issue UC riêng | — | Open / needs-analysis | Chưa gán |
| #2 | NEED-01 | FEAT-01 (#1) | UC-DK-01 — Sinh viên đăng ký môn học | — | Open / needs-analysis | Chưa gán |
| #7 | NEED-01 | FEAT-01 (#1) | UC-DK-02 — Sinh viên hủy đăng ký môn học | — | Open / needs-analysis | Chưa gán |
| #8 | NEED-01 | FEAT-01 (#1) | UC-DK-03 — Sinh viên xem lịch sử đăng ký môn học | — | Open / needs-analysis | Chưa gán |

## Liên kết truy vết

- NEED-01: [Issue #3](../issues/3)
- NEED-02: [Issue #4](../issues/4)
- FEAT-01: [Issue #1](../issues/1)
  - UC-DK-01: [Issue #2](../issues/2)
  - UC-DK-02: [Issue #7](../issues/7)
  - UC-DK-03: [Issue #8](../issues/8)
- FEAT-02: [Issue #5](../issues/5)
- FEAT-03: [Issue #6](../issues/6)

## Ghi chú về độ bao phủ

1. FEAT-01 đã có task list liên kết trực tiếp tới ba UC con (#2, #7, #8); các UC này cũng mention FEAT cha #1 trong phần Traceability.
2. FEAT-02 và FEAT-03 hiện nêu tên UC trong mô tả nhưng chưa có GitHub Issue UC tương ứng trong tập 8 Issues hiện tại. Vì vậy ma trận đánh dấu rõ là chưa có Issue UC riêng, không tự tạo thêm yêu cầu ngoài phạm vi.
3. Chưa có Issue SUPL và chưa có Sprint/Milestone được gán vào các Issue trong dữ liệu được kiểm tra; các ô này được để trống/chưa gán thay vì suy đoán.
4. Trạng thái trong bảng phản ánh trạng thái GitHub tại thời điểm cập nhật.
