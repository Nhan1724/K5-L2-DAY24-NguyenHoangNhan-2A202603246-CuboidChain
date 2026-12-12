# Guideline v1 · Day 24 (Nhóm 36 · N36 · L2)

**Phạm vi:** Cuboid `Shape` theo từng frame (không gán track, không nội suy); 5 lớp cố định `Car`, `Truck`, `Bus`, `Pedestrian`, `Cyclist`; kiểm tra các vật có tâm nằm trong bán kính ngang `≤ 50 m`. Kích thước tính bằng mét (`l, w, h`), `yaw` theo quy ước CVAT/lab (radian từ `+x` ngược chiều kim đồng hồ). Áp dụng từ **vòng 2** theo lịch `ket-qua/schedule_r2.csv` (giữ tác giả và 6 frame mỗi phần việc, đổi chỗ `K1` và `K2`).

> **Nguyên tắc thay đổi:** Chỉ áp dụng các đề xuất có `trang_thai = da_duyet` trong `ket-qua/cr_form.csv` (`DX-01`, `DX-02`, `DX-03`, `DX-04`). Đề xuất `DX-05` (`cho_duyet`) **chưa áp dụng** ở phiên bản này; `[R-NHA-01]` giữ nguyên theo v0.

---

## 1. Quy tắc gán nhãn và kiểm tra (5 Rule ID đo được)

- **`[R-NHA-01]` Hướng đầu xe *(giữ nguyên từ v0; `DX-05` đang `cho_duyet`)*:**
  Xác định đầu xe bằng ảnh camera và dấu hiệu vật thể (đèn pha/đèn hậu, kính chắn gió), kể cả xe đứng yên. Sai `yaw ≤ 30°` đạt; lệch `> 30°` đến `90°` ghi `E1/chinh`; lệch `> 90°` (ngược đầu) ghi `E1/nang`. Không rõ đầu xe: chuyển phân xử.
- **`[R-NHA-02]` Đáy hộp và cổng QC `R_DAY` *(cập nhật theo `DX-01`)*:**
  So đáy hộp `z_bot = z − h/2` với mặt đường `ground_z` ước lượng từ `≥ 12` điểm nền bên cạnh (vòng đệm `+4 m`). Hở hoặc chìm `|z_bot − ground_z| > 0,30 m` ghi `E2/chinh`; thiếu điểm nền (`< 12` điểm) thì chuyển phân xử. Trước khi xuất mỗi snapshot vòng 2 (đặc biệt với xe ở khoảng cách `> 20 m`), bắt buộc chạy `R_DAY` trong `ket-qua/checks.py` và **hạ nguyên khối hộp ở góc nhìn Side** (kéo trong lòng hộp, giữ nguyên chiều cao `h`, không kéo riêng cạnh đáy, không làm nghiêng `rx/ry`) đến khi `|z_bot − ground_z| ≤ 0,30 m`.
- **`[R-NHA-03]` Kích thước và xác minh cờ `R_SIZE` *(cập nhật theo `DX-02`)*:**
  So `(l, w, h)` với thân vật và bảng khoảng chuẩn Day 13 `±15%` (Bảng mục 3). Sai bất kỳ chiều nào `> 15%` so với vật hoặc ngoài khoảng lớp `±15%` ghi `E3/chinh`; không suy rộng phần bị che khuất nếu thiếu bằng chứng. Khi `R_SIZE` gắn cờ `E3` (đặc biệt `Cyclist` có `l < 1,36 m` hoặc `w < 0,42 m`, `Pedestrian` có `l > 1,03 m`), người gán/kiểm phải đối chiếu ảnh camera và cụm điểm 3D để phân biệt che khuất với lỗi co/nới khung: chỉ chỉnh kích thước khi có bằng chứng rõ ràng; nếu chưa đủ bằng chứng camera thì giữ nguyên hộp, ghi `da_sua = khong` kèm số đo `(l, w, h)` cụ thể trong `ghi_chu` và chuyển phân xử (`100%` ca `E3` có số đo).
- **`[R-NHA-04]` Điểm thưa/hộp ma, bảo toàn `box_id` và cổng QC *(cập nhật theo `DX-04`)*:**
  `< 5` điểm LiDAR trong hộp (`R_PTS`) kích hoạt kiểm tra, không tự kết luận sai. Chỉ ghi `E6/chinh` và xóa khi điểm thuộc nền/tường/cây và ảnh camera/góc nhìn khác không xác nhận có vật; nếu chưa rõ thì giữ lại, ghi lý do rõ trong `ghi_chu` và chuyển phân xử (lưu ý kiểm lại sau khi hạ đáy `E2` vì dịch chuyển `z` có thể làm đổi số điểm trong hộp). Khi kiểm chéo `K1`/`K2`, bắt buộc thao tác trực tiếp trên task CVAT gốc của tác giả để **bảo toàn `100%` `box_id`** (không re-import tạo bộ ID mới, mục tiêu `0` dòng `audit_ngoai_mau` do lệch ID).
- **`[R-NHA-05]` Phân lớp 5 lớp cố định và ranh giới `Bus/Truck` *(cập nhật theo `DX-03`)*:**
  Dùng taxonomy Day 13 với đúng 5 lớp: `Car` (xe con), `Truck` (xe chở hàng), `Bus` (xe buýt), `Pedestrian`, `Cyclist`. Van/bán tải hoặc vật bị che không phân biệt được thì chuyển phân xử. Riêng mọi hộp đang gán nhãn `Bus` nhưng có **`l < 8,50 m`** (dưới cận dưới `10,0 m − 15%`) hoặc **`w < 2,12 m`** bắt buộc phải mở ảnh camera đối chiếu đặc điểm thân xe (thùng hàng kín vs dãy cửa kính hành khách) trước khi chốt `Bus` hay đổi sang `Truck`; nếu thiếu ảnh camera thì ghi `cho_phan_xu`. Sai lớp đã xác nhận ghi `E4` (`Pedestrian ↔ Cyclist`: `nang`; các cặp khác: `chinh`).

---

## 2. Quy trình cổng QC vòng 2 và ghi nhật ký (`DX-01`, `DX-04`)

1. **Chạy cổng QC trước khi chuyền lượt:** Trước khi xuất `r2_L<n>_T.csv`, `r2_L<n>_K1.csv`, `r2_L<n>_K2.csv`, chạy `python ket-qua/checks.py <snapshot> --data-vf "<Data-VF>"`.
2. **Xử lý cờ bắt buộc (`R_DAY`, `R_SIZE`, `R_PTS`):**
   - `R_DAY` (`E2`): Hạ toàn bộ về `0` cờ (trừ ca thiếu điểm nền chuyển phân xử).
   - `R_SIZE` (`E3`) & `R_PTS` (`E6`): Sửa ngay nếu đã xác minh trên camera; nếu chưa có camera hoặc còn mơ hồ thì ghi rõ lý do giữ lại và số đo trong `ghi_chu`.
   - `R_CLASS` (`E4`): Dùng ưu tiên kiểm tra các ca `Bus` ngắn (`l < 8,50 m`) theo `[R-NHA-05]`; không chặn chuyền tự động trên các cờ `Car` nhỏ do khoảng `Truck` rộng.
   - `R_HEADING` (`E1`) & `R_CENTER` (`E7`): Dùng làm cờ tham khảo kiểm tra trực quan (mở `bev_viz.py`/CVAT trước khi kết luận lỗi, không sửa mù theo cờ do `R_CENTER` chịu ảnh hưởng self-occlusion của LiDAR).
3. **Nhật ký vòng 2 (`ket-qua/audit_log_r2.csv`):** Bắt buộc đủ 14 cột theo `templates/audit_log_r2.csv`, bao gồm `co_bi_script_co` (`co`/`khong`). Mỗi dòng ghi rõ `[Rule ID]` và bằng chứng số đo trong `ghi_chu`. Không ghi suy đoán là lỗi đã xác nhận; giữ bất biến mọi snapshot sau khi xuất.

---

## 3. Bảng khoảng kích thước chuẩn Day 13 (`±15%`) và Mã lỗi `E1–E8`

### 3.1. Khoảng kích thước tra cứu nhanh (khớp `ket-qua/checks.py`)

| Lớp | Chiều dài `l` chuẩn (`±15%`) | Chiều rộng `w` chuẩn (`±15%`) | Chiều cao `h` chuẩn (`±15%`) |
|---|---|---|---|
| `Car` | `3,80–5,30 m` (`[3,23; 6,10]`) | `1,70–2,10 m` (`[1,45; 2,42]`) | `1,40–2,10 m` (`[1,19; 2,42]`) |
| `Truck` | `2,00–16,00 m` (`[1,70; 18,40]`) | `1,50–2,60 m` (`[1,28; 2,99]`) | `0,80–4,10 m` (`[0,68; 4,72]`) |
| `Bus` | `10,00–18,50 m` (`[8,50; 21,28]`) | `2,50–3,10 m` (`[2,13; 3,57]`) | `3,00–3,50 m` (`[2,55; 4,03]`) |
| `Cyclist` | `1,60–3,50 m` (`[1,36; 4,03]`) | `0,50–1,50 m` (`[0,43; 1,73]`) | `1,40–2,00 m` (`[1,19; 2,30]`) |
| `Pedestrian` | `0,30–0,90 m` (`[0,26; 1,04]`) | `0,30–0,90 m` (`[0,26; 1,04]`) | `0,90–1,95 m` (`[0,77; 2,24]`) |

### 3.2. Mã lỗi chuẩn `E1–E8` và mức mặc định (không thêm `E9/E10`)

- `E1`: Sai hướng (`nang` nếu ngược đầu `> 90°`; `chinh` nếu lệch `> 30°–90°`).
- `E2`: Sai đáy `z` (`|z_bot − ground_z| > 0,30 m`, mức `chinh`).
- `E3`: Sai kích thước (`> 15%` hoặc ngoài khoảng lớp, mức `chinh`).
- `E4`: Sai lớp (`nang` với `Pedestrian ↔ Cyclist`; `chinh` với các cặp khác).
- `E5`: Thiếu vật trong `50 m` (`nang` ở `≤ 30 m`; `chinh` ở `> 30–50 m`).
- `E6`: Hộp ma (`chinh`).
- `E7`: Lệch tâm rõ (mắt thường `> 0,30 m`; Gold: `BEV-IoU ∈ [0,50; 0,70)`, mức `chinh`).
- `E8`: Sai thuộc tính `occluded` theo ngưỡng `15–20%` của Day 13 (`nhe`).

---

## 4. Changelog `guideline_v0.md` → `guideline_v1.md`

| Mã CR | Rule ID | Trạng thái & Người duyệt | Nội dung thay đổi từ v0 → v1 | Căn cứ số liệu vòng 1 |
|---|---|---|---|---|
| `DX-01` | `R-NHA-02` | `da_duyet` (`Nhan1724`) | Bổ sung bước bắt buộc chạy cổng QC `R_DAY` trước khi xuất snapshot và quy chuẩn thao tác hạ nguyên khối ở góc nhìn Side (giữ nguyên `h`, không kéo riêng cạnh đáy, không nghiêng `rx/ry`). | `E2` chiếm `47/64` (`73,4%`) dòng `audit_log_r1.csv` trên cả 4 tác giả (`L4: 20`, `L1: 19`, `L3: 6`, `L2: 2`) và `22/23` lỗi bị `K1` bỏ lọt. |
| `DX-02` | `R-NHA-03` | `da_duyet` (`Nhan1724`) | Bổ sung quy trình xác minh camera + cụm điểm 3D khi `R_SIZE` gắn cờ `E3` (nhấn mạnh `Cyclist` ngắn/hẹp và `Pedestrian` dài), kèm yêu cầu ghi số đo `(l, w, h)` và `da_sua = khong` nếu thiếu camera. | `E3` chiếm `15/64` (`23,4%`) dòng `audit_log_r1.csv` trên `3/4` phần việc (`L3: 10`, `L1: 4`, `L4: 1`), `15/15` ca giữ chờ camera ở lượt `K1`. |
| `DX-03` | `R-NHA-05` | `da_duyet` (`Nhan1724`) | Bổ sung ngưỡng kiểm tra bắt buộc bằng camera cho mọi hộp `Bus` có `l < 8,50 m` hoặc `w < 2,12 m` để phân biệt ranh giới `Bus ↔ Truck`. | `3/4` phần việc có hộp `Bus` ngắn bị cờ `E3`/`E4`: `s04f20 #1380` (`7,69 m`, xác minh camera `cam01` là `Truck`), `s03f20 #2654` (`6,08 m`), `s01f00 #1998` (`8,41 m`). |
| `DX-04` | `R-NHA-04` | `da_duyet` (`Nhan1724`) | Quy định bảo toàn `100%` `box_id` khi kiểm chéo trên task CVAT gốc, bắt buộc điền `co_bi_script_co` ở `audit_log_r2.csv` và rà lại cờ `E6` (`< 5` điểm) sau khi hạ đáy `E2`. | Vòng 1 phát sinh `21/64` dòng `audit_ngoai_mau` (`L4`) do đổi bộ ID giữa `r1_L4_T.csv` và `r1_L4_K1.csv`, cùng `2` ca `E6` ở `L1` (`#1811`, `#1847`) và `1` ca phát sinh sau hạ đáy (`#1982`). |

- **Đề xuất chưa áp dụng ở v1 (`cho_duyet`):** `DX-05` (`R-NHA-01`, căn cứ `29` cờ `R_HEADING` trên xe xa `> 30 m` với `0` dòng audit `E1`) đang ở trạng thái `cho_duyet`, nên `[R-NHA-01]` giữ nguyên nội dung v0; các ca `E1` mơ hồ tiếp tục chuyển phân xử (`ambiguous_pending=1` nếu rơi vào mẫu QC5).
