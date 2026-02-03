# Báo cáo tính năng phần mềm quản lý vườn cây

## 1. Tóm lược trạng thái
- Đã triển khai: chấm công hằng ngày, nhập sản lượng mủ, theo dõi thời tiết, tổng hợp kiểm tra kỹ thuật, tính lương (tạo/sửa/xóa), kho nhập/xuất, đánh giá DRC, phân tích sản lượng, quản lý công nhân, quản lý tài liệu, quy trình phê duyệt (một số loại).
- Chưa triển khai/Thiếu: ứng dụng di động cho tổ trưởng, AI hỏi đáp trên dữ liệu, tối ưu dữ liệu lớn, đính kèm ảnh chứng từ ngay ở biểu mẫu nhập liệu tổ trưởng, quy trình phê duyệt cho bảng lương, cơ chế khóa/mở khóa bản ghi theo yêu cầu quản trị.
- Một phần: “biến động ra/vào” người lao động (đang có trường trạng thái lao động, nhưng chưa có nhật ký sự kiện riêng); “app văn thư” (đã có quản lý tài liệu nội bộ mức cơ bản, chưa chuyên biệt hóa theo quy trình văn thư).

## 2. Chi tiết theo từng yêu cầu bảng biểu
1) Theo dõi sâu bệnh, trang bị, chăm sóc, bón phân vườn cây
- Trạng thái: Đã triển khai
- Màn hình: `src/app/dashboard/agro-monitoring/page.tsx:161`
- Chức năng: ghi nhận theo lô cạo, CRUD, lọc theo tổ, hiển thị các trường: loại sâu bệnh, trang bị, chăm sóc, bón phân.

2) Chấm công hàng ngày và biến động ra/vào của người lao động
- Trạng thái: Đã triển khai chấm công; “biến động ra/vào” ở mức một phần
- Màn hình chấm công: `src/app/dashboard/timekeeping/page.tsx:138`
- Lịch sử + xuất Excel: `src/app/dashboard/timekeeping-history/page.tsx:37`, `src/app/dashboard/timekeeping-history/page.tsx:52`
- Ghi nhận tình trạng làm việc (`working`, `leave`, `sick_leave`, `unpaid_leave`). Biến động ra/vào chưa có nhật ký riêng; trạng thái lao động ở màn hình công nhân có `employment_status`.

3) Nhập liệu sản lượng mủ cho từng đợt thu (từng phần cạo)
- Trạng thái: Đã triển khai
- Màn hình nhập mủ: `src/app/dashboard/latex-input/page.tsx:182`
- Báo cáo mủ, xuất Excel: `src/app/dashboard/latex-report/page.tsx:93`

4) Tổng hợp kiểm tra quy trình, ý kiến chỉ đạo, kết luận họp giao ban
- Trạng thái: Đã triển khai
- Tổng hợp & xuất Excel: `src/app/dashboard/process-summary/page.tsx:156`, `src/app/dashboard/process-summary/page.tsx:199`
- Báo cáo kiểm tra kỹ thuật: `src/app/dashboard/technical-inspections-report/page.tsx:21`, `src/app/dashboard/technical-inspections-report/page.tsx:50`

5) Tính lương và chi lương cho người lao động
- Trạng thái: Đã triển khai phần “tính lương”; “chi lương” chưa có quy trình/ghi nhận riêng
- Màn hình: `src/app/dashboard/salary-calculation/page.tsx:95`

6) Theo dõi thời tiết hàng ngày
- Trạng thái: Đã triển khai
- Màn hình: `src/app/dashboard/weather/page.tsx:183`

7) Nhập kho sản lượng
- Trạng thái: Đã triển khai
- Phiếu nhập kho: `src/app/dashboard/warehouse/page.tsx:603`

8) Xuất kho
- Trạng thái: Đã triển khai
- Phiếu xuất kho: `src/app/dashboard/warehouse/page.tsx:603`

9) Đánh giá hàm lượng mủ DRC
- Trạng thái: Đã triển khai
- Màn hình chất lượng: `src/app/dashboard/quality-control/page.tsx:215`

## 3. Theo các quy trình hỗ trợ
- Quy trình chế biến mủ: Đã có module chế biến (đơn hàng, mẻ, công đoạn, định mức, KCS, thành phẩm).
  - Ví dụ: công đoạn `src/app/dashboard/processing/page.tsx:539`, KCS nhà máy `src/app/dashboard/processing/page.tsx:636`, thành phẩm `src/app/dashboard/processing/page.tsx:701`
- Kiểm tra chất lượng mủ: Đã có (KCS nhà máy và DRC).
- Giám sát, đánh giá quy trình: Đã có (kiểm tra kỹ thuật, tổng hợp chỉ đạo/kết luận).

## 4. Tổng hợp, thống kê, phân tích và báo cáo
- Phân tích sản lượng theo tuần/tháng/quý/năm; so sánh với kế hoạch, biểu đồ: `src/app/dashboard/analytics/page.tsx:113`
- Các báo cáo xuất Excel đã có cho chấm công, kiểm tra kỹ thuật, mủ.

## 5. Phân quyền và quản lý
- Phân quyền theo vai trò (ví dụ giới hạn phạm vi theo tổ cho tổ trưởng/giám đốc nông trường; quyền sửa/xóa cho kỹ thuật): ví dụ chấm công `src/app/dashboard/timekeeping/page.tsx:38`, thời tiết `src/app/dashboard/weather/page.tsx:62`.
- Quy trình phê duyệt: có trang tổng hợp `src/app/dashboard/approval-workflows/page.tsx:26`; đã tích hợp phê duyệt cho “kế hoạch sản xuất” và “DRC”.

## 6. Yêu cầu khác trong tài liệu (chưa làm được)
- Ứng dụng di động cho 60 tổ trưởng (nhập mủ, chấm công, thời tiết…) — (đã làm ở dự án https://github.com/APPMKTVN/rubber-app.git) nhưng chưa đúng với yêu cầu
- AI thông minh hỏi đáp/ phân tích dữ liệu — Trạng thái: Chưa triển khai.
- Tạo data lưu trữ toàn bộ hồ sơ nội bộ (Word/Excel/PDF/…) — Trạng thái: Đã triển khai mức cơ bản (quản lý tài liệu): `src/app/dashboard/documents/page.tsx:67`. “App văn thư” chuyên biệt — Trạng thái: Một phần (chưa có quy trình văn thư chuyên sâu).
- Giải pháp dữ liệu lớn — Trạng thái: Chưa tối ưu (một số API lấy toàn bộ lịch sử, ví dụ chấm công dùng `limit: -1` tại `src/lib/api.ts:630`–`src/lib/api.ts:669`).
- Yêu cầu đính kèm ảnh/biên nhận ở biểu mẫu nhập liệu tổ trưởng — Trạng thái: Chưa triển khai ở form chấm công/nhập mủ (ví dụ form chấm công `src/app/dashboard/timekeeping/_components/timekeeping-form.tsx:71` không có trường tệp đính kèm).
- Phê duyệt/ký xác nhận biểu 5 (bảng lương) bởi Phòng Tài chính Kế toán — Trạng thái: Chưa có luồng phê duyệt riêng cho `salary_sheet` (type đã được định nghĩa trong `src/lib/types.ts:217`).
- Cơ chế “mở khóa” để sửa sai — Trạng thái: Chưa có trường/trạng thái khóa/mở khóa và lịch sử chỉnh sửa theo yêu cầu.


