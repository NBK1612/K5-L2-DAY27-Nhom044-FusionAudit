# Báo cáo cá nhân — Bùi Quang Huy - 2A202603201

## 1. Thông tin thành viên

- Họ tên: Bùi Quang Huy
- MSSV: 2A202603201
- Email: —
- Bí danh & vai trò trong nhóm: P3 — Trưởng nhật ký (ghi `ket-qua/audit_log.csv`, kiểm soát quỹ 30 lượt mở ảnh và cập nhật phần giải trình trong `ket-qua/check_report.md`)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: P3 không trực tiếp chốt ngưỡng; vai trò của P3 là duy trì nhật ký, đối chiếu cờ đã xem và báo cáo quỹ lượt với P1. Nhóm giữ `moving_px: 6.0`, `moving_speed_ms: 1.0`, `size_cv: 0.05`, `yaw_jump_deg: 120`, `v_max_car_ms: 50` và `no_support_frames: 3`; P1 là người trực tiếp chốt các ngưỡng từ phân bố của `track_health_01..04.csv`.
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): P3 ghi nhận và tổng hợp các lượt trực quan của P1/P2/P4/P5 thay vì thay thế việc người xem xác nhận. Điển hình, `sequence_03`, frame 2, `track 10`, `cam05`, P4 xác nhận cờ `moving_only` là đúng: xe chạy lệch khỏi thân xe khoảng 80 px, trong khi xe đỗ khớp; đây là dấu hiệu lệch đồng bộ thời gian. P3 ghi đầy đủ lượt này vào `audit_log.csv` với `reviewer=P4`.
- Một lần đổi ý khi thấy số liệu mới: Khi Sequence 02 mới có 0 cờ, P3 ban đầu chỉ ghi từng mẫu camera theo dữ liệu P1 gửi. Sau khi P1 cung cấp số mẫu đầy đủ — 6/6 cuboid hợp lý, 6/6 LiDAR khớp, 5/6 camera lệch nhẹ và 1/6 camera khớp — P3 đổi phần ghi nhận trong `check_report.md` sang kết luận Sequence 02 không có bằng chứng calibration hoặc đồng bộ đủ mạnh và đề xuất giữ ngưỡng, Release Sequence 02.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: So xe đỗ với xe chạy trên cùng camera. Với calibration, xe đỗ và xe chạy cùng lệch một bước ngang gần nhau: Sequence 01 cam03 frame 8 ghi xe đỗ Track 6 lệch trái khoảng 18 px và xe chạy Track 7 khoảng 23 px; Sequence 05 cam01 frame 12 xe đỗ Track 4 lệch khoảng 14 px và xe chạy Track 8 lệch khoảng 13–16 px. Với đồng bộ, xe đỗ khớp còn xe chạy trượt mạnh: Sequence 03 cam05 tại frame 2, xe chạy Track 10 lệch khoảng 80 px trong khi xe đỗ khớp.

## 3. Bằng chứng

- `ket-qua/audit_log.csv`: phụ trách ghi nhật ký 21 lượt mở ảnh trên cả nhóm, trong đó 3 lượt P2 sequence 01, 6 lượt P1 sequence 02, 5 lượt P4 sequence 03, 2 lượt P5 sequence 04 và 5 lượt P2 sequence 05. Tổng quỹ là 21/30 lượt.
- Kiểm tra giới hạn lượt: mỗi sequence không vượt 10 lượt (`sequence_01` 3, `sequence_02` 6, `sequence_03` 5, `sequence_04` 2, `sequence_05` 5); không track nào vượt 3 lượt trong cùng sequence.
- `ket-qua/check_report.md`: ghi kết luận Sequence 02, dữ liệu 6/6 mẫu Cuboid và LiDAR hợp lý, 5/6 camera lệch nhẹ, 1/6 khớp, cùng đề xuất giữ ngưỡng và Release.
- Hỗ trợ P1/P2/P4/P5 tổng hợp con số để hoàn thiện `ket-qua/check_report.md`, `ket-qua/flags_01..04.csv`, `ket-qua/flags_holdout.csv`, `ket-qua/qc6.csv`, `ket-qua/decision.md` và `ket-qua/present.pdf`.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Nhiều khả năng là **lệch đồng bộ thời gian** giữa nhãn LiDAR/cuboid và ảnh camera, nên xe đỗ không di chuyển vẫn khớp, còn xe chạy đã đổi vị trí trong khoảng trễ thời gian và cuboid chiếu trượt khỏi thân xe. Mã nguyên nhân gốc có thể là `SNS` hoặc `PRC`.

2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để giữ Sequence 05 làm hold-out độc lập, không điều chỉnh ngưỡng sau khi thấy kết quả của nó. Khoá ngưỡng trước giờ làm đánh giá có tính công bằng và cho biết bộ luật có phát hiện lỗi trên dữ liệu mới hay không.

3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân có thể là **hoán đổi track ID** làm tâm track nhảy sang xe khác hoặc **cuboid/nhãn sai vị trí ở một frame**. Một lượt mở ảnh cần xem frame tạo ra bước nhảy cùng frame liền trước: nếu cuboid sau khi nhảy khớp xe khác và hai track hoán đổi vị trí thì là ID swap; nếu cuboid đứng lệch khỏi xe thật mà không có hoán đổi hai track thì nhiều khả năng là box sai hoặc lỗi nhãn.
