# Guideline v0 · Day 24

**Phạm vi:** cuboid Shape theo frame; lớp `Car`, `Truck`, `Bus`, `Pedestrian`, `Cyclist`; vật có tâm trong 50 m. Kích thước tính bằng mét, yaw theo CVAT/lab. Kiểm point cloud và camera khi có; giữ ID khi chỉnh, ghi audit khi thêm/xóa.

## Quy tắc gán nhãn

- **[R-NHA-01] Hướng:** xác định đầu xe bằng camera/dấu hiệu vật thể, kể cả xe đứng yên. Sai yaw ≤30° đạt; >30°–90° ghi `E1/chinh`, >90° ghi `E1/nang`. Không rõ đầu xe: chuyển phân xử.
- **[R-NHA-02] Đáy:** so `z − h/2` với mặt đường ước lượng từ điểm nền bên cạnh. Hở/chìm >0,30 m ghi `E2/chinh`; thiếu điểm nền thì chuyển phân xử.
- **[R-NHA-03] Kích thước:** so dài/rộng/cao với vật và khoảng lớp theo bảng Day 13. Sai bất kỳ chiều nào >15% hoặc ngoài khoảng lớp ghi `E3/chinh`; không suy rộng phần bị che nếu thiếu bằng chứng.
- **[R-NHA-04] Điểm thưa/hộp ma:** <5 điểm trong hộp kích hoạt kiểm tra, không tự kết luận sai. Chỉ ghi `E6/chinh` khi điểm thuộc nền/vật khác và camera/góc khác không xác nhận vật; nếu chưa rõ, phân xử.
- **[R-NHA-05] Car/Truck:** dùng taxonomy Day 13 và chỉ năm lớp cố định. Xe con là `Car`, xe chở hàng là `Truck`, xe buýt là `Bus`; van/bán tải hoặc vật bị che không phân biệt được thì phân xử. Sai lớp đã xác nhận ghi `E4` (Pedestrian↔Cyclist: `nang`, còn lại: `chinh`).

## Mã lỗi và mức mặc định

Mã chuẩn: `E1` sai hướng (`nang` nếu ngược đầu, còn lại `chinh`); `E2` sai đáy; `E3` sai kích thước; `E4` sai lớp (`nang` với Pedestrian↔Cyclist); `E5` thiếu vật trong 50 m (`nang` ở ≤30 m); `E6` hộp ma; `E7` lệch tâm rõ (thường >0,30 m; Gold: BEV-IoU [0,50; 0,70)); `E8` sai `occluded` theo Day 13 (`nhe`). Mã khác mặc định `chinh`. Không thêm E9/E10 trong v0.

Với `occluded`, dùng định nghĩa/ngưỡng 15–20% của Day 13; ca chưa rõ thì phân xử. Mỗi lỗi audit ghi frame, ID, lớp, mã, mức và bằng chứng cụ thể trong `ghi_chu`. Không ghi suy đoán là lỗi xác nhận. Giữ snapshot từng lượt; chỉ áp dụng thay đổi sau khi nhóm duyệt.
