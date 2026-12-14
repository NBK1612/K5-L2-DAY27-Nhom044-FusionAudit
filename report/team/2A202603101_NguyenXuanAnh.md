# Báo cáo cá nhân — Nguyễn Xuân Anh - 2A202603101

## 1. Thông tin thành viên

- Họ tên: Nguyễn Xuân Anh
- MSSV: 2A202603101
- Email: anhxuannguyen001@gmail.com
- Bí danh & vai trò trong nhóm: P5 — Điều phối (giữ giờ các mốc T1–T6, tổng hợp `report/team/group_report.md`, làm 5 slide `ket-qua/present.pdf`; phụ trách máy CVAT `sequence_04`)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Đề xuất và kiểm chéo từ bảng sức khỏe 41 track (`track_health_01..04.csv`) các ngưỡng `car_size_range: {l: [3.0, 6.0]}` (40/41 track xe con có chiều dài `4.21–4.90 m`, tách biệt hoàn toàn với `sequence_04 track 5` = `9.50 m`), `no_support_frames: 3` với `min_points: 10` (40 track bình thường đều có `≥ 336` điểm LiDAR thân xe, còn `sequence_04 track 90` có `0` điểm liên tục 8 frame `f4–11`), và kiểm nhận khoảng tách vận tốc `moving_speed_ms: 1.0` giữa 24 track xe đỗ (`0.36–0.75 m/s`) và 16 track xe chạy (`6.77–13.36 m/s`).
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): `sequence_04`, frame 5, `track 5`, `cam05` — cờ `size_plausible` **đúng**: cuboid khai báo chiều dài `l = 9.50 m` (`w = 1.77 m`, `h = 1.50 m`) suốt 20 frame (`f0–19`), nhưng khi mở Task `D27-T044-seq04` trên CVAT thấy cả trên point cloud 3D (216 điểm thân xe chỉ trải dài `4.77 m`) lẫn ảnh `cam05` đây chỉ là xe con bình thường, hai đầu hộp thừa trống rỗng → lỗi người gán nhãn (`LBL`). Cùng lượt kiểm tra tại frame 5 `cam05`, xác nhận thêm cờ `no_support` của `track 90` (`f4–11`) **đúng**: bên trong cuboid có `0` điểm LiDAR thân xe và trên ảnh `cam05` là mặt đường trống không có xe (box ma / ghost → `MDL`/`LBL`).
- Một lần đổi ý khi thấy số liệu mới: Ban đầu nhìn `track_health_04.csv` thấy `sequence_04 track 5` có `l_mean = 9.50 m` kèm `median_residual_px = 8.5 px`, tôi từng nghĩ đây có thể là xe dài thật (xe buýt/xe tải) hoặc `cam05` đang bị lệch nhẹ hình chiếu. Sau khi đối chiếu bảng `camera_summary.csv` (`seq04 cam05` xe đỗ `3.08 px`, xe chạy `2.31 px`, gap `−0.78 px` — cảm biến hoàn toàn đạt), đo phạm vi cụm LiDAR thật trong hộp (`4.77 m`) và nhìn trực tiếp trên CVAT frame 5 `cam05`, tôi đổi kết luận: không Hold hay Rework cảm biến `cam05`, mà **Release phần cảm biến `sequence_04`** và chỉ **Rework riêng nhãn 3D `track 5` và `track 90`**.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: Đặt độ lệch hình chiếu trung vị (px) của **xe đỗ** cạnh **xe chạy** trên cùng một camera và kiểm tra có bước nhảy theo frame hay không. Nếu lệch calibration (góc/vị trí gắn camera sai), độ lệch không phụ thuộc vận tốc nên xe đỗ và xe chạy lệch gần như nhau (`seq01 cam03`: xe đỗ `15.85 px` vs xe chạy `13.28 px`; `seq05 cam01` f12: xe đỗ ~`14 px`, xe chạy ~`13–16 px`). Nếu lệch đồng bộ thời gian, xe đỗ đứng yên nên vẫn khớp (`seq03 cam05`: `2.08 px`, max theo frame `3.52 px`), còn xe chạy càng nhanh càng trượt khỏi thân xe (`9.59 px`, gap `+7.51 px`, riêng `track 10` và `track 8` lệch `74–80 px`).

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/` và `report/team/`:
  - `ket-qua/flags_04.csv`: cập nhật và xác nhận 2/2 cờ đúng (`checked=yes`, `correct=yes`) cho `size_plausible` (`track 5`, f0–19) và `no_support` (`track 90`, f4–11).
  - `ket-qua/audit_log.csv`: 2 lượt xác nhận trực quan trên CVAT với `reviewer = P5` (dòng 18–19: `sequence_04`, frame 5, `cam05`, `track 5` và `track 90`).
  - `ket-qua/present.pdf`: biên soạn và xuất trọn bộ 5 slide thuyết trình 16:9 (0 ảnh dữ liệu, có biểu đồ SVG và bảng số liệu nhất quán với `ket-qua/`).
  - `report/team/group_report.md`: tổng hợp toàn bộ báo cáo nhóm 5 mục (ngưỡng `lock-d27`, precision `seq01..04`, hold-out `sequence_05`, quyết định bàn giao và đóng góp thành viên).

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nhiều khả năng là **lệch đồng bộ thời gian (time-sync)** giữa camera và LiDAR/nhãn 3D. Trong khoảng trễ thời gian $\Delta t$, xe đỗ không di chuyển nên hình chiếu vẫn khớp, còn xe đang chạy đã dịch chuyển một quãng $v \cdot \Delta t$ nên hộp cuboid bị trượt khỏi thân xe trên ảnh. Mã nguyên nhân gốc: **`SNS`** (lệch đồng hồ/trigger cảm biến) hoặc **`PRC`** (quy trình ghép timestamp dữ liệu).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Vì `sequence_05` là tập **hold-out** dùng để kiểm chứng khách quan khả năng tổng quát hóa của bộ ngưỡng và luật trên dữ liệu chưa từng thấy. Nếu sửa ngưỡng sau khi đã xem kết quả `sequence_05`, bộ kiểm tra sẽ bị rò rỉ dữ liệu / quá khớp (overfit) vào chính tập kiểm tra, làm mất giá trị đánh giá độ tin cậy thực tế.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân có thể là: (1) **hoán đổi ID (`ID swap`)** giữa hai xe khác nhau ở hai frame liền kề khiến tâm track nhảy sang xe kia, hoặc (2) **lỗi vẽ/đặt sai vị trí cuboid (`bad box` / nhảy nhiễu 1 frame)** làm hộp bật ra khỏi thân xe hiện tại. Để phân biệt chỉ với **1 lượt mở ảnh trên CVAT**: mở tại **frame xảy ra cú nhảy** (so với vị trí frame trước đó) — nếu cuboid sau khi nhảy đang ôm khít một **chiếc xe khác** (và track của xe kia thường tráo ngược về vị trí cũ) thì là **ID swap**, còn nếu cuboid nằm lệch vào vùng trống hoặc kéo sai vị trí quanh cùng một xe thì là **lỗi đặt box đơn lẻ**.
