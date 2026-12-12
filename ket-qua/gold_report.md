# Báo cáo đối chiếu Gold · Nhóm 36 (`N36` · L2)

> **Trạng thái đối chiếu Gold:** **Chờ Coach mở Gold ẩn ở T8.**  
> Theo quy định tại `SUBMISSION.md` và `RUBRIC.md`, Gold của Coach không bao giờ nằm trong fork Public và nhóm **không tự tạo hoặc dùng Gold ngoài buổi**. Mọi ô đánh dấu `[Chờ Coach chiếu]` sẽ được điền đúng số từ bảng kết quả Coach công bố trên chính bộ snapshot v1 (`r2_L1_K2.csv`–`r2_L4_K2.csv`) đã khóa ở T7.

---

## 1. Thông tin khóa phiên bản v1 dùng để đối chiếu Gold

| Trường thông tin | Giá trị / Trạng thái hiện tại trong repo |
| --- | --- |
| Mã lô & nhóm | `DAY24-N36-L2` · Nhóm 36 (`N36`) · Lớp L2 |
| Danh sách frame & SEED | `24` frame (`local/frames.txt`, SHA256 `dc642721581575eaf0b0daadd85654300408f34c7d4fc99934dd6f13ba6109fa`) · `SEED: ai20k` |
| Lịch chuyền & guideline áp dụng | `ket-qua/schedule_r2.csv` · `ket-qua/guideline_v1.md` (áp dụng `DX-01`–`DX-04` đã duyệt trong `ket-qua/cr_form.csv`) |
| Bộ snapshot v1 (`r2_L*_K2.csv`) | Đã có `r2_L1_K2.csv` (`85` hộp `≤ 50 m`) và `r2_L2_K2.csv` (`65` hộp / `64 ≤ 50 m`); còn chờ khóa `r2_L3_K2.csv` (mới nhất `r2_L3_T.csv`: `78` hộp / `77 ≤ 50 m`) và `r2_L4_K2.csv` (mới nhất `r2_L4_K1.csv`: `95` hộp / `94 ≤ 50 m`). Tổng hiện tại: **`320` cuboid `≤ 50 m`** (`323` cuboid mọi khoảng cách; giảm từ `573` cuboid ở `r0`). |
| Quyết định QC 5 trước khi mở Gold | **`Hold`** (`ket-qua/decision.md`; bản đánh giá sơ bộ ghi `16/64 = 25,00%` lỗi chính hình học và `8/8` frame quét đang `cho_phan_xu`, chờ chạy lại QC 5 sau khi khóa đủ `r2_L1_K2.csv`–`r2_L4_K2.csv`). |

---

## 2. Bảng đối chiếu Gold (điền từ bảng Coach chiếu ở T8)

### 2.1. F1 theo lớp và F1 có trọng số (15 điểm · BEV-IoU `≥ 0,50`)

| Lớp | Số hộp Gold | Số hộp v1 (`≤ 50 m`) | TP (`IoU ≥ 0,50`) | FP | FN | Precision | Recall | F1 | Số cặp `E7` (`IoU ∈ [0,50; 0,70)`) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `Car` | `[Chờ Coach chiếu]` | `[Chốt sau khóa v1]` | `[Chờ]` | `[Chờ]` | `[Chờ]` | `[Chờ]` | `[Chờ]` | `[Chờ]` | `[Chờ]` |
| `Truck` | `[Chờ Coach chiếu]` | `[Chốt sau khóa v1]` | `[Chờ]` | `[Chờ]` | `[Chờ]` | `[Chờ]` | `[Chờ]` | `[Chờ]` | `[Chờ]` |
| `Bus` | `[Chờ Coach chiếu]` | `[Chốt sau khóa v1]` | `[Chờ]` | `[Chờ]` | `[Chờ]` | `[Chờ]` | `[Chờ]` | `[Chờ]` | `[Chờ]` |
| `Cyclist` | `[Chờ Coach chiếu]` | `[Chốt sau khóa v1]` | `[Chờ]` | `[Chờ]` | `[Chờ]` | `[Chờ]` | `[Chờ]` | `[Chờ]` | `[Chờ]` |
| `Pedestrian` | `[Chờ Coach chiếu]` | `[Chốt sau khóa v1]` | `[Chờ]` | `[Chờ]` | `[Chờ]` | `[Chờ]` | `[Chờ]` | `[Chờ]` | `[Chờ]` |
| **Tổng / Trung bình có trọng số theo Gold** | **`[Chờ]`** | **`320*`** | **`[Chờ]`** | **`[Chờ]`** | **`[Chờ]`** | **`[Chờ]`** | **`[Chờ]`** | **`[Chờ]`** | **`[Chờ]`** |

*(Thang chấm Rubric: tăng tuyến tính từ `0` điểm ở `F1 ≤ 0,50` đến `15` điểm ở `F1 ≥ 0,85`. `*320` là tổng hộp `≤ 50 m` trên 4 snapshot mới nhất hiện có: `85 + 64 + 77 + 94`.)*

### 2.2. Đánh giá hình học so với Gold (8 điểm: 4 điểm hướng đầu + 4 điểm đáy & kích thước)

| Chỉ số hình học | Ngưỡng đạt điểm tối đa | Kết quả nhóm (bảng Coach chiếu) | Điểm quy đổi |
| --- | --- | --- | ---: |
| Số ca ngược đầu (`|Δyaw| > 90°`) | `0` ca → `4`đ; `1` ca → `3`đ; `2` ca → `1`đ; `≥ 3` ca → `0`đ | `[Chờ Coach chiếu]` | `[Chờ]` / `4` |
| Sai số đáy trung bình (`|Δz_bot|`, mét) | `≤ 0,20 m` | `[Chờ Coach chiếu]` | `[Chờ]` / `4` *(chung mục đáy & kích thước)* |
| Sai số kích thước tương đối lớn nhất trung bình (`max(|Δl|/l, |Δw|/w, |Δh|/h)`, `%`) | `≤ 15%` | `[Chờ Coach chiếu]` | *(chung mục trên)* |

### 2.3. Chuyển tiếp giữa các lượt kiểm (`chuyen_tiep_theo_gold`)

| Cặp lượt so sánh | Bắt thật (`sai → đúng`) | Gây thêm (`đúng → sai`) | Bỏ lọt (`sai → sai`) | Giữ nguyên đúng (`đúng → đúng`) | Ghi chú đối chiếu audit nội bộ |
| --- | ---: | ---: | ---: | ---: | --- |
| `T → K1` (vòng 1 & 2) | `[Chờ Coach chiếu]` | `[Chờ Coach chiếu]` | `[Chờ Coach chiếu]` | `[Chờ Coach chiếu]` | Audit vòng 1 ghi `41` lỗi lượt 2 (`25` `L1`, `16` `L3`); `0` ca `nguon_loi=K1`. |
| `K1 → K2` (vòng 1 & 2) | `[Chờ Coach chiếu]` | `[Chờ Coach chiếu]` | `[Chờ Coach chiếu]` | `[Chờ Coach chiếu]` | Audit vòng 1 ghi `23` lỗi lượt 3 (`21` `L4`, `2` `L2`); vòng 2 ghi `15` lỗi `L1/K2` (`8 E2` đã sửa, `7 E3` giữ). |
| `r0 (Pre-label) → v1 (K2)` | `[Chờ Coach chiếu]` | `[Chờ Coach chiếu]` | `[Chờ Coach chiếu]` | `[Chờ Coach chiếu]` | Số hộp `r0 → mới nhất`: `573 → 323` (`L1: 214→85`, `L2: 74→65`, `L3: 186→78`, `L4: 99→95`). |

---

## 3. Ba nhận xét có số liệu (dựa trên snapshot, audit và các điểm trọng tâm cần kiểm khi mở Gold)

1. **Lỗi còn tồn sau bản v1 hiện có và rủi ro trên bảng Gold:**
   - Nhờ cổng QC `checks.py` (`R_DAY`), lỗi đáy `E2` đã giảm về **`0` cờ** trên `3/4` phần việc đã hoàn tất lượt kiểm (`L1` `r2_L1_K2.csv`: `0/85`, giảm từ `19/95 = 20,0%`; `L2` `r2_L2_K2.csv`: `0/64`, giảm từ `2/64 = 3,1%`; `L4` `r2_L4_K1.csv`: `0/94`, giảm từ `20/94 = 21,3%`).
   - Tuy nhiên, lỗi kích thước/lớp (`E3`/`E4`) và nguy cơ thiếu vật (`E5`) vẫn còn tồn đọng rõ: `r2_L1_K2.csv` còn **`7/85` (`8,2%`)** hộp `E3` giữ chờ camera; `r2_L3_T.csv` chưa cập nhật nên vẫn còn **`10/77` (`13,0%`)** lỗi `E3` và **`6/77` (`7,8%`)** lỗi `E2`; đồng thời **`8/8` frame quét** trong `qc5-frames.csv` đang ở trạng thái `cho_phan_xu` về `E5` (sụt hộp lớn so với `r0` ở `s03f30`: `36 → 3` hộp và `s01f30`: `37 → 8` hộp), có thể kéo giảm Recall/F1 khi Coach mở Gold nếu chưa kiểm lại bằng camera.

2. **Thao tác kiểm có thể gây thêm lỗi (`đúng → sai`) và cách phòng tránh:**
   - Dữ liệu hai vòng chỉ ra **3 thao tác kiểm dễ phát sinh lỗi thứ cấp**: (i) re-import hoặc tạo lại task khi kiểm làm đổi toàn bộ `box_id` ở `r1_L4_K1.csv` (`1277–1386` → `3087–3178`), tạo ra **`21/64` (`32,8%`)** dòng `audit_ngoai_mau` không nối được tự động trong `script_eval_r1.json`; (ii) hạ đáy hộp ở `L1` (`s01f50 #1982`) làm số điểm LiDAR trong hộp tụt xuống `< 5` điểm (`E6`) phát sinh trên `r1_L1_K1.csv`; (iii) kéo chỉnh góc nhìn bên trên CVAT 3D làm nghiêng nhẹ trục `rx/ry` (`> 0,03 rad` trên nhiều hộp `r1_L3_T.csv` và `r1_L2_K1.csv`).
   - **Cách phòng tránh đã chuẩn hóa trong `guideline_v1.md`:** Chỉ sửa trực tiếp trên task gốc của tác giả để bảo toàn `100%` `box_id` (`DX-04`), hạ nguyên khối hộp ở góc nhìn Side giữ nguyên `h` và `rx = ry = 0` (`DX-01`), và chạy lại `checks.py` (`R_DAY`, `R_SIZE`, `R_PTS`) sau mọi lần chỉnh trước khi xuất snapshot.

3. **Ca cả 3 lượt cùng giữ nguyên từ pre-label nhưng vẫn có thể sai so với Gold ("đồng thuận không đồng nghĩa là đúng"):**
   - **Bằng chứng cụ thể đã phát hiện nội bộ:** Hộp `s04f20 #1380` (`L4`) được giữ nguyên nhãn `Bus` (`7,69 × 2,07 × 2,64 m`) xuyên suốt vòng 1 (`r1_L4_T.csv` → `r1_L4_K1.csv` → `r1_L4_K2.csv`), chỉ ghi `E3` (`da_sua=khong`), đến vòng 2 khi `ntha291` mở ảnh camera `cam01` mới xác nhận là **xe tải thùng trắng (`Truck`)**. Hai ca tương tự đang còn giữ nguyên nhãn `Bus` ngắn (`< 8,50 m`) là `s03f20 #2654` (`l = 6,08 m`) và `s01f00 #1998` (`l = 8,41 m`, đổi ID sang `#2877` ở vòng 2, `l = 8,44 m`).
   - **Điểm mù hệ thống cần đối chiếu Gold:** Trong cả `64` dòng `audit_log_r1.csv` và `15` dòng `audit_log_r2.csv`, số dòng ghi nhận cho `E1` (hướng), `E5` (thiếu vật) và `E8` (`occluded`) đều là **`0`**. Điều này không chứng minh nhóm đạt `0` lỗi hướng hay `0` lỗi bỏ sót — rất có thể cả 3 lượt cùng giữ nguyên hướng xe đỗ ngược đầu hoặc cùng bỏ qua vật thể mà `r0` PointPillars bỏ sót; nhóm sẽ đối chiếu cụ thể ngay khi Coach chiếu bảng Gold để cập nhật ca đại diện vào mục 2.

---

## 4. Ghi nhận hiệu suất (Mục 9.3 — tham khảo diễn giải)

- **Công thức:** `Số cuboid hoàn thành mỗi giờ = (Tổng cuboid v1 × 60) / Tổng số phút gán và kiểm ở cả 2 vòng`.
- **Số liệu chuẩn bị:** Tổng cuboid `r0 = 573` → tổng hiện có trên bản mới nhất `= 323` (`320` hộp `≤ 50 m`); riêng các hộp bị xóa từ `r0` sang vòng 1/vòng 2 (`-250` hộp) sẽ được đối chiếu với cột `FN` và `FP` của bảng Gold để tách rõ tỷ lệ **xóa đúng hộp ma** so với **xóa nhầm vật thật**.
- **Thời gian thực hành tiêu chuẩn hai vòng (`T3: 45′` + `T6: 40′` = `85′`):** Tương đương `320 × 60 / 85 ≈ 225,9` cuboid `≤ 50 m`/giờ *(cập nhật lại theo đúng số phút thực tế và số cuboid của bộ `r2_L1_K2.csv`–`r2_L4_K2.csv` sau khi khóa hoàn chỉnh)*.
