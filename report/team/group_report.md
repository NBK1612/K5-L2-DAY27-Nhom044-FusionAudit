# Báo cáo nhóm · Day 27

## 1. Thông tin nhóm

- Tên nhóm: Nhom044 (T044)
- Lớp / Level: L2
- Nhánh thực hiện: B (Vững — bổ sung 2 luật `position_jump`, `point_drop` và bảng độ lệch trung vị xe đỗ / xe chạy theo từng camera)
- Danh sách thành viên, MSSV và phân công vai: xem [TEAM.md](../../TEAM.md)

## 2. Tóm tắt ngưỡng và kết quả kiểm định

- **Bảng ngưỡng đã khóa tại tag `lock-d27`:** xem [ket-qua/thresholds.yaml](../../ket-qua/thresholds.yaml) (`calib_deg: 0.5` giữ nguyên tiêu chí lô; 6 ngưỡng chính + 2 ngưỡng Nhánh B `jump_min_m: 1.0`, `point_drop_ratio: 0.4` đều có lý do rút từ phân bố 41 track trong `ket-qua/track_health_01..04.csv` và `ket-qua/branch_b_diagnostics.csv`).
- **Bảng đúng/sai bộ kiểm tra trên `sequence_01..04`:** xem chi tiết trong [ket-qua/check_report.md](../../ket-qua/check_report.md). Tổng cộng bộ 8 luật phát ra **10 cờ**, nhóm đã xem và xác nhận **10/10 cờ đúng (0 cờ sai)**, tương ứng 7 sự kiện lỗi độc lập (`position_jump` và `implied_speed` cùng bắt sự kiện hoán đổi ID `track 4 ↔ 6` trên `sequence_03`; `point_drop` phát `0/0` cờ).
- **Sequence sạch (`sequence_02`):** `0` cờ trên cả 8 luật; kiểm mẫu trực quan `6/6` lượt cho thấy cuboid hợp lý và LiDAR khớp; chênh lệch trung vị `moving − parked` tối đa theo frame là `4.48 px` (`< 6.0 px`), góc tương đương tối đa `0.24°` (`< 0.5°`). Nhóm giữ nguyên bộ ngưỡng đã chọn và đề xuất **Release** `sequence_02`.
- **Phân biệt calibration và đồng bộ thời gian** (tổng hợp từ `ket-qua/camera_summary.csv` và `ket-qua/audit_log.csv`):
  - **Calibration (`sequence_01`, `cam03`, frame 8–19):** xe đỗ trung vị `15.85 px` và xe chạy trung vị `13.28 px` cùng lệch tương đương nhau (`gap = −2.57 px`); xác nhận trực quan tại frame 8 thấy xe đỗ `track 6` lệch trái ~`18 px` và xe chạy `track 7` lệch trái ~`23 px` (`calib_step = 1.10°`, mã gốc `SNS`).
  - **Đồng bộ thời gian (`sequence_03`, `cam05`, frame 0–19):** xe đỗ trung vị `2.08 px` (tối đa theo frame `3.52 px`) trong khi xe chạy trung vị `9.59 px` (`gap = +7.51 px`; đoạn f0–9 `gap = 9.7 px`); xác nhận trực quan tại frame 2 (`track 10` lệch ~`80 px`) và mở rộng tại frame 12 (`track 8` vẫn lệch ~`74 px`) còn xe đỗ khớp → lệch đồng bộ kéo dài toàn sequence (mã gốc `SNS` / `PRC`).
- **Quỹ lượt mở ảnh đã dùng:** `21 / 30` lượt (chi tiết trong [ket-qua/audit_log.csv](../../ket-qua/audit_log.csv); tuân thủ ≤ 10 lượt/sequence và ≤ 3 lượt/track: `seq01`: 3, `seq02`: 6, `seq03`: 5, `seq04`: 2, `seq05`: 5).

## 3. Kết quả sequence kiểm tra (sequence 05)

Sau khi gắn và đẩy tag `lock-d27`, nhóm giải nén `sequence_05` và chạy [scripts/fusion_checks_l2.py](../../scripts/fusion_checks_l2.py) **đúng 1 lần duy nhất** với `ket-qua/thresholds.yaml` đã khóa, thu được [ket-qua/flags_holdout.csv](../../ket-qua/flags_holdout.csv) gồm **5 cờ** và đã xác nhận trực quan trên CVAT **5/5 cờ đúng (0 cờ sai)** bằng 5 lượt mở ảnh:

1. **`calib_step` — `cam01`, frame 12–19 (`0.75°`, `SNS`):** P2 kiểm tra frame 11 khớp (`u = 681–801` so với xe `679–796`); từ frame 12 cả xe đỗ `track 4` (~`14 px`) và xe chạy `track 8` (~`13–16 px`) cùng lệch trái → xác nhận lỗi calibration `cam01` từ frame 12.
2. **`implied_speed` (`95` / `91 m/s`) và `position_jump` Nhánh B (`9.46` / `9.09 m` so với nhịp thường `0.07` / `0.62 m`) — `track 3` và `track 8`, frame 14–15 (`LBL`):** P2 xác nhận tại frame 14 hai hộp khớp đúng xe (`track 3` xe đỗ, `track 8` xe chạy); sang frame 15 hai track hoán đổi ID cho nhau (chiều dài tráo `4.40 ↔ 4.31 m`) và kiểm tra thêm frame 19 xác nhận lỗi kéo dài hết đoạn **frame 15–19**.
3. **`cam03` và `cam05` (phần cảm biến/hình chiếu):** không phát sinh cờ `calib_step` hay `moving_only`.

## 4. Quyết định bàn giao và điều kiện

Tổng hợp quyết định theo **đơn vị nhỏ nhất đúng** (chi tiết 15 dòng `seq × cam` trong [ket-qua/qc6.csv](../../ket-qua/qc6.csv) và bảng quyết định trong [ket-qua/decision.md](../../ket-qua/decision.md): **7 đơn vị Release**, **8 đơn vị Rework**, **0 đơn vị Hold**):

| Sequence | Đơn vị (nhỏ nhất) | Quyết định | Mã gốc | Điều kiện mở lại |
| --- | --- | --- | --- | --- |
| `sequence_01` | `cam01`, `cam05` (trừ `track 3`) | **Release** | — | — |
| `sequence_01` | `cam03`, frame 8–19 | **Rework** | `SNS` | Hiệu chỉnh ngoại tham số `cam03` đoạn f8–19 đạt độ lệch trung vị ≤ `0.5°` (≤ `9 px`) và `0` cờ `calib_step` |
| `sequence_01` | `track 3`, frame 10–19 | **Rework** | `LBL` | Sửa chiều dài cuboid từ `5.44 m` về ~`4.35 m` ôm khít LiDAR để `size_cv ≤ 0.05` |
| `sequence_02` | Toàn bộ `sequence_02` (`cam01/03/05`, mọi track) | **Release** | — | — |
| `sequence_03` | `cam01`, `cam03` (trừ `track 2, 4, 6`) | **Release** | — | — |
| `sequence_03` | `cam05`, frame 0–19 | **Rework** | `SNS` / `PRC` | Đồng bộ lại timestamp `cam05` với LiDAR toàn sequence để `moving − parked ≤ 6.0 px` |
| `sequence_03` | `track 2`, frame 6–9 | **Rework** | `LBL` | Xoay lại đúng hướng mũi cuboid `180°` để `max_yaw_jump_deg ≤ 120°` |
| `sequence_03` | `track 4` & `track 6`, từ frame 12 | **Rework** | `LBL` | Trả đúng `track_id` từ f12 trở đi để `implied_speed ≤ 50 m/s` và `position_jump ≤ 1.0 m` |
| `sequence_04` | `cam01`, `cam03`, `cam05` (trừ `track 5, 90`) | **Release** | — | — |
| `sequence_04` | `track 5`, frame 0–19 | **Rework** | `LBL` | Cắt chiều dài cuboid từ `9.50 m` về ~`4.8 m` (trong `[3.0, 6.0] m`) |
| `sequence_04` | `track 90`, frame 4–11 | **Rework** | `MDL` / `LBL` | Xóa cuboid ma `track 90` (0 điểm thân xe) và kiểm tra bước lọc điểm LiDAR tiền gán nhãn |
| `sequence_05` | `cam03`, `cam05` (trừ `track 3, 8`) | **Release** | — | — |
| `sequence_05` | `cam01`, frame 12–19 | **Rework** | `SNS` | Hiệu chỉnh ngoại tham số `cam01` đoạn f12–19 đạt ≤ `0.5°` (≤ `9 px`) và `0` cờ `calib_step` |
| `sequence_05` | `track 3` & `track 8`, frame 15–19 | **Rework** | `LBL` | Trả đúng `track_id` suốt f15–19 để `0` cờ `implied_speed` / `position_jump` |

## 5. Tổng hợp đóng góp và phần nâng cao (nếu có)

- **Đóng góp theo vai trò:** P1 Lê Ngọc Dũng (chốt `thresholds.yaml`, bổ sung luật Nhánh B, kiểm chứng `sequence_02`), P2 Nguyễn Bảo Khánh (chạy `labkit` / `fusion_checks_l2.py`, xác nhận `sequence_01` và `sequence_05`, khóa tag `lock-d27`), P3 Bùi Quang Huy (giữ `audit_log.csv` 21/30 lượt, tổng hợp `check_report.md`), P4 Nguyễn Sỹ Kiên (xác nhận `sequence_03`, hoàn thiện `qc6.csv` và `decision.md`), P5 Nguyễn Xuân Anh (điều phối mốc giờ, xác nhận `sequence_04`, hoàn thiện `group_report.md` và 5 slide `ket-qua/present.pdf`).
- Chi tiết đóng góp cá nhân và 3 câu Exit ticket của từng thành viên nằm trong các tệp `report/team/<MSSV>_<HoTen>.md`.
- Phần điểm cộng Xưởng tính năng CVAT: không thực hiện (nhóm ưu tiên hoàn thiện trọn vẹn Nhánh B và kiểm chứng đầy đủ cả 5 sequence).
