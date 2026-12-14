# Bảng đúng/sai của bộ kiểm tra · Day 27

Nhóm 044 – L2 – Nhánh B. Tổng hợp từ `flags_01..04.csv`, `audit_log.csv` và số liệu phân tích Sequence 01–04.

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | 01 | 1 | 1 | 1 | 0 | 1/1 | cam03, frame 8–19, 1.10°; SNS |
| moving_only | 03 | 1 | 1 | 1 | 0 | 1/1 | cam05, frame 0–9, gap 9.7 px; kiểm tra mở rộng sau frame 9; SNS/PRC |
| size_plausible | 04 | 1 | 1 | 1 | 0 | 1/1 | Track 5: cuboid dài 9.50 m, xe khoảng 4.8 m; LBL |
| size_drift | 01 | 1 | 1 | 1 | 0 | 1/1 | Track 3, frame 10–19: dài 4.35 → 5.44 m, tăng 25%; LBL |
| yaw_flip (do luật size_drift bắn) | 03 | 1 | 1 | 1 | 0 | 1/1 | Track 2, frame 6–9: đảo hướng 180°; LBL |
| implied_speed | 03 | 2 | 2 | 2 | 0 | 2/2 | Track 4 và 6, frame 11–12, 84 m/s; LBL |
| no_support | 04 | 1 | 1 | 1 | 0 | 1/1 | Track 90, frame 4–11, dưới 10 điểm; quan sát frame 5 không có xe hoặc điểm thân xe; MDL/LBL |
| position_jump (nhánh B) | 03 | 2 | 2 | 2 | 0 | 2/2 | Track 4 và 6, frame 11–12, bước nhảy 8.45/8.44 m; cùng sự kiện hoán đổi ID với implied_speed; LBL |
| point_drop (nhánh B) | 01–04 | 0 | 0 | 0 | 0 | N/A (0/0) | Không phát sinh cờ; chưa đánh giá precision |
| **Tổng** | **01–04** | **10** | **10** | **10** | **0** | **10/10 (100%)** | Theo cờ được nhóm xác nhận, không phải 10 sự kiện lỗi độc lập |

## Sequence sạch (nếu có) và ngưỡng đã chỉnh vì nó

Sequence 02: không có cờ từ bộ tám luật; 6/6 mẫu kiểm tra có cuboid hợp lý và LiDAR khớp; 5/6 hình chiếu camera lệch nhẹ theo quan sát, 1/6 khớp. Residual tâm hình chiếu của sáu mẫu lần lượt là 18.72, 12.79, 9.35, 8.69, 8.10 và 7.56 px. Không đồng nhất độ lệch tâm này với độ lệch mép quan sát trực quan; chưa có phép đo mép để xác nhận mức ≤ 5 px cho từng mẫu.

Chênh lệch trung vị xe chạy–xe đỗ lớn nhất theo frame là 4.482 px, thấp hơn ngưỡng 6 px; góc lệch tương đương lớn nhất 0.2369°, thấp hơn ngưỡng 0.5°. Chưa phát hiện lỗi nghiêm trọng trong phạm vi mẫu, chưa đủ bằng chứng kết luận calibration hoặc đồng bộ. P1 đề xuất giữ nguyên bộ ngưỡng và Release Sequence 02; quyết định cuối cùng do nhóm thống nhất. Không thay đổi ngưỡng chỉ để phù hợp với sequence này.

## Phân biệt đồng bộ và calibration

- **Calibration – Seq01, cam03:** tại frame 8, P2 ghi nhận xe đỗ Track 6 lệch trái khoảng 18 px và xe chạy Track 7 lệch trái khoảng 23 px. Hai nhóm cùng lệch sau bước nhảy; cờ `calib_step` từ frame 8–19, 1.10° (SNS).
- **Đồng bộ – Seq03, cam05:** xe đỗ có trung vị residual theo frame tối đa khoảng 3.52 px trong frame 0–15, trong khi residual Track 8 đang chạy tăng từ 9.59 px (frame 0) lên 118.51 px (frame 15), với 73.77 px tại frame 12. P4 trực tiếp ghi nhận ở frame 2 và 12 xe chạy lệch mạnh còn xe đỗ khớp; phù hợp giả thuyết đồng bộ (SNS/PRC).
- **Mở rộng kiểm tra:** `moving_only` tự động báo frame 0–9; P4 kiểm tra bổ sung frame 12 và xác nhận dấu hiệu vẫn tồn tại sau frame 9. Số liệu frame 15 là kết quả thuật toán, không phải lượt quan sát trực quan. Không tự sửa khoảng frame của cờ gốc.

## Ghi chú nhánh B và kiểm soát hồ sơ

- `position_jump` bổ sung bằng chứng cho sự kiện hoán đổi ID Track 4/6, không tính là hai sự kiện lỗi mới độc lập.
- `point_drop` không phát sinh cờ nên không thể suy ra precision 100%.
- Audit Log hiện có 16 dòng kiểm chứng; P3 đối chiếu toàn bộ lượt mở thực tế và ngân sách trước khi khóa. Tổng precision trên các cờ đã xem không chứng minh recall hay chất lượng tuyệt đối của toàn bộ dữ liệu.
- Nhánh C: không áp dụng (nhóm chọn B).
- Bộ ngưỡng đề xuất giữ nguyên; chỉ xác nhận đã khóa khi nhóm kiểm tra checkpoint và tạo tag `lock-d27` theo quy định.
