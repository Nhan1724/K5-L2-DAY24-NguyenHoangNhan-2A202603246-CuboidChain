# Báo cáo Script kiểm lỗi Cuboid (`checks.py`) · Nhóm 36 (N36 · L2)

- **Script đánh giá:** `ket-qua/checks.py` (6 luật: 3 luật starter + 3 luật mới)
- **Nguồn số liệu vòng 1:** `ket-qua/script_eval_r1.json`, `ket-qua/flags_eval_r1.csv`, `ket-qua/audit_log_r1.csv` (64 dòng)
- **Bộ snapshot đánh giá (8 snapshot trước lượt kiểm):** `r1_L1_T.csv`, `r1_L1_K1.csv`, `r1_L2_T.csv`, `r1_L2_K1.csv`, `r1_L3_T.csv`, `r1_L3_K1.csv`, `r1_L4_T.csv`, `r1_L4_K1.csv`
- **Phạm vi đo:** Các cuboid có tâm trong bán kính ngang `≤ 50 m` (lượt 2 đối chiếu với `r1_L<n>_T.csv`, lượt 3 đối chiếu với `r1_L<n>_K1.csv`; không đo trên `r1_L<n>_K2.csv` vì lỗi trong audit đã được sửa tại bản K2).
- **Phụ trách chính:** `damtranminhquang125-oss` (Đàm Trần Minh Quang · `2A202603336`), rà soát chung bởi Nhóm N36.

---

## 1. Danh sách 6 luật trong `ket-qua/checks.py` và căn cứ lựa chọn

| STT | Tên luật (`luat`) | Hàm Python | Nguồn | Mã lỗi | Rule ID liên quan | Tiêu chí phát hiện trong code |
|---:|---|---|---|---|---|---|
| 1 | `R_DAY` | `rule_day` | Starter | `E2` | `R-NHA-02` | Ước lượng `ground_z` (phân vị 5% của điểm nền trong vòng đệm `+4 m` quanh hộp, yêu cầu `≥ 12` điểm nền); gắn cờ khi `|(z - h/2) - ground_z| > 0,30 m`. |
| 2 | `R_SIZE` | `rule_size` | Starter | `E3` | `R-NHA-03` | So `(l, w, h)` với khoảng chuẩn Day 13 (`SIZES[cls]`) đã nới dung sai `±15%` (`[0,85 × low; 1,15 × high]`). |
| 3 | `R_PTS` | `rule_pts` | Starter | `E6` | `R-NHA-04` | Đếm số điểm LiDAR rơi trong hộp; gắn cờ kiểm tra `E6` khi `< 5` điểm. |
| 4 | `R_HEADING` | `rule_heading` | **Mới 1** | `E1` | `R-NHA-01` | Với hộp có `≥ 10` điểm, tỷ lệ `l/w ≥ 1,4` và tỷ số trị riêng PCA 2D `λ_max / λ_min ≥ 1,8`: tính góc lệch trục chính cụm điểm so với `yaw` (theo modulo `π`), gắn cờ khi lệch `> 30°`. |
| 5 | `R_CLASS` | `rule_class` | **Mới 2** | `E4` | `R-NHA-05` | Nếu `(l, w, h)` không lọt vào khoảng chuẩn `SIZES[cls]` nhưng lọt hoàn toàn vào khoảng chuẩn `SIZES[other_cls]` của một lớp khác thì gắn cờ `E4`. |
| 6 | `R_CENTER` | `rule_center` | **Mới 3** | `E7` | Mã `E7` | Với hộp `occluded == 0` và `≥ 10` điểm: chiếu cụm điểm về hệ trục cục bộ `(u, v)` của hộp, gắn cờ khi `max(|median_u|, |median_v|) > 0,30 m`. |

**Căn cứ chọn 3 luật mới:** Ba luật starter mới bao phủ `E2`, `E3`, `E6`. Nhóm viết thêm `R_HEADING` (`E1`), `R_CLASS` (`E4`) và `R_CENTER` (`E7`) để mở rộng kiểm tra hướng đầu xe, nhầm lớp (đặc biệt `Bus ↔ Truck`, `Car ↔ Truck`) và độ lệch tâm cuboid so với cụm điểm LiDAR trước khi dùng `checks.py` làm cổng QC ở vòng 2.

---

## 2. Kết quả đo Recall và Precision tối thiểu trên vòng 1

### 2.1. Tổng hợp toàn bộ vòng 1 (`script_eval_r1.json`)

| Chỉ số | Giá trị | Tử số / Mẫu số | Giải thích |
|---|---:|---|---|
| Tổng dòng trong `audit_log_r1.csv` | `64` | — | Gồm `47 E2`, `15 E3`, `2 E6` (`100%` có mã lỗi, mức và bằng chứng). |
| Dòng audit đối chiếu được (`audit_so_duoc`) | `43` | `43 / 64` | Khớp đúng `(snapshot, frame, box_id)` trên `r1_L1_T`, `r1_L2_K1`, `r1_L3_T`. |
| Dòng audit ngoài mẫu (`audit_ngoai_mau`) | `21` | `21 / 64` | Gồm `20 E2` và `1 E3` tại lượt 3 của `L4`: K2 (`Hungcui`) ghi `box_id` theo `r1_L4_T.csv` (`1280`–`1380`), trong khi `script_eval.py` đối chiếu lượt 3 với `r1_L4_K1.csv` đã bị đổi bộ ID sang `3087`–`3178`. |
| Tổng cờ duy nhất script gắn (`co`) | `821` | — | 3 luật starter: `96` cờ (`11,7%`); 3 luật mới: `725` cờ (`88,3%`). |
| Số cờ khớp audit (`khop`) | `43` | — | Khớp toàn bộ `43` dòng `audit_so_duoc`. |
| **Recall tổng** | **`1,000` (`100,0%`)** | **`43 / 43`** | Script bắt được 100% lỗi đã đối chiếu được trong audit vòng 1. |
| **Precision tối thiểu tổng** | **`0,052` (`5,2%`)** | **`43 / 821`** | Bị kéo giảm mạnh bởi 2 luật mới quá nhạy là `R_CENTER` (`541` cờ) và `R_CLASS` (`155` cờ). Riêng 3 luật starter đạt `43 / 96 = 0,448` (`44,8%`). |

### 2.2. Kết quả theo mã lỗi (`theo_ma_loi`)

| Mã lỗi | Audit so được | Số cờ (`co`) | Số khớp (`khop`) | Recall (tử/mẫu) | Precision tối thiểu (tử/mẫu) | Ghi chú / Lý do `null` |
|---|---:|---:|---:|---|---|---|
| `E1` | `0` | `29` | `0` | `null` (`0 / 0`) | `0,000` (`0 / 29`) | Mẫu số audit = `0` (không có dòng `E1` trong `audit_log_r1.csv`), giữ `null` theo quy định. |
| `E2` | `27` | `62` | `27` | `1,000` (`27 / 27`) | `0,435` (`27 / 62`) | `35` cờ `khop_audit=0` chủ yếu là lỗi thật chưa khớp lượt/ID: `20` cờ ở `r1_L4_T.csv`, `10` cờ còn sót ở `r1_L4_K1.csv` (khác ID), `5` cờ ở `r1_L2_T.csv` (chưa ghi dòng audit lượt 2). |
| `E3` | `14` | `30` | `14` | `1,000` (`14 / 14`) | `0,467` (`14 / 30`) | `16` cờ `khop_audit=0` do `14` hộp `E3` ở `L1` (`4`) và `L3` (`10`) được giữ chờ đối chiếu camera nên tiếp tục bị gắn cờ trên snapshot `_K1` (không có dòng audit lặp ở lượt 3), cộng `2` cờ `Bus` ở `L4` (`#1380` trên `_T`, `#3147` trên `_K1`). |
| `E4` | `0` | `155` | `0` | `null` (`0 / 0`) | `0,000` (`0 / 155`) | Mẫu số audit = `0`; `R_CLASS` không dùng dung sai `±15%` và dải `Truck` bao trùm `Car` nên gắn cờ nhiều xe con hợp lệ. |
| `E6` | `2` | `4` | `2` | `1,000` (`2 / 2`) | `0,500` (`2 / 4`) | Khớp `2/2` ở `r1_L1_T.csv` (`#1811`, `#1847`); `2` cờ `khop_audit=0` nằm trên `r1_L1_K1.csv` (`#1811` giữ chờ camera và `#1982` còn `<5` điểm sau khi hạ đáy). |
| `E7` | `0` | `541` | `0` | `null` (`0 / 0`) | `0,000` (`0 / 541`) | Mẫu số audit = `0`; thuật toán trung vị điểm bị lệch hệ thống do tự che khuất bề mặt LiDAR (self-occlusion). |
| **Tổng** | **`43`** | **`821`** | **`43`** | **`1,000` (`43 / 43`)** | **`0,052` (`43 / 821`)** | Không phát sinh dòng audit `E5`, `E8` trong vòng 1. |

### 2.3. Kết quả theo từng luật (`theo_luat`)

| Luật | Mã lỗi | Số cờ (`co`) | Số khớp (`khop`) | Precision tối thiểu (tử/mẫu) | Đánh giá chất lượng luật |
|---|---|---:|---:|---|---|
| `R_PTS` | `E6` | `4` | `2` | `0,500` (`2 / 4`) | **Tốt nhất về độ chính xác:** ít nhiễu, phát hiện đúng các hộp thưa điểm (`0–1` điểm) để đưa vào diện kiểm tra camera theo `R-NHA-04`. |
| `R_SIZE` | `E3` | `30` | `14` | `0,467` (`14 / 30`) | **Ổn định, recall 100%:** toàn bộ `16` cờ không khớp đều là cùng lỗi kích thước chưa sửa lặp lại sang snapshot `_K1` hoặc lệch ID ở `L4` (không có cờ nhầm hình học). |
| `R_DAY` | `E2` | `62` | `27` | `0,435` (`27 / 62`) | **Hiệu quả thực tế cao nhất:** bắt đúng `27/27` lỗi đối chiếu được và phát hiện thêm `35` lỗi đáy ở `L2_T`, `L4_T`, `L4_K1` (giúp hạ `E2` về `0` ở `L2` và `L4` vòng 2). |
| `R_HEADING` | `E1` | `29` | `0` | `0,000` (`0 / 29`) | **Nhiễu trung bình, có giới hạn nguyên lý:** không phát hiện được lỗi ngược đầu `180°` (do modulo `π`) và dễ báo nhầm xe xa chỉ thấy mặt đuôi/đầu. |
| `R_CLASS` | `E4` | `155` | `0` | `0,000` (`0 / 155`) | **Quá nhạy nhưng có bắt được lỗi thật chưa ghi `E4`:** bắt trúng ca `Bus` ngắn thực tế là `Truck` (`s04f20 #1380`), song tạo nhiều cờ nhầm trên `Car` nhỏ do thiếu dung sai `±15%` và khoảng `Truck` bao trùm `Car`. |
| `R_CENTER` | `E7` | `541` | `0` | `0,000` (`0 / 541`) | **Quá nhạy (chiếm `65,9%` tổng số cờ):** sai giả định phân bố điểm đối xứng; trung vị điểm LiDAR luôn lệch về phía gần cảm biến trên vật thể đặc nên không phù hợp dùng làm cổng chặn cứng. |

---

## 3. Ví dụ cờ đúng và cờ nhầm trên dữ liệu thật

> **Lưu ý về cận dưới Precision:** Theo `scripts/script_eval.py`, `khop_audit=0` không đồng nghĩa chắc chắn là cờ nhầm vì người kiểm cũng có thể bỏ sót hoặc chưa ghi mã đó ở vòng 1. Trước khi kết luận cờ nhầm, cần kiểm tra bằng `scripts/bev_viz.py` và ảnh camera trên CVAT.

### 3.1. Ba ví dụ cờ đúng tiêu biểu trên dữ liệu thật

1. **Cờ đúng `R_DAY` (`E2`, `khop_audit=1`) — `r1_L1_T.csv`, `s01f20 #1865` (`Car`):**
   - **Số đo:** Tâm `(0,76; 46,41; 0,46) m`, chiều cao `h = 1,87 m`, đáy `z_bot = -0,48 m` so với mặt đường ước lượng `ground_z = -1,59 m` → hộp lơ lửng **`dz = +1,11 m > 0,30 m`**.
   - **Xác nhận & xử lý:** K1 (`Hungcui`) xác nhận lỗi `E2` theo `[R-NHA-02]`, hạ toàn bộ khối hộp về `z = -0,6541 m` giữ nguyên `h = 1,87 m`; cờ `E2` biến mất hoàn toàn trên `r1_L1_K1.csv`.
2. **Cờ đúng `R_SIZE` (`E3`, `khop_audit=1`) & `R_CLASS` (`E4`, lỗi thật xác minh ở vòng 2) — `r1_L3_T.csv`, `s03f20 #2654` (`Bus`) và `r1_L4_T.csv`, `s04f20 #1380` (`Bus`):**
   - **Ca 1 (`khop_audit=1`):** `s03f20 #2654` gắn nhãn `Bus` với `l = 6,08 m`, `w = 2,19 m`, `h = 2,63 m` — ngắn hơn cận dưới `Bus ±15%` (`[8,50; 21,27] m`), được `R_SIZE` gắn cờ khớp audit (`ntha291` ghi nghi ngờ sai lớp theo `[R-NHA-05]`). Đồng thời `R_CLASS` gắn cờ `E4` vì kích thước rơi gọn vào khoảng `Truck`.
   - **Ca 2 (minh họa `precision_toi_thieu` là cận dưới):** `s04f20 #1380` gắn nhãn `Bus` (`7,69 × 2,07 × 2,64 m`), bị cả `R_SIZE` (`E3`) và `R_CLASS` (`E4`) gắn cờ với `khop_audit=0` trên `r1_L4_T.csv`. Sang vòng 2, `ntha291` đối chiếu ảnh camera `cam01` xác nhận đây là **xe tải thùng trắng** và đổi lớp thành `Truck` trong `r2_L4_T.csv` → khẳng định cờ `R_CLASS` là **bắt đúng lỗi thật**.
3. **Cờ đúng `R_PTS` (`E6`, `khop_audit=1`) — `r1_L1_T.csv`, `s01f00 #1811` (`Car`) và `s01f10 #1847` (`Car`):**
   - **Số đo:** `#1811` (khoảng cách `40,1 m`) có **`0` điểm** LiDAR trong hộp; `#1847` (khoảng cách `28,6 m`) có **`1` điểm** trong hộp (đều `< 5` điểm theo `[R-NHA-04]`).
   - **Xác nhận:** K1 (`Hungcui`) ghi nhận đúng mã `E6` trong `audit_log_r1.csv`, giữ hộp để đối chiếu camera trước khi quyết định xóa.

### 3.2. Ba ví dụ cờ nhầm (`khop_audit=0`) và phân tích nguyên nhân

1. **Cờ nhầm `R_CENTER` (`E7`) — `r1_L1_T.csv`, `s01f00 #1784` (`Car`, khoảng cách `9,4 m`):**
   - **Dữ liệu:** Hộp `Car` (`x = 5,82 m, y = 7,44 m, l = 4,50 m, w = 1,82 m, h = 1,42 m, occluded = 0`), kích thước và đáy đều đạt chuẩn, không có lỗi audit.
   - **Nguyên nhân báo nhầm:** LiDAR đặt tại gốc tọa độ chỉ thu được phản xạ từ mặt hông và mặt đầu/đuôi hướng về cảm biến, không xuyên qua thân xe kim loại. Do đó trung vị điểm `(median_u, median_v)` tự nhiên lệch về biên gần cảm biến trên `0,30 m` (dễ tới `0,8–1,5 m` với xe dài `4,5 m`) dù tâm hộp đặt đúng tâm xe thật. Cơ chế này tạo ra `541` cờ (`65,9%` tổng số cờ vòng 1).
2. **Cờ nhầm `R_CLASS` (`E4`) — `r1_L1_T.csv`, `s01f00 #1783` (`Car`, khoảng cách `40,2 m`):**
   - **Dữ liệu:** Hộp `Car` (`l = 3,65 m, w = 2,04 m, h = 1,35 m`). Kích thước này **đạt** ngưỡng `Car ±15%` (`[3,23; 6,09] × [1,44; 2,42] × [1,19; 2,42] m`, không bị `R_SIZE` gắn cờ).
   - **Nguyên nhân báo nhầm:** Trong `checks.py`, `SIZES["Truck"] = ((2.0, 16.0), (1.5, 2.6), (0.8, 4.1))` là tập bao trùm hoàn toàn `SIZES["Car"] = ((3.8, 5.3), (1.7, 2.1), (1.4, 2.1))`. Vì `rule_class` kiểm tra khoảng cứng không có dung sai `±15%`, chỉ cần một `Car` cỡ nhỏ ngắn hơn `3,80 m` hoặc thấp hơn `1,40 m` vài centimet (`#1783`, `#1786`, `#1788`, `#1796`...) là ngay lập tức lọt vào khoảng `Truck` và bị gắn cờ `E4` (`155` cờ vòng 1).
3. **Cờ nhầm `R_HEADING` (`E1`) — `r1_L1_T.csv`, `s01f00 #1808` (`Car`, khoảng cách `45,8 m`):**
   - **Dữ liệu:** Hộp `Car` (`x = 1,27 m, y = 45,77 m, l = 4,14 m, w = 1,76 m, yaw = 4,65 rad ≈ -93,7°`, song song trục đường `y`).
   - **Nguyên nhân báo nhầm:** Ở khoảng cách `> 45 m` thẳng phía sau cảm biến, chùm tia LiDAR chỉ quét được dải điểm mỏng dọc theo cản sau (chiều rộng `w`), hầu như không có điểm dọc hai bên hông (chiều dài `l`). PCA 2D lấy trục phương sai lớn nhất dọc theo chiều rộng `w` → lệch gần `90°` so với `yaw` dù hướng xe vẫn đúng chiều đường.

---

## 4. Ca tự tạo minh họa 3 luật mới (ghi riêng ngoài số đo)

Do `audit_log_r1.csv` chưa có dòng lỗi xác nhận nào cho `E1`, `E4`, `E7` (`audit = 0`, `recall = null`), nhóm xây dựng 3 ca kiểm thử đơn vị tự tạo (**không gộp vào số đo mục 2**) để kiểm chứng logic bắt đúng của từng luật mới trong `ket-qua/checks.py`:

| Mã ca tự tạo | Luật kiểm thử | Đầu vào hình học & cụm điểm mô phỏng | Kết quả mong đợi & thực tế |
|---|---|---|---|
| `SYN-E1` | `R_HEADING` | `Car` tại `(10, 0, -1)`, `(l, w, h) = (4,4; 1,8; 1,5) m`, `yaw = 0,0 rad` (`0°`); 20 điểm LiDAR nằm dọc đoạn thẳng nghiêng `45°` trong hộp (`λ_max / λ_min = 8,5 ≥ 1,8`, `l/w = 2,44 ≥ 1,4`). | Góc lệch trục chính = `45° > 30°` → trả về `["E1"]` (**Đạt**). |
| `SYN-E4` | `R_CLASS` | Hộp gán nhãn `Bus` nhưng kích thước `(l, w, h) = (7,5; 2,2; 2,6) m` (nằm ngoài `SIZES["Bus"]`, khớp trọn `SIZES["Truck"]`). | `fits("Bus") = False`, `fits("Truck") = True` → trả về `["E4"]` (**Đạt**; khớp thực tế ca `s04f20 #1380`). |
| `SYN-E7` | `R_CENTER` | `Car` (`occluded = 0`), `(l, w, h) = (4,4; 1,8; 1,5) m`, `yaw = 0`; 25 điểm LiDAR phân bố đều quanh vùng `u ∈ [0,2; 1,0] m`, `v ∈ [-0,5; 0,5] m` (tâm hộp đặt lệch `-0,60 m` dọc trục dài). | `|median_u| = 0,60 m > 0,30 m` → trả về `["E7"]` (**Đạt**). |

---

## 5. Vận hành cổng QC ở vòng 2 và đề xuất cải tiến script

### 5.1. Trạng thái áp dụng cổng QC ở vòng 2 (theo dữ liệu hiện có trong repo)

Ở vòng 2, nhóm dùng **3 luật có độ tin cậy cao (`R_DAY`, `R_SIZE`, `R_PTS`)** làm cổng kiểm soát bắt buộc trước khi chuyền lượt, đồng thời dùng `R_CLASS` như tín hiệu tham khảo cho các ca `Bus` ngắn (`l < 8,5 m`) và không chặn chuyền tự động trên cờ nhiễu của `R_CENTER`:

| Phần việc | Trạng thái vòng 1 (trước sửa) | Trạng thái cổng QC vòng 2 hiện có trong repo | Bằng chứng đối chiếu |
|---|---|---|---|
| `L1` (`Nhan1724`) | `r1_L1_T`: `19 E2`, `4 E3`, `2 E6` | `r2_L1_K1 → r2_L1_K2` (`audit_log_r2.csv`: `15/15` dòng có `co_bi_script_co=co`): K2 (`Hungcui`) hạ hết `8 E2` về **`0 E2`**, giữ `7 E3` có lý do rõ chờ camera. | `r2_L1_K1.csv`, `r2_L1_K2.csv`, `audit_log_r2.csv` |
| `L2` (`Hungcui`) | `r1_L2_K1`: `2 E2`, `0 E3`, `0 E6` | `r2_L2_T → r2_L2_K1 → r2_L2_K2`: hạ hết `2 E2` (`#2953`, `#2992`), đạt **`0` cờ (`E2=0, E3=0, E6=0`)**. | `r2_L2_T.csv`, `r2_L2_K1.csv`, `r2_L2_K2.csv` |
| `L3` (`damtranminhquang125-oss`) | `r1_L3_T`: `6 E2`, `10 E3`, `0 E6` | `r2_L3_T.csv` hiện vẫn giữ tọa độ `r1_L3_T.csv` (chưa hoàn tất qua cổng QC); chưa có `r2_L3_K1.csv`, `r2_L3_K2.csv`. | `r2_L3_T.csv` *(cần chạy lại cổng QC trước khi chốt `script_eval_r2.json`)* |
| `L4` (`ntha291`) | `r1_L4_T`: `20 E2`, `1 E3`, `0 E6` | `r2_L4_T → r2_L4_K1`: hạ hết `20 E2` và sửa `s04f20 #1380` từ `Bus → Truck` sau kiểm camera `cam01`, đạt **`0` cờ (`E2=0, E3=0, E6=0`)**. | `r2_L4_T.csv`, `r2_L4_K1.csv` |

### 5.2. Đề xuất hiệu chỉnh 3 luật mới cho phiên bản kế tiếp (nâng Precision)

1. **`R_CENTER` (giảm từ 541 cờ nhiễu):** Không dùng `np.median` trên toàn cụm điểm. Chuyển sang so lệch giữa tâm hộp và tâm bao cực trị `((min_u + max_u)/2, (min_v + max_v)/2)` hoặc chỉ kích hoạt khi có điểm ở cả hai nửa đối diện (`min_u < -0,35*l` và `max_u > 0,35*l`) để tránh báo nhầm do self-occlusion.
2. **`R_CLASS` (giảm từ 155 cờ nhiễu):** Chỉ kích hoạt sau khi hộp đã vượt ngưỡng `size_range(cls)` (`±15%`) và giới hạn đối chiếu ở các cặp ranh giới dễ nhầm có nghĩa thực tế (`Bus ↔ Truck` với ngưỡng `l < 8,5 m`, `Pedestrian ↔ Cyclist`), tránh so `Car` với khoảng `Truck` quá rộng.
3. **`R_HEADING` (giảm cờ nhầm xe xa):** Bổ sung điều kiện khoảng cách `≤ 30 m` (hoặc yêu cầu độ trải điểm theo cả 2 trục đủ để không chỉ là mặt cản sau) và kết hợp kiểm hướng song song/ngược chiều với các xe cùng làn lân cận qua `ctx.neighbors(box, radius=15)` để hỗ trợ phát hiện lỗi ngược đầu `180°` (`E1/nang`).
