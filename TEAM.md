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

| Máy CVAT | Sequence | Quỹ lượt dự kiến |
| --- | --- | ---: |
| P2 Nguyễn Bảo Khánh | `sequence_01` (+ `sequence_05` hold-out) | 6 (+6) |
| P1 Lê Ngọc Dũng | `sequence_02` | 6 |
| P4 Nguyễn Sỹ Kiên | `sequence_03` | 6 |
| P5 Nguyễn Xuân Anh | `sequence_04` | 6 |
| P3 Bùi Quang Huy | — (giữ `audit_log.csv`) | — |

## Ghi nhận T1 · Ba nhân chứng (frame 0, sequence 01)

- Xe đỗ track: ...
- Xe chạy track: ...
- Nhân chứng đang bất đồng (nếu có): ...

## Cá nhân

Mỗi thành viên tạo một báo cáo riêng trong `report/team/` theo dạng:

```text
report/team/MSSV_HoTen.md
```

Ví dụ: `report/team/2A20260001_NguyenVanAn.md`.
