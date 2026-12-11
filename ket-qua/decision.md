# Phiếu quyết định QC 5 · Day 24 (Bản đánh giá trước vòng 2)

> **Quyết định theo khuôn QC 5:** **Hold**  
> **Lý do chính:** Bộ snapshot vòng 2 đã khóa sau K2 (`r2_L1_K2.csv`–`r2_L4_K2.csv`) và `guideline_v1.md` chưa có trong hồ sơ (`scope = Chưa`); đồng thời ngay trên bộ snapshot mới nhất hiện có (`r1_L1_K1.csv`, `r1_L2_T.csv`, `r1_L3_K1.csv`, `r1_L4_T.csv`), tỷ lệ lỗi chính hình học là **16/64 (25,00%)**, vượt ngưỡng ≤5% và còn ca chờ phân xử camera.

## 1. Thông tin lô và phạm vi đối chiếu

| Trường Phiếu QC 5 | Giá trị |
| --- | --- |
| Mã lô và nhóm | `DAY24-N36-L2` · Nhóm 36 (`N36`) · Lớp L2 |
| Task/job và nguồn manifest | `ket-qua/schedule.csv`, `ket-qua/session.md` (`SEED: ai20k`, SHA256 `local/frames.txt`: `dc642721581575eaf0b0daadd85654300408f34c7d4fc99934dd6f13ba6109fa`) |
| Mốc commit và bộ snapshot đang kiểm | Commit `896df2c` (kèm lượt K1 `L3` vừa xuất `r1_L3_K1.csv`): `r1_L1_K1.csv`, `r1_L2_T.csv`, `r1_L3_K1.csv`, `r1_L4_T.csv` *(chưa phải bộ v1 `r2_L*_K2.csv` đã khóa)* |
| Phiên bản guideline | `guideline_v0.md` *(chưa có `guideline_v1.md`)* |
| Người ký và thời điểm | `ntha291` (Nguyễn Thế Anh · `2A202603242`) · `2026-12-11` |
| Tổng số frame trong lô | `24` (`6` frame/phần việc × 4 phần việc `L1`–`L4`) |
| Đã đối chiếu đúng phiên bản và phạm vi (`scope`) | **Chưa** *(chờ hoàn tất vòng 1 K2, sprint và khóa `r2_L*_K2.csv`)* |

## 2. Tổng hợp mẫu cuboid (`ket-qua/qc5.csv`)

Lấy mẫu ngẫu nhiên phân tầng với `seed = 24` (`random.Random(24)`) trên các cuboid trong phạm vi ≤50 m của bản mới nhất từng phần việc, bảo đảm mỗi phần việc ≥10 hộp, có `Truck`/`Bus`, có hộp dải `30–50 m` và có hộp ở frame mật độ cao/frame bẫy (`s01f10`, `s02f20`, `s03f20`, `s04f20`):

| Chỉ số mẫu cuboid | Giá trị | Ghi chú / Nguồn |
| --- | ---: | --- |
| Số cuboid duy nhất đã kiểm (`boxes`) | **64** | Đạt ≥60; phân bổ đều `L1=16`, `L2=16`, `L3=16`, `L4=16` (`minPart = 16`) |
| Phân bố theo lớp | — | `Car=48`, `Cyclist=6`, `Bus=4`, `Pedestrian=3`, `Truck=3` (`Bus/Truck = 7`) |
| Cuboid trong dải `30–50 m` | **30** | Có mặt ở cả 4 phần việc (`coverage = Đủ`) |
| Cuboid trong frame bẫy/mật độ cao (`traps`) | **31** | Thuộc 4 frame `s01f10`, `s02f20`, `s03f20`, `s04f20` (đạt ≥6) |
| Lỗi nặng (`severeBoxes`) | **0** | Không phát hiện lỗi nặng hình học LiDAR |
| Lỗi chính (`majorBoxes`) | **16** | `E2 = 12` (`L1: 5`, `L4: 4`, `L2: 3`), `E3 = 4` (`L3: 3`, `L1: 1`) |
| Lỗi nhẹ (`minorBoxes`) | **0** | Chưa kiểm `E8` (`occluded`) qua camera trên CVAT từng tác giả |
| Tỷ lệ lỗi chính trong mẫu | **25,00% (16/64)** | Khoảng tin cậy Wilson 95%: **16,0% – 36,8%** (vượt ngưỡng ≤5%) |
| Cuboid chờ phân xử (`pendingBoxes`) | **1** | `QC04` (`L1`, `s01f00`, ID `1998`, `Bus`, `l=8.41 m` — nghi ngờ sai lớp/kích thước, chờ camera theo `R-NHA-05`) |

## 3. Tổng hợp quét frame (`ket-qua/qc5-frames.csv`)

Chọn trước **8 frame** (`2` frame/phần việc: frame ít hộp nhất sau tác giả/K1 và frame mật độ cao/frame bẫy), đối chiếu số hộp `r0` → bản mới nhất và mật độ điểm LiDAR ≤50 m:

| Chỉ số quét frame | Giá trị | Ghi chú |
| --- | ---: | --- |
| Số frame trong danh sách (`planned`) | **8** | `L1`: `s01f30`, `s01f10`; `L2`: `s02f50`, `s02f20`; `L3`: `s03f30`, `s03f20`; `L4`: `s04f50`, `s04f20` |
| Số frame đã quét thống kê LiDAR & so `r0` (`scanned`) | **8** | Đủ ≥1 frame/phần việc (`frameCoverage = Có`) |
| Số frame có `E5` đã xác minh (`e5Frames`) | **0** | Toàn bộ 8 frame đang để `cho_phan_xu` vì chưa kiểm camera trên CVAT từng máy tác giả |
| Phát hiện `E5` nặng (≤30 m) / chính (>30–50 m) | **0 / 0** | Ghi nhận chênh lệch lớn cần ưu tiên rà camera ở `L3` (`s03f30`: `36 → 3` hộp; `s03f40`: `38 → 4`; `s03f50`: `41 → 7`) và `L1` (`s01f30`: `37 → 8`) |
| Phát hiện chờ phân xử (`pendingE5`) | **8** | Chuyển phân xử cho `Nhan1724` kiểm chéo bằng ảnh camera CVAT khi khóa vòng 2 |

## 4. Căn cứ quyết định theo thứ tự luật QC 5

1. **Đối chiếu phiên bản & phạm vi (`scope`):** Chưa đạt — mới có `r1_L1_K1.csv`, `r1_L2_T.csv`, `r1_L3_K1.csv`, `r1_L4_T.csv`; chưa có `r1_*_K2.csv`, `guideline_v1.md`, `schedule_r2.csv` và bộ v1 `r2_L1_K2.csv`–`r2_L4_K2.csv`. Theo khuôn QC 5, khi phạm vi chưa xác minh thì giữ **`Hold`**.
2. **Chất lượng hình học hiện tại:** Tỷ lệ lỗi chính trong mẫu `16/64 = 25,00%` (lớn hơn 5%, chủ yếu là lỗi đáy `E2` ở `L1` và `L4` và lỗi kích thước `E3` ở `L3`) và còn `1` cuboid + `8` frame quét chờ phân xử camera — ngay cả khi bỏ qua bước phạm vi, lô hiện tại cũng **không đủ điều kiện Release** (sẽ rơi vào **Rework** để hạ lỗi `E2`/`E3` và xác minh `E5` trước khi nghiệm thu lại).

## 5. Việc cần làm trước khi chạy lại QC 5 chính thức

1. Hoàn tất K1/K2 vòng 1 và điền đủ bằng chứng vào `ket-qua/audit_log_r1.csv` (`L1 K2`, `L2 K1/K2`, `L3 K2`, `L4 K1/K2`).
2. Nhóm sprint `ket-qua/checks.py` (≥6 luật), `script_report.md`, `cr_form.csv`, chốt `guideline_v1.md` và `schedule_r2.csv`.
3. Thực hiện vòng 2 có cổng QC (ưu tiên hạ cờ `E2` ở `L1`, `L4` và kiểm `E3` + frame sụt hộp `s03f30`–`s03f50` ở `L3`), xuất và khóa đủ `r2_L1_K2.csv`–`r2_L4_K2.csv`.
4. Chạy lại QC 5 trên chính bộ `r2_L*_K2.csv` đã khóa để ra quyết định cuối cùng trước khi đối chiếu Gold.
