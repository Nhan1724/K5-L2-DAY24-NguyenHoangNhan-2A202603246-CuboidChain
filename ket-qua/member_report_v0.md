# Báo cáo cá nhân v0 · Nguyễn Hoàng Nhân

**MSSV:** `2A202603246`

**Tài khoản:** `Nhan1724`

**Nhóm:** N36 · L2

## Vai trò và phần việc

Tôi phụ trách guideline, quy ước mã lỗi và rà bằng chứng audit; đồng thời là tác giả phần việc L1 trong vòng 1, K2 của L3 và K1 của L4 theo lịch nhóm. Tôi tự xác nhận đã hoàn thành phần việc cá nhân được giao.

## Kết quả có thể đối chiếu trong repo

| Bằng chứng | Kết quả |
| --- | --- |
| `guideline_v0.md` | Có 5 quy tắc gán nhãn và bộ mã E1–E8. |
| `r0_L1.csv` | 214 cuboid trên 6 frame L1. |
| `r1_L1_T.csv` | 95 cuboid trên cùng 6 frame sau lượt tác giả; giảm ròng 119 cuboid so với r0. Đây là chênh lệch số lượng, không tự nó chứng minh chất lượng nhãn tăng. |
| `r1_L1_K1.csv` | 95 cuboid; nội dung hiện trùng với `r1_L1_T.csv`. |

Audit vòng 1 hiện mới có hàng tiêu đề. Repo chưa có snapshot lượt kiểm L3/L4 của tôi, nên phần đó chưa thể đối chiếu bằng artifact trong fork. Chênh lệch giữa snapshot T và K1 bằng 0 cũng không đủ để kết luận không có lỗi; cần audit và bằng chứng kiểm tra tương ứng.

## Chỉ số theo dõi cho vòng 2

Tôi chọn **tỷ lệ dòng audit có đủ mã lỗi, mức độ và bằng chứng quan sát được** làm chỉ số theo dõi vai trò rà audit. Mục tiêu đề xuất: đạt ít nhất 90%. Baseline vòng 1 chưa tính được vì audit hiện không có dòng dữ liệu; cần bổ sung audit trước khi so sánh. Không suy diễn giá trị 0% từ mẫu số bằng 0.

## Bài học và hành động

Giữ nguyên snapshot từng lượt, ghi audit ngay khi kiểm và mô tả bằng chứng cụ thể cho từng mã lỗi. Với ca thiếu căn cứ, chuyển phân xử thay vì ghi lỗi đã xác nhận. Trước khi khóa vòng 2, kiểm tra audit có đủ mã, mức và bằng chứng; lưu snapshot L3/L4 đúng lượt để nhóm có thể kiểm chứng.

---

# Báo cáo cá nhân v0 · Nguyễn Thế Anh

**MSSV:** `2A202603242`

**Tài khoản:** `ntha291`

**Nhóm:** N36 · L2

## Vai trò và phần việc

Tôi phụ trách nghiệm thu QC 5 (`qc5.csv`, `qc5-frames.csv`, `decision.md`), kiểm tra `gold_report.md`, `present.pdf` và checkpoint nộp; đồng thời theo lịch vòng 1 là tác giả `L4`, kiểm lần 1 (`K1`) của `L3` và kiểm lần 2 (`K2`) của `L2`.

## Kết quả có thể đối chiếu trong repo

| Bằng chứng | Kết quả |
| --- | --- |
| `r0_L4.csv` | 99 cuboid pre-label trên 6 frame `L4` (`s04f00`–`s04f50`). |
| `r1_L4_T.csv` | 95 cuboid (94 cuboid ≤50 m) sau lượt tác giả; `prelabel.py cost`: giữ `70`, sửa `13`, xóa `16`, thêm `12`, chi phí sửa `23,3/95` (tiết kiệm `75,5%`). Chạy `checks_starter.py`: `21` cờ (`20` `E2`, `1` `E3`). |
| `r1_L3_K1.csv` & `audit_log_r1.csv` | Rà `r1_L3_T.csv` (78 cuboid, 77 ≤50 m): ghi **16 dòng audit** đủ mã, mức, rule ID và số đo LiDAR (`6` `E2` đã hạ đáy ở `r1_L3_K1.csv`, còn `0` cờ `E2`; `10` `E3` ghi giữ chờ đối chiếu camera). |
| `r1_L2_K2.csv` & `audit_log_r1.csv` | Rà `r1_L2_K1.csv` (65 cuboid, 64 ≤50 m): ghi **2 dòng audit** `E2` cho `s02f00` #2953 (`dz=-0,83 m`) và `s02f20` #2992 (`dz=+0,65 m`), đã hạ đáy giữ nguyên `h` đưa cờ `E2`/`E3`/`E6` về **0** trên `r1_L2_K2.csv`. |
| `qc5.csv`, `qc5-frames.csv`, `decision.md` | Chuẩn bị bộ đánh giá QC 5 sơ bộ trên 64 cuboid (`16` mỗi phần việc, `seed=24`) và 8 frame quét: tỷ lệ lỗi chính `16/64 (25,00%)`, quyết định **`Hold`** do chưa khóa bộ `r2_L*_K2.csv` và còn lỗi hình học >5%. |
| `ket-qua/TEAM.md` | Đã chép bảng phân công vào hồ sơ nhóm. |

## Chỉ số theo dõi cho vòng 2

Tôi chọn **số cờ lỗi đáy (`E2`) trên 10 cuboid ≤50 m ở phần việc `L4`** làm chỉ số theo dõi cá nhân.

- **Số vòng 1 (`r1_L4_T.csv`):** `20 / 94 = 2,13` cờ/10 hộp (`21,3%`).
- **Mục tiêu vòng 2 (`r2_L4_T.csv`):** `≤ 0,50` cờ/10 hộp (`≤ 5,0%`).

## Bài học và hành động

Khi căn hộp trên CVAT 3D dễ bỏ qua độ hở đáy >0,30 m ở các xe xa (`>20 m`) và dễ làm nghiêng nhẹ trục `rx/ry` khi kéo ở góc nhìn bên. Trước khi xuất snapshot vòng 2, tôi sẽ chạy `checks.py` để kiểm tra riêng đáy (`E2`) và hạ cả khối hộp về hàng điểm mặt đường, đồng thời giữ nguyên chiều cao `h`.

---

# Báo cáo cá nhân v0 · Nguyễn Quốc Hưng

**MSSV:** `2A202604038`

**Tài khoản:** `Hungcui`

**Nhóm:** N36 · L2

## Vai trò và phần việc

Tôi phụ trách điều phối lịch chuyền (`session.md`, `schedule.csv`, `schedule_r2.csv`), xuất/lưu snapshot và gom `audit_log_r1.csv`, `audit_log_r2.csv`; đồng thời theo lịch vòng 1 là tác giả `L2`, kiểm lần 1 (`K1`) của `L1` và kiểm lần 2 (`K2`) của `L4`.

## Kết quả có thể đối chiếu trong repo

| Bằng chứng | Kết quả |
| --- | --- |
| `session.md` & `schedule.csv` | Khởi tạo từ `local/frames.txt` (24 frame, SHA256 `dc642721581575eaf0b0daadd85654300408f34c7d4fc99934dd6f13ba6109fa`), đủ 4 vai luân phiên `L1–L4`. |
| `r0_L2.csv` & `r1_L2_T.csv` | 74 cuboid pre-label trên 6 frame `L2` (`s02f00`–`s02f50`); sau lượt tác giả còn 67 cuboid (`prelabel.py cost`: giữ 43, sửa 12, xóa 19, thêm 12, chi phí sửa `23,7/67`, tiết kiệm `64,6%`). |
| `r1_L1_K1.csv` & `audit_log_r1.csv` | Kiểm K1 cho `L1` (95 cuboid): ghi **25 dòng audit** đủ mã, mức, rule ID (`19 E2` đã hạ đáy về mặt đường, `4 E3`, `2 E6` giữ chờ xác minh camera). |
| `r1_L4_K2.csv` & `audit_log_r1.csv` | Kiểm K2 cho `L4` (95 cuboid, 94 ≤50 m): ghi **21 dòng audit** đủ mã, mức, rule ID (`20 E2` đã hạ đáy, `1 E3` giữ chờ xác minh). |

## Chỉ số theo dõi cho vòng 2

Tôi chọn **số cờ lỗi đáy (`E2`) trên 10 cuboid ≤50 m ở phần việc `L2`** làm chỉ số theo dõi cá nhân (đồng nhất đơn vị so với `L4`).

- **Số vòng 1 (`r1_L2_K1.csv`):** `2 / 64 = 0,31` cờ/10 hộp (`3,1%`, tại `s02f00` box `2953` và `s02f20` box `2992`).
- **Mục tiêu vòng 2 (`r2_L2_T.csv`):** `0,00` cờ/10 hộp (`0%` lỗi đáy `E2`).

## Bài học và hành động

Lỗi đáy `E2` chiếm đa số ở cả `L1` (19 hộp) và `L4` (20 hộp) khi gán từ point cloud thưa ở xa. Trước khi xuất snapshot vòng 2, tôi chạy `checks_starter.py` trực tiếp trên `Data-VF` để rà điểm nền từng hộp và hạ đúng `z_bot` về `ground_z` giữ nguyên `h`.

# Báo cáo cá nhân v0 · Đàm Trần Minh Quang

**MSSV:** `2A202603336`

**Tài khoản:** `damtranminhquang125-oss`

**Nhóm:** N36 · L2

## Vai trò và phần việc

Tôi phụ trách sprint script (`ket-qua/checks.py` với 6 luật, chạy đánh giá precision/recall và soạn `script_report.md`), tổng hợp số liệu điểm yếu/hành động; đồng thời theo lịch vòng 1 là tác giả `L3`, kiểm lần 1 (`K1`) của `L2` và kiểm lần 2 (`K2`) của `L1`.

## Kết quả có thể đối chiếu trong repo

| Bằng chứng | Kết quả |
| --- | --- |
| `r0_L3.csv` & `r1_L3_T.csv` | `186` cuboid pre-label trên 6 frame `L3` (`s03f00`–`s03f50`); sau lượt tác giả còn `78` cuboid (`77` cuboid `≤ 50 m`). |
| `audit_log_r1.csv` (`L3/K1` của `ntha291`) | Ghi nhận **`16` lỗi** trên `r1_L3_T.csv`: **`10 E3`** (`6` `Cyclist`, `2` `Bus` `#2654`/`#2666`, `1` `Pedestrian` `#2659`, `1` `Car` `#2638`) và **`6 E2`** (đã được K1 hạ đáy). |
| `r1_L2_K1.csv` & `audit_log_r1.csv` (`L2/K2`) | Kiểm `K1` cho `L2` (`65` cuboid, `64 ≤ 50 m`); còn sót **`2` lỗi `E2`** (`s02f00 #2953`, `s02f20 #2992`) được K2 (`ntha291`) phát hiện ở lượt 3. |
| `r1_L1_K2.csv` | Xuất snapshot K2 cho `L1` (`85` cuboid `≤ 50 m`). |
| `checks.py`, `script_eval_r1.json`, `flags_eval_r1.csv`, `script_report.md` | Hoàn thiện `6` luật (`R_DAY`, `R_SIZE`, `R_PTS`, `R_HEADING`, `R_CLASS`, `R_CENTER`); đo trên 8 snapshot vòng 1 đạt recall **`43/43 = 1,000`**, precision tối thiểu **`43/821 = 0,052`** (3 luật starter: `43/96 = 0,448`). |

## Chỉ số theo dõi cho vòng 2

Tôi chọn **số lỗi kích thước (`E3`) trên 10 cuboid `≤ 50 m` ở phần việc `L3`** làm chỉ số theo dõi cá nhân (chiếm `10/16 = 62,5%` tổng lỗi của `L3`).

- **Số vòng 1 (`r1_L3_T.csv`):** `10 / 77 = 1,30` lỗi/10 hộp (`13,0%`).
- **Mục tiêu vòng 2 (`r2_L3_T.csv`):** `≤ 0,40` lỗi/10 hộp (`≤ 4,0%`, giảm `≥ 69%`).

## Bài học và hành động

Các hộp `Cyclist` dễ bị co ngắn dưới ngưỡng `1,36 m` khi chỉ nhìn cụm điểm thưa mà không đối chiếu ảnh camera, còn `Bus` ngắn (`#2654 l=6,08 m`) dễ nhầm với `Truck`. Ở vòng 2, trước khi xuất `r2_L3_T.csv` tôi sẽ kiểm lại toàn bộ `10` hộp `E3` bằng camera theo bảng khoảng Day 13 (`DX-02`, `DX-03`) và chạy cổng QC `checks.py` để đưa cờ `E2` về `0` (đồng thời giữ nguyên `box_id` khi kiểm chéo theo `DX-04`).
