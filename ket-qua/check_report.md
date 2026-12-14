# Bảng đúng/sai của bộ kiểm tra · Day 27

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | | | | | | | |
| moving_only | | | | | | | |
| size_plausible | | | | | | | |
| size_drift | | | | | | | |
| yaw_flip (do luật size_drift bắn) | | | | | | | |
| implied_speed | | | | | | | |
| no_support | | | | | | | |
| position_jump (nhánh B) | | | | | | | |
| point_drop (nhánh B) | | | | | | | |

Sequence sạch (nếu có) và ngưỡng đã chỉnh vì nó:

Sequence 02: không có cờ từ bộ 8 luật; 6/6 mẫu kiểm tra có Cuboid hợp lý, 6/6 mẫu có LiDAR khớp; 5/6 camera lệch nhẹ và 1/6 camera khớp. Chưa phát hiện lỗi nghiêm trọng hoặc đủ bằng chứng để phân biệt Calibration và Time Sync, nên giữ nguyên bộ ngưỡng đã khóa và đề xuất Release Sequence 02.

Phân biệt đồng bộ và calibration: xe đỗ track … lệch … px, xe chạy track … lệch … px trên cam … frame …–….

Nhánh C: recall = … / … (mẫu số = số lỗi nhóm đã xác nhận; đây là ước lượng).
