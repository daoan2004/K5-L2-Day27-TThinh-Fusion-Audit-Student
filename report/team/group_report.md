# Báo cáo nhóm · Day 27

## 1. Thông tin nhóm

- Tên nhóm: TThinh
- Lớp / Level: L2A
- Nhánh thực hiện: C (bao gồm bảng xe đỗ/xe chạy Nhánh B, CUSUM ước lượng điểm nhảy calibration, hồi quy tuyến tính độ lệch theo tốc độ và recall có mẫu số)
- Danh sách thành viên, MSSV và phân công vai: xem [TEAM.md](../../TEAM.md) (nhóm 3 thành viên: Nguyễn Minh Triết `2A202603279`, Nguyễn Hữu Thịnh `2A202603308`, Đào Bình An `2A202603264`).

## 2. Tóm tắt ngưỡng và kết quả kiểm định

- **Bảng ngưỡng khóa tại tag `lock-d27`:** xem [ket-qua/thresholds.yaml](../../ket-qua/thresholds.yaml) (`calib_deg: 0.5` giữ nguyên tiêu chí lô; 6 ngưỡng đều có lý do rút từ phân bố `track_health_01..04.csv`).
- **Kết quả kiểm tra trên `sequence_01..04`:** xem [ket-qua/check_report.md](../../ket-qua/check_report.md).
  - Tổng số cờ phát hiện: **8 cờ** (tương ứng **7 sự cố lỗi thật**).
  - Precision toàn bộ kiểm tra: **8/8** (không có báo động giả).
  - Recall ước lượng (Nhánh C): **7/7** sự cố xác nhận được.
  - Phân tách Calibration vs Đồng bộ:
    - `sequence_01 / cam03` (f8–19): **Calibration (`SNS`)** — xe đỗ lệch 18,8 px, xe chạy lệch 20,4 px; hồi quy `px = -0,127·v + 13,21`; CUSUM bắt chính xác điểm nhảy tại **frame 8**.
    - `sequence_03 / cam05` (f0–9): **Đồng bộ thời gian (`SNS`/`PRC`)** — xe đỗ khớp 2,08 px, xe chạy lệch 9,59 px (f0–9: hiệu moving−static 9,7 px); hồi quy `px = +1,981·v + 1,28`.
  - `sequence_02`: **0 cờ**, kiểm tra 2 lượt CVAT xác nhận sequence sạch, giữ `moving_px = 6.0` và `calib_min_frames = 3` để tránh báo động giả ở nhiễu đơn frame (≤ 4,5 px).
- **Quỹ lượt mở ảnh đã dùng:** `18 / 30` lượt (seq01: 4, seq02: 2, seq03: 5, seq04: 3, seq05: 4; tối đa 2 lượt/track, chi tiết tại [ket-qua/audit_log.csv](../../ket-qua/audit_log.csv)).

## 3. Kết quả sequence kiểm tra (sequence 05)

- Đã chạy `fusion_checks_l2.py` **đúng 1 lần** trên `data/sequence_05` với bộ ngưỡng khóa tại `ket-qua/thresholds.yaml` → xuất [ket-qua/flags_holdout.csv](../../ket-qua/flags_holdout.csv) với **3 cờ**, xác nhận bằng 4 lượt mở ảnh: **Precision = 3/3 (0 cờ sai)**.
  1. `calib_step` trên `cam01` (frame 12–19): góc lệch trung vị **0,75°** (> 0,5°), xe đỗ lệch 12,4–16,2 px và xe chạy lệch 10,4–13,0 px; CUSUM bắt chính xác bước nhảy tại **frame 12** (`7,4` → `65,4`); hồi quy `px = -0,197·v + 7,91` → xác nhận **lệch Calibration (`SNS`)**.
  2. `implied_speed` trên Track 3 (`95 m/s`) và Track 8 (`91 m/s`) tại frame 14–15: hoán đổi vị trí giữa xe đỗ `(18,9; -6,1)` và xe chạy `(13,6; 1,8)` tại frame 15 → xác nhận **ID swap (`LBL`)**.
- `cam03` (2,29/2,62 px) và `cam05` (2,18/2,09 px) không có lỗi cảm biến.

## 4. Quyết định bàn giao và điều kiện

Tổng hợp quyết định theo đơn vị nhỏ nhất (chi tiết trong [ket-qua/qc6.csv](../../ket-qua/qc6.csv) và [ket-qua/decision.md](../../ket-qua/decision.md)):

- **`sequence_01`**: Rework `cam03` f8–19 (`SNS`, hiệu chuẩn lại ≤ 0,5°) và Rework Track 3 f10–19 (`LBL`, khóa chiều dài 4,35 m). Các camera và track còn lại: **Release**.
- **`sequence_02`**: **Release** toàn bộ sequence (sạch, 0 cờ, 2 lượt kiểm khớp).
- **`sequence_03`**: Rework `cam05` f0–9 (`SNS`/`PRC`, đồng bộ lại timestamp), Rework Track 2 f6–9 (`LBL`, sửa yaw lật 180°) và cặp Track 4–6 f11–12 (`LBL`, sửa ID swap). `cam01`/`cam03` (cảm biến) & các track còn lại: **Release**.
- **`sequence_04`**: Rework Track 5 f0–19 (`LBL`, chỉnh chiều dài 9,50 m về 3,0–6,0 m) và Rework Track 90 f4–11 (`MDL`/`LBL`, xóa box ma 0 điểm LiDAR). Cảm biến 3 camera & các track còn lại: **Release**.
- **`sequence_05`**: Rework `cam01` f12–19 (`SNS`, hiệu chuẩn lại ≤ 0,5°) và Rework cặp Track 3–8 f14–15 (`LBL`, sửa ID swap). `cam03`/`cam05` (cảm biến) & các track còn lại: **Release**.

## 5. Tổng hợp đóng góp và phần nâng cao

- Chi tiết đóng góp cá nhân và 3 câu Exit ticket của từng thành viên nằm tại:
  - [2A202603279_NguyenMinhTriet.md](2A202603279_NguyenMinhTriet.md)
  - [2A202603308_NguyenHuuThinh.md](2A202603308_NguyenHuuThinh.md)
  - [2A202603264_DaoBinhAn.md](2A202603264_DaoBinhAn.md)
- Nhóm tập trung hoàn thiện trọn vẹn chuẩn **Nhánh C** (CUSUM + hồi quy tuyến tính + bảng tách xe đỗ/xe chạy + 5 slide PDF) và chưa thực hiện mục điểm cộng tùy chọn `cvat_features.md`.
