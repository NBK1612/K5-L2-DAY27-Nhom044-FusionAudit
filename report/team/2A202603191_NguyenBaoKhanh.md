# Báo cáo cá nhân — Nguyễn Bảo Khánh - 2A202603191

## 1. Thông tin thành viên

- Họ tên: Nguyễn Bảo Khánh
- MSSV: 2A202603191
- Email: —
- Bí danh & vai trò trong nhóm: P2 — Người chạy lệnh (`labkit`, `fusion_checks_l2.py`, giữ tên tệp; chủ repo, gắn tag `lock-d27`; giữ máy CVAT `sequence_01` và hold-out `sequence_05`; viết 2 luật nhánh B)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Hai ngưỡng của 2 luật nhánh B. `jump_min_m: 1.0` cho `position_jump`: trên `sequence_01..04`, xe đỗ nhích ≤ 0,14 m/frame (p99), xe chạy lệch khỏi nhịp trung vị của chính nó ≤ 0,3 m; chỉ `sequence_03` track 4 và 6 nhảy 8,4 m ở frame 12, nên 1 m tách sạch hai nhóm. `point_drop_ratio: 0.4` cho `point_drop`: số điểm LiDAR thấp nhất / trung vị của chính track ≥ 0,66 ở mọi track có điểm (thấp nhất `sequence_02` track 7), nên 0,4 chừa biên dưới mức đó.
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): `sequence_01`, frame 8, track 6 (so với track 7), `cam03` — cờ `calib_step` **đúng**. Ở frame 7 box track 6 khớp xe (box u = 1273–1363, xe lộ u = 1288–1363); sang frame 8 xe đỗ track 6 lệch trái ~18 px và xe chạy track 7 (~13 m/s) lệch trái ~23 px. Xe đỗ lệch như xe chạy, bước nhảy xuất hiện đúng một frame rồi giữ tới frame 19, nên đây là calibration (`SNS`), không phải đồng bộ.
- Một lần đổi ý khi thấy số liệu mới: (1) Ở hold-out, cờ `implied_speed` / `position_jump` của track 3 ↔ 8 chỉ ghi frame 14–15 (khoảnh khắc nhảy), ban đầu nghĩ chỉ cần sửa quanh frame 15. Khi đối chiếu toạ độ thấy từ frame 15 ID 3 nằm hẳn trên xe chạy và ID 8 nằm trên xe đỗ, nên mở thêm một lượt ở frame 19 (`cam05`) và xác nhận hoán đổi kéo dài tới cuối sequence → đổi sang Rework track 3 & 8 cho cả đoạn frame 15–19. (2) Khi viết `position_jump`, ban đầu kỳ vọng luật bắt được ID swap giữa hai xe đỗ sát nhau mà `implied_speed` bỏ lọt; số liệu cho thấy hai xe đỗ gần nhất trong `sequence_01..04` cách nhau 7,3 m nên `implied_speed` vẫn bắt được. Nhóm ghi đúng giá trị thật của luật: bắt được box xe chạy dịch 2 m (giả lập: `implied_speed` 33 m/s không bắn, `position_jump` bắn "3,31 m vs usual 1,31 m") và chỉ ra cặp bị hoán đổi.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: So độ lệch hình chiếu của xe đỗ với xe chạy trên cùng camera, cùng frame. Calibration: hai nhóm lệch như nhau và bắt đầu bằng một bước nhảy từ một frame (`sequence_01 cam03` từ f8: xe đỗ ~18 px, xe chạy ~23 px; `sequence_05 cam01` từ f12: xe đỗ track 4 ~14 px, xe chạy track 8 ~13–16 px). Đồng bộ: xe đỗ vẫn khớp còn xe chạy lệch theo tốc độ (`sequence_03 cam05`: xe đỗ ≤ 3,5 px, xe chạy track 8 tăng từ 9,6 px ở f0 lên 118,5 px ở f15).

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`:
  - `scripts/fusion_checks_l2.py`: 2 luật nhánh B `position_jump` và `point_drop` (commit `681c55f`), kiểm bằng chạy lại trên `sequence_01..04` (bắt đúng vụ hoán đổi track 4 ↔ 6, `point_drop` 0 cờ sai) và hai lỗi giả lập mà luật cũ bỏ lọt.
  - `ket-qua/thresholds.yaml`: dòng `jump_min_m`, `point_drop_ratio` và `rules_on` (6 ngưỡng gốc do P1 chốt lý do).
  - `ket-qua/track_health_01..04.csv`: chạy `labkit --health` cho cả 4 sequence (commit `5053d18`).
  - `TEAM.md`: mục T1 ba nhân chứng ở frame 0 `sequence_01` (track 1 đỗ, track 7 chạy, mọi độ lệch ≤ 3,4 px).
  - `ket-qua/flags_01.csv`: 2/2 cờ `checked=yes`, `correct=yes` (commit `6534799`).
  - `ket-qua/flags_holdout.csv`: chạy đúng một lần trên `sequence_05` sau tag `lock-d27` (ngưỡng và luật trùng bản đã khoá), xác nhận 5/5 cờ đúng (commit `a317d87`).
  - `ket-qua/audit_log.csv`: 8 lượt `reviewer = P2` do P3 ghi — dòng 20–22 (`sequence_01`, 3 lượt) và dòng 2–6 (`sequence_05`, 5 lượt).
  - Tag `lock-d27` trỏ commit `0b2f587`; task CVAT 105 (`D27-T044-seq01`) và 106 (`D27-T044-seq05`) trên CVAT local v2.85.
- Dùng AI: dùng Claude Code trên số liệu và mã nguồn (viết 2 luật, chạy script, tính độ lệch theo frame/camera). Nhóm kiểm lại gợi ý bằng: chạy luật trên `sequence_01..04` so với 6 luật gốc, giả lập lỗi để thấy luật bắt được cái luật cũ bỏ lọt, và xác nhận mọi cờ bằng lượt mở ảnh trên CVAT trước khi ghi `correct`.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi ở đồng bộ thời gian giữa camera và LiDAR. Mã `SNS` (lệch đồng bộ chấp nhận cả `PRC`). Lý do: calibration sai làm mọi vật lệch như nhau, kể cả xe đỗ. Ở đây chỉ xe chạy lệch, nghĩa là ảnh chụp ở thời điểm khác với lượt quét LiDAR. Xe càng nhanh thì càng lệch, còn xe đỗ đứng yên nên vẫn khớp. Ví dụ đã đo ở `sequence_03 cam05`: xe đỗ lệch ≤ 3,5 px, xe chạy track 8 lệch 9,6 px ở f0 và tăng lên 118,5 px ở f15. Các xe chạy khác nhau sẽ lệch theo tốc độ của từng xe. Lỗi ở camera đó, không phải ở box. Box vẫn ôm khít cụm LiDAR nên không cần sửa nhãn.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để `sequence_05` đúng là dữ liệu chưa thấy. Nếu xem kết quả rồi mới chỉnh ngưỡng, ta sẽ vô tình chỉnh cho khớp đúng các lỗi của sequence này, và tỷ lệ cờ đúng trên hold-out sẽ đẹp giả, không còn ước lượng được bộ kiểm chạy thế nào trên lô mới. Nhóm chốt `thresholds.yaml` và `rules_on` từ phân bố của `sequence_01..04`, gắn tag `lock-d27`, rồi mới chạy `sequence_05` đúng một lần. Nhờ vậy kết quả 5/5 cờ đúng (`calib_step` cam01 0,75°, cặp hoán đổi 3 ↔ 8) mới có giá trị làm bằng chứng. Ngưỡng `calib_step` 0,5° đã được chốt trước, nên lần nhảy 0,75° bị bắt mà không cần chỉnh gì.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: 80 m/s nghĩa là box nhảy khoảng 8 m trong 0,1 s, xe con thật không làm được. Hai nguyên nhân có thể:
     - (a) **Nhầm ID / hoán đổi ID** giữa hai xe (`LBL`). Dấu hiệu: luôn có một track khác nhảy ngược chiều cùng frame, `position_jump` ghi "swap with track …".
     - (b) **Đặt box sai chỗ** ở một frame: kéo nhầm box sang khoảng đường trống, hoặc lệch một đoạn rồi frame sau quay về (`LBL`). Dấu hiệu: chỉ một track nhảy, không có cặp.

     Lượt mở ảnh: mở frame ngay sau bước nhảy, trên camera thấy được cả hai vị trí, và chọn track bị cờ. Nếu box nằm trên một chiếc xe khác có thật (khớp cụm LiDAR), còn box của xe kia nằm trên chỗ xe cũ thì đó là (a), và cần mở thêm frame cuối để xem hoán đổi kéo dài tới đâu. Nếu box nằm chỗ không có xe hoặc không có điểm LiDAR, còn xe thật vẫn ở chỗ cũ, thì đó là (b).

     Ví dụ đã gặp: `sequence_05` frame 15, `cam05`, track 3 (95 m/s). Box 3 nằm trên xe chạy, box 8 nằm trên xe đỗ, và hoán đổi kéo dài tới frame 19, nên đây là (a). Cần sửa track 3 và 8 cho cả đoạn frame 15–19.
