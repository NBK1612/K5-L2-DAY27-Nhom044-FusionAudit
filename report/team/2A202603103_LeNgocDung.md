# Báo cáo cá nhân — Lê Ngọc Dũng – 2A202603103

## 1. Thông tin thành viên

- Họ tên: Lê Ngọc Dũng
- MSSV: 2A202603103
- Email: 26ai.dungln@vinuni.edu.vn
- Nhóm: Nhom044 (T044), lớp L2, nhánh B.
- Bí danh và vai trò: P1 – Trưởng Guideline; phụ trách đề xuất ngưỡng và kiểm chứng Sequence 02.

## 2. Phần việc phụ trách và đóng góp cụ thể

### 2.1. Xây dựng ngưỡng kiểm định

Tôi chuẩn bị môi trường Python, CVAT Local 2.85.0, tạo Task 43 cho Sequence 02; chạy Track Health trên Sequence 01–04 (41 track), phân tích phân bố và phối hợp kiểm chứng tám luật của nhánh B. Tôi đề xuất giữ các giá trị ngưỡng hiện tại, bổ sung căn cứ định lượng như sau:

| Tham số | Ngưỡng | Căn cứ |
|---|---:|---|
| calib_deg | 0.5° | Tiêu chí bắt buộc của đề bài, không đổi. |
| calib_min_frames | 3 | Hai chuỗi cảnh báo calibration và sync kéo dài 12 và 10 frame; giữ 3 để hạn chế nhiễu ngắn, chưa chứng minh tối ưu. |
| moving_px | 6 px | 11/12 tổ hợp sequence–camera có chênh lệch trung vị dưới 6 px; seq03 cam05 đạt 7.508 px. |
| moving_speed_ms | 1 m/s | 24 track đỗ đủ 20 frame có tốc độ trung vị 0.36–0.75 m/s; 16 track chạy 6.77–13.36 m/s. |
| size_cv | 0.05 | 38/41 track có CV bằng 0; hai track khoảng 0.021; một track 0.1111. Luật thực tế cảnh báo khi biến động từng frame vượt 2 × ngưỡng (10%); biến động lớn nhất 25%, nhóm còn lại không quá 4.352%. |
| yaw_jump_deg | 120° | 40/41 track có mức nhảy góc 0°, seq03 track 2 đạt 180°. |
| v_max_car_ms | 50 m/s | Seq03 track 4 và 6 đạt 84.458 và 84.444 m/s; các track khác không quá 14.067 m/s. |
| no_support_frames | 3 | Seq04 track 90 thiếu hỗ trợ liên tục 8 frame (4–11); giữ 3 để lọc nhiễu ngắn. |
| min_points | 10 | 40 track còn lại có số điểm hỗ trợ tối thiểu từ 336; track 90 bằng 0. |
| match_gate_px | 120 px | Giữ mặc định; chưa đủ thống kê các detection bị loại để hiệu chỉnh. |
| car_size_range | l: 3–6 m; w: 1.4–2.3 m; h: 1.2–2.2 m | Chiều dài trung bình nhóm còn lại 4.21–4.90 m, seq04 track 5 đạt 9.50 m; giữ giới hạn rộng/cao theo mẫu vì chưa có phân bố đầy đủ. |
| jump_min_m | 1 m | Mức vượt bước di chuyển trung vị của seq03 track 4/6 là 8.390405/8.399188 m; các track khác không quá 0.117261 m. |
| point_drop_ratio | 0.4 | 40 track đủ điều kiện có tỷ lệ điểm tối thiểu/trung vị từ 0.66349; track 90 có trung vị 0, do no_support xử lý. |

Kết quả chạy sáu luật gốc: 8 flag. Khi bật thêm position_jump và point_drop, kết quả là 10 flag (seq01: 2; seq02: 0; seq03: 6; seq04: 2). Hai flag mới của position_jump tại seq03 track 4 và 6, frame 11–12, có thể cùng phản ánh sự kiện hoán đổi ID đã được implied_speed cảnh báo. point_drop không phát sinh flag. Đây là kết quả thuật toán ban đầu. Theo check_report.md cuối T3, nhóm đã xác nhận đúng 10/10 cờ; hai luật implied_speed và position_jump cùng phản ánh sự kiện hoán đổi ID, không phải các lỗi độc lập.

### 2.2. Kiểm chứng trực quan Sequence 02

Sequence 02 không có flag từ tám luật, vì vậy không có cờ của sequence được phân công để đánh dấu đúng/sai. Thay vào đó, tôi trực tiếp kiểm tra sáu mẫu có độ lệch cục bộ hoặc có giá trị đối chiếu trên CVAT:

| Lượt | Frame | Camera | Track ID | Residual (px) | Hình chiếu camera | LiDAR | Cuboid |
|---:|---:|---|---:|---:|---|---|---|
| 1 | 10 | cam03 | 8 | 18.72 | Lệch nhẹ | Khớp | Hợp lý |
| 2 | 8 | cam01 | 8 | 12.79 | Lệch nhẹ | Khớp | Hợp lý |
| 3 | 8 | cam03 | 8 | 9.35 | Lệch nhẹ | Khớp | Hợp lý |
| 4 | 12 | cam05 | 10 | 8.69 | Lệch nhẹ | Khớp | Hợp lý |
| 5 | 1 | cam03 | 7 | 8.10 | Khớp | Khớp | Hợp lý |
| 6 | 11 | cam05 | 1 | 7.56 | Lệch nhẹ | Khớp | Hợp lý |

Kết quả: 6/6 Cuboid hợp lý; 5/6 mẫu camera lệch nhẹ; 6/6 mẫu LiDAR khớp. Chưa phát hiện lỗi nghiêm trọng trong sáu mẫu. Độ lệch tâm hình chiếu cục bộ không đủ để xác định calibration hoặc đồng bộ. Tôi đề xuất giữ ngưỡng hiện tại và Release Sequence 02 trong phạm vi bằng chứng hiện có, và nhóm đã thống nhất Release cả ba camera của Sequence 02 trong qc6.csv và decision.md. Sáu lượt P1 đã được ghi trong audit_log.csv. Không coi sáu mẫu này là sáu flag đã xác nhận.

### 2.3. Điều chỉnh nhận định khi có số liệu mới

Ban đầu, kết quả 0 flag của Sequence 02 có thể khiến người kiểm tra cho rằng không còn bất thường. Tuy nhiên, phân tích chi tiết phát hiện track 8 tại frame 10, cam03 có residual 18.72 px. Vì vậy, tôi không dựa riêng vào số flag mà bổ sung kiểm tra trực quan. Kết quả mẫu này là camera lệch nhẹ, LiDAR khớp, Cuboid hợp lý; chưa đủ căn cứ hạ ngưỡng hoặc kết luận lỗi hệ thống. Sau khi nhóm xác minh các cờ, bộ ngưỡng được giữ nguyên và khóa tại tag `lock-d27` (commit `0b2f5872589bab15b27d88d4a8fc266f2b063822`). Nội dung thresholds.yaml tại tag và nhánh main trùng khớp.

### 2.4. Phân biệt calibration và đồng bộ

- Calibration: seq01 cam03, frame 8–19, trung vị độ lệch theo frame của xe đỗ 18.78 px và xe chạy 20.41 px. Cả hai nhóm đều lệch, phù hợp giả thuyết sai hiệu chuẩn.
- Đồng bộ: seq03 cam05, frame 0–9, xe đỗ 2.06 px và xe chạy 12.62 px. Xe chạy lệch nhiều hơn rõ rệt, phù hợp giả thuyết sai đồng bộ thời gian.

Dấu hiệu đáng tin nhất là so sánh xe đỗ và xe chạy trên cùng camera, cùng khoảng frame, kết hợp kiểm chứng ba nhân chứng. Các số liệu trên hỗ trợ giả thuyết nguyên nhân; tôi không trực tiếp xác minh các cờ của sequence do thành viên khác phụ trách.

### 2.5. Kết quả cuối cùng của nhóm và đánh giá bộ ngưỡng

Tôi hoàn thiện thêm `check_report.md` theo phân công bổ sung của nhóm. Trên Sequence 01–04, nhóm xác nhận 10/10 cờ đúng (precision 100% trên các cờ đã xem); point_drop không có cờ nên precision không xác định (0/0). Sau khi khóa ngưỡng, theo hồ sơ nhóm, P2 chạy holdout Sequence 05 và xác nhận đúng 5/5 cờ: một cờ calibration cam01 frame 12–19 (0.75°), hai cờ implied_speed (95 và 91 m/s) và hai cờ position_jump (9.46 và 9.09 m) liên quan cùng sự kiện hoán đổi ID track 3/8 tại frame 14–15. Tổng cộng nhóm ghi nhận 15/15 cờ đúng trên năm sequence, sử dụng 21/30 lượt theo decision.md. Đây là kết quả chung của nhóm, không phải các lượt tôi trực tiếp thực hiện. Precision không chứng minh recall hoặc ngưỡng tối ưu; không hiệu chỉnh ngưỡng dựa trên holdout.

## 3. Bằng chứng

- `ket-qua/thresholds.yaml`: bộ ngưỡng P1, lý do định lượng và tám luật được kích hoạt; nội dung khớp phiên bản tại tag `lock-d27`.
- `ket-qua/track_health_01.csv` đến `track_health_04.csv`: cơ sở phân bố 41 track.
- `ket-qua/flags_01.csv` đến `flags_04.csv`: kết quả 10 flag của tám luật.
- `ket-qua/camera_summary.csv`: so sánh residual xe đỗ và xe chạy.
- `ket-qua/branch_b_diagnostics.csv`: căn cứ cho hai ngưỡng bổ sung.
- `ket-qua/audit_log.csv`: sáu lượt P1 tại Sequence 02; `ket-qua/qc6.csv` và `ket-qua/decision.md`: quyết định Release Sequence 02 của nhóm.
- `ket-qua/check_report.md`: bảng precision và giải trình giữ ngưỡng do P1 hoàn thiện theo phân công bổ sung.
- `ket-qua/flags_holdout.csv`: năm cờ holdout đã được nhóm xác nhận; P2 phụ trách, không phải lượt kiểm tra cá nhân P1.
- Sử dụng AI hỗ trợ đọc mã nguồn, phân tích CSV, đề xuất ngưỡng, tạo script kiểm chứng và dự thảo báo cáo. Kiểm lại bằng cách chạy mã nguồn nhóm trên dữ liệu cục bộ, đối chiếu baseline và tự quan sát CVAT. Việc sử dụng AI cần tuân thủ sự cho phép của Coach; đã có ảnh giao diện CVAT được gửi trong quá trình trao đổi, cần báo Coach nếu không phù hợp quy định và không tiếp tục chia sẻ ảnh. Không dùng nhận định của AI từ ảnh làm bằng chứng kiểm định.
- Giới hạn: P1 không trực tiếp xác minh các flag của sequence khác hoặc holdout Sequence 05; kết quả chung lấy từ hồ sơ nhóm. Chưa chứng minh ngưỡng tối ưu hoặc recall.

## 4. Exit ticket (3 câu)

### 1. Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?

Nhiều khả năng là sai đồng bộ thời gian giữa camera và LiDAR (Time Sync), vì đối tượng chuyển động thay đổi vị trí giữa hai thời điểm ghi nhận còn xe đỗ ít thay đổi. Mã nguyên nhân SNS nếu thuộc hệ thống cảm biến/đồng bộ; PRC nếu phát sinh từ xử lý hoặc ghép dữ liệu. Cần kiểm tra timestamp và so sánh residual theo vận tốc trên cùng camera để phân biệt, không kết luận chỉ từ một mẫu.

### 2. Vì sao phải khóa ngưỡng trước khi chạy sequence 05?

Sequence 05 là dữ liệu holdout để đánh giá khả năng tổng quát hóa của luật và ngưỡng đã chọn từ sequence 01–04. Khóa ngưỡng trước bằng tag lock-d27 ngăn việc chỉnh ngưỡng theo kết quả holdout, giúp đánh giá khách quan và tái lập được. Chỉ chạy một lần theo quy định.

### 3. Cờ implied_speed báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.

Hai giả thuyết là (1) hoán đổi Track ID giữa hai xe, (2) nhãn Cuboid bị nhảy vị trí do gán sai tâm đối tượng. Chọn frame ngay sau bước nhảy và camera nhìn rõ track bị cảnh báo, gắn lượt mở ảnh với track đó. Đối chiếu vị trí Cuboid với xe thực trên ảnh, điểm LiDAR và quỹ đạo số liệu trước/sau bước nhảy. Nếu hộp vẫn khớp một xe khác nhưng ID đổi đối tượng thì nghi ID switch; nếu hộp lệch khỏi xe và cụm điểm thì nghi lỗi vị trí nhãn. Một lượt có thể chưa đủ để khẳng định, khi đó ghi chưa đủ bằng chứng.
