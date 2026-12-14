# Báo cáo cá nhân — NguyenHuuThinh-2A202603308

## 1. Thông tin thành viên

- Họ tên: Nguyễn Hữu Thịnh
- MSSV: 2A202603308
- Email: nguyenhuuthinh.tabu@gmail.com
- Bí danh & vai trò trong nhóm: P2 — Người chạy lệnh (`labkit`, `fusion_checks_l2.py`, cập nhật `flags_01..04.csv`, phụ trách kiểm `sequence_02` và `sequence_03`)

## 2. Phần việc phụ trách và đóng góp cụ thể

- **Ngưỡng đã đề xuất và con số làm căn cứ:** Đề xuất `moving_px = 6.0`, `yaw_jump_deg = 120` và `v_max_car_ms = 50`. Căn cứ: trên `sequence_02` sạch, hiệu moving−static lớn nhất chỉ là `4,5 px`, trong khi `sequence_03 / cam05` đạt `6,3–13,8 px`; 40/41 track có `max_yaw_jump_deg = 0,0°` (trừ track 2 nhảy `180,0°`); tốc độ xe thật tối đa `13,36 m/s` trong khi ID swap vọt lên `84 m/s`.
- **Một cờ đã xem trên CVAT:** `sequence_03` / frame 0 / track 1 (xe đỗ) và track 7 (xe chạy) / `cam05` — **Đúng**. Track 1 khớp sát thân xe (`~1,6 px`), còn track 7 lệch `~15,0 px` so với thân xe trên ảnh; xác nhận lỗi đồng bộ thời gian (`SNS`/`PRC`). Ngoài ra đã xác nhận cờ `implied_speed = 84 m/s` ở frame 12 trên `cam01` là cặp ID swap giữa track 4 và track 6 (`LBL`).
- **Một lần đổi ý khi thấy số liệu mới:** Khi thấy `sequence_03 / cam05` chỉ bị `moving_only` gắn cờ từ frame 0–9 (không kéo dài đến frame 19), ban đầu tưởng lỗi đồng bộ tự hết từ frame 10. Tuy nhiên khi soi bảng từng frame, thấy xe chạy đi xa dần nên góc chiếu thu nhỏ khiến độ lệch pixel giảm dưới 6 px, trong khi hồi quy toàn bộ `cam05` vẫn có độ dốc `+1,981 px/(m/s)`. Vì vậy giữ kết luận `cam05` bị lỗi đồng bộ.
- **Dấu hiệu tin nhất để phân biệt calibration và đồng bộ:** Quan sát đồng thời một xe đỗ và một xe chạy trên cùng một frame của cùng một camera: nếu xe đỗ khớp mà xe chạy trượt ra sau là đồng bộ; nếu cả hai cùng dời ngang một khoảng tương đương là calibration.

## 3. Bằng chứng

- Chạy và lưu `ket-qua/track_health_01..04.csv`, `ket-qua/flags_01..04.csv` (đã cập nhật đầy đủ `checked=yes`, `correct=yes`), và đóng góp 7 dòng kiểm tra `sequence_02` & `sequence_03` (`reviewer = P2`) trong `ket-qua/audit_log.csv`.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi **đồng bộ thời gian (time synchronization)** giữa camera và LiDAR, vì độ lệch chỉ xuất hiện ở vật thể có vận tốc lớn hơn 0. Mã nguyên nhân: **`SNS`** (cảm biến/đồng hồ phần cứng) hoặc **`PRC`** (quy trình ghép timestamp dữ liệu).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Khóa ngưỡng trước khi thấy `sequence_05` giúp giữ tính khách quan của tập hold-out, ngăn việc chỉnh ngưỡng theo đáp án (data leakage) và đo đúng độ chính xác thực tế của bộ kiểm tra khi triển khai trên dữ liệu mới.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân có thể: (1) **ID swap** giữa hai xe gần nhau khiến nhãn nhảy từ xe này sang xe kia trong 0,1 s, hoặc (2) **Lỗi định vị/nhảy hộp 3D** (cuboid bị kéo sai vị trí hoặc gắn nhầm vào một box ma ở xa). Mở 1 lượt ảnh tại frame xảy ra bước nhảy (kèm track ID): nếu thấy hai xe thật hoán đổi ID cho nhau là ID swap; nếu thấy cuboid nhảy tới chỗ không có xe hoặc sai thân xe là lỗi gán vị trí cuboid.
