# Team · Day 27

## Thông tin nhóm

- Tên nhóm (mã nhóm): Nhom044 (T044)
- Lớp / Level: L2
- Nhánh thực hiện: B
- Repo nhóm: `K5-L2-DAY27-Nhom044-FusionAudit`

## Thành viên

Điền đầy đủ thành viên (4–5 người). Dùng cột `Bí danh` (`P1` … `P5`) khi ghi cột `reviewer` trong `ket-qua/audit_log.csv`.

| STT | Họ tên | MSSV | Email | Bí danh | Vai trò |
| --: | ------ | ---- | ----- | ------- | ------- |
|   1 | Lê Ngọc Dũng       | 2A202603103 | — | P1 | Trưởng guideline (chốt ngưỡng `thresholds.yaml`, ghi lý do từ phân bố) |
|   2 | Nguyễn Bảo Khánh   | 2A202603191 | — | P2 | Người chạy lệnh (`labkit`, `fusion_checks_l2.py`, giữ tên tệp) |
|   3 | Bùi Quang Huy      | 2A202603201 | — | P3 | Trưởng nhật ký (`audit_log.csv`, giữ quỹ 30 lượt) |
|   4 | Nguyễn Sỹ Kiên     | 2A202603245 | — | P4 | Trưởng QC (`qc6.csv`, kiểm mỗi nhận định có một con số) |
|   5 | Nguyễn Xuân Anh    | 2A202603101 | — | P5 | Điều phối (giữ giờ, 5 slide) |

Chia sequence 01–04 cho các máy: một sequence chỉ nằm trên một máy CVAT; ai mở ảnh của sequence nào thì sang máy đó. Trưởng nhật ký là người duy nhất ghi `audit_log.csv` để quỹ 30 lượt không bị đếm trùng.

Chia máy CVAT (quỹ lượt dự kiến):

- P2 Nguyễn Bảo Khánh: `sequence_01` (6 lượt) + `sequence_05` hold-out (6 lượt)
- P1 Lê Ngọc Dũng: `sequence_02` (6 lượt)
- P4 Nguyễn Sỹ Kiên: `sequence_03` (6 lượt)
- P5 Nguyễn Xuân Anh: `sequence_04` (6 lượt)
- P3 Bùi Quang Huy: không giữ máy, giữ `audit_log.csv`

## Ghi nhận T1 · Ba nhân chứng (frame 0, sequence 01)

- Xe đỗ track: `track_id` 1 (0,58 m/s): cuboid ôm khít cụm điểm LiDAR; độ lệch hình chiếu cam01 1,0 px, cam05 1,4 px (ngoài khung cam03).
- Xe chạy track: `track_id` 7 (13,05 m/s): cuboid ôm khít cụm điểm LiDAR; độ lệch hình chiếu cam01 0,8 px, cam03 3,0 px, cam05 2,3 px.
- Nhân chứng đang bất đồng (nếu có): Không. Ở frame 0, độ lệch trung vị xe đỗ / xe chạy là cam01 1,3 / 1,1 px, cam03 1,3 / 1,1 px, cam05 2,1 / 1,2 px, đều ≤ 3,4 px (ngưỡng 0,5° ≈ 9 px), xe chạy không lệch hơn xe đỗ. Kết luận: điểm LiDAR, ảnh và cuboid đồng ý ở frame 0; chưa kết luận cho các frame sau.

## Cá nhân

Mỗi thành viên tạo một báo cáo riêng trong `report/team/` theo dạng:

```text
report/team/MSSV_HoTen.md
```

Ví dụ: `report/team/2A20260001_NguyenVanAn.md`.
