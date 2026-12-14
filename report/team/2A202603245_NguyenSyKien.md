# Báo cáo cá nhân — Nguyễn Sỹ Kiên - 2A202603245

## 1. Thông tin thành viên

- Họ tên: Nguyễn Sỹ Kiên
- MSSV: 2A202603245
- Email: nguyenkien18102004@gmail.com
- Bí danh & vai trò trong nhóm: P4 — Trưởng QC (phụ trách `ket-qua/qc6.csv`, `ket-qua/decision.md`, soát nhất quán con số cho báo cáo/slide; phụ trách máy CVAT `sequence_03`)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Rà soát và đối chiếu các ngưỡng `moving_px: 6.0` và `jump_min_m: 1.0` (Nhánh B) từ phân bố `sequence_01..04`: 11/12 cặp `camera × sequence` sạch có chênh lệch trung vị `moving − parked` chỉ từ `-0.78` đến `+1.46 px` (max theo frame ở `sequence_02` là `4.48 px`), tách biệt rõ với `sequence_03 cam05` (`+7.51 px` toàn đoạn, `9.7 px` ở f0–9); tương tự bước nhảy bất thường ở `sequence_03` track 4/6 là `8.39–8.40 m` trong khi mọi track còn lại `≤ 0.12 m`.
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): `sequence_03`, frame 2, `track 10`, `cam05` — cờ `moving_only` **đúng**: trên ảnh `cam05` hộp chiếu của xe chạy `track 10` lệch mạnh khỏi thân xe (~80 px), trong khi các xe đỗ `track 1, 3, 4, 5, 6` vẫn ôm khớp thân xe (trung vị ~2.08 px), chứng minh đây là lỗi đồng bộ thời gian của `cam05` chứ không phải lệch calibration. (Ngoài ra đã trực tiếp xác nhận trên CVAT 4 lượt khác của `sequence_03`: `f12 cam05 track 8`, `f07 cam01 track 2` lỗi `yaw_flip` 180°, và `f11–12 cam03 track 4 ↔ 6` lỗi ID swap.)
- Một lần đổi ý khi thấy số liệu mới: Ban đầu đọc `flags_03.csv` thấy `moving_only` chỉ gắn cờ `cam05` đoạn frame `0–9`, dự định chỉ Rework đoạn f0–9. Khi kiểm tra bảng residual theo từng frame và mở thêm lượt kiểm chứng tại `frame 12` (`cam05`, `track 8`), thấy `track 8` vẫn lệch ~74 px (tăng lên 118.5 px ở f15 theo script) trong khi xe đỗ vẫn khớp (≤ 3.52 px) — trung vị đoạn sau giảm chỉ do các xe chạy khác đi xa dần. Nhờ đó đổi quyết định sang **Rework đồng bộ toàn bộ `cam05` (`f0–19`)** của `sequence_03`.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: So sánh độ lệch hình chiếu (px) giữa **xe đỗ** và **xe chạy** trên cùng một camera. Lệch calibration không phụ thuộc vận tốc nên cả xe đỗ và xe chạy lệch một bước ngang nhau (`seq01 cam03` f08: xe đỗ ~18 px, xe chạy ~23 px; `seq05 cam01` f12: xe đỗ ~14 px, xe chạy ~13–16 px). Lệch đồng bộ phụ thuộc vận tốc nên xe đỗ vẫn khớp (~2 px) còn xe chạy trượt mạnh theo tốc độ (`seq03 cam05`: xe đỗ 2.08 px vs xe chạy 9.59 px, riêng track 10 và track 8 lệch > 74–118 px).

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`:
  - `ket-qua/qc6.csv`: toàn bộ 15 dòng `camera × sequence` cho `sequence_01..05` (tổng 15 cờ xác nhận đúng, 0 cờ sai, nhất quán mã nguyên nhân `LBL`/`SNS` và điều kiện mở lại).
  - `ket-qua/decision.md`: bảng quyết định bàn giao theo đơn vị nhỏ nhất đúng kèm con số bằng chứng và điều kiện Rework cho từng camera/track của `sequence_01..05`.
  - `ket-qua/flags_03.csv`: xác nhận 6/6 cờ (`checked=yes`, `correct=yes`) trên `sequence_03`.
  - `ket-qua/audit_log.csv`: 5 dòng kiểm chứng trực quan trên CVAT với `reviewer = P4` (dòng 7–11, `sequence_03`).

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nhiều khả năng là **lệch đồng bộ thời gian (time-sync)** giữa ảnh camera và dữ liệu LiDAR/nhãn 3D, vì xe đứng yên không đổi vị trí trong khoảng lệch thời gian $\Delta t$ nên vẫn khớp, còn xe đang chạy đã đi thêm một đoạn tỷ lệ với vận tốc nên cuboid chiếu bị trượt khỏi thân xe. Mã nguyên nhân gốc: **`SNS`** (đồng hồ/cảm biến) hoặc **`PRC`** (quy trình đồng bộ timestamp dữ liệu).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để `sequence_05` giữ đúng vai trò **tập kiểm tra độc lập (hold-out)**, đánh giá khách quan xem bộ ngưỡng và luật có tổng quát hóa được trên dữ liệu mới hay không. Nếu chỉnh ngưỡng sau khi thấy kết quả `sequence_05`, bộ kiểm tra sẽ bị **quá khớp (overfit / data leakage)** và kết quả đánh giá không còn phản ánh đúng năng lực phát hiện lỗi khi triển khai thực tế.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân có thể là: (1) **hoán đổi ID (`ID swap`)** giữa hai xe khác nhau ở hai frame liên tiếp làm tâm track nhảy sang vị trí xe kia, hoặc (2) **lỗi vẽ/đặt sai vị trí cuboid (`bad box`)** trên một xe đơn lẻ ở một frame. Một lượt mở ảnh/CVAT để phân biệt: mở ngay tại **frame xảy ra bước nhảy** (đối chiếu với vị trí frame kề trước trong CVAT 3D) để kiểm tra xem cuboid sau khi nhảy có đang ôm khớp một **xe thật thứ hai** khác (và track của xe kia cũng nhảy ngược lại → ID swap) hay đang nằm trơ trọi / lệch hẳn khỏi thân xe (→ lỗi box đơn lẻ).

