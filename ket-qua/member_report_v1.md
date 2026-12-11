# Báo cáo cá nhân v1 · Nguyễn Hoàng Nhân

**MSSV:** `2A202603246`

**Tài khoản:** `Nhan1724`

**Nhóm:** N36 · L2

## Vai trò và phần việc được giao

Tôi phụ trách guideline, quy ước mã lỗi và rà bằng chứng audit; theo lịch vòng 1 là tác giả L1, K2 của L3 và K1 của L4. Vòng 2 phân công tôi làm tác giả L1, K1 của L3 và K2 của L4. Đây là phân công; mức hoàn thành bên dưới chỉ ghi nhận phần có artifact kiểm chứng được.

## Kết quả có thể đối chiếu

| Artifact | Kết quả hiện có |
| --- | --- |
| `guideline_v0.md` | Có 5 quy tắc gán nhãn `R-NHA-01`–`R-NHA-05` và quy ước mã lỗi `E1`–`E8`. |
| `r0_L1.csv` | 214 cuboid trên 6 frame. |
| `r1_L1_T.csv` | 95 cuboid trên 6 frame, ít hơn r0 119 cuboid; chênh lệch số lượng không tự chứng minh chất lượng tăng. |
| `r1_L1_K1.csv` | 95 cuboid; nội dung trùng snapshot T. Chưa có `r1_L1_K2.csv`. |
| `audit_log_r1.csv` | 16/16 dòng có mã lỗi, mức, rule ID trong ghi chú và bằng chứng; toàn bộ thuộc L3/K1 của `ntha291`. Không có dòng audit thuộc phần việc kiểm của tôi. |

Chưa có guideline v1, audit vòng 2, snapshots vòng 2, hoặc đủ snapshots vòng 1 để xác nhận các lượt K2 L3/K1 L4. `audit_log_r2.csv` và `schedule_r2.csv` cũng chưa có. CVAT local tại `localhost:8080` không phản hồi trong lần kiểm tra ngày 11/12/2026; do đó tôi không thể mở task để thực hiện hay xác nhận chỉnh sửa L1 tiếp theo. Các tệp dữ liệu CVAT/ảnh trong `Data-VF` không được đưa vào commit.

## Chỉ số theo dõi và giới hạn đánh giá

Chỉ số đã chọn ở v0 là tỷ lệ dòng audit có đủ mã lỗi, mức độ và bằng chứng, mục tiêu ít nhất 90%. Trên 16 dòng audit hiện có, tỷ lệ đầy đủ là **16/16 = 100%**. Tuy nhiên, các dòng này đều thuộc lượt L3/K1 do thành viên khác thực hiện, nên đây là tỷ lệ của artifact audit hiện có, **không phải phép đo kết quả cá nhân của tôi**. Không có audit thuộc lượt của tôi để lập baseline cá nhân hay xác nhận đạt mục tiêu.

## Tự đánh giá và việc cần tiếp tục

Tôi đã chuẩn bị guideline v0 và phần hồ sơ L1 có thể kiểm chứng. Việc rà audit của tôi và tác giả L1 ở các vòng cần đối chiếu với task CVAT và snapshot đúng lượt; hiện hồ sơ chưa có các bằng chứng đó. Bước tiếp theo là khôi phục quyền truy cập task, hoàn tất lượt được phân công, ghi audit theo mã lỗi/mức/bằng chứng, lưu snapshot bất biến, rồi cập nhật guideline v1 sau khi có thay đổi được nhóm duyệt.

---

# Báo cáo cá nhân v1 · Nguyễn Thế Anh

**MSSV:** `2A202603242`

**Tài khoản:** `ntha291`

**Nhóm:** N36 · L2

## Phần việc

Theo phân công nhóm, ở vòng 2 và chặng nghiệm thu tôi phụ trách tác giả `L4`, kiểm lần 1 (`K1`) của `L2`, kiểm lần 2 (`K2`) của `L3`, hoàn thiện bộ hồ sơ QC 5 (`qc5.csv`, `qc5-frames.csv`, `decision.md`/`qc5.pdf`), kiểm tra `gold_report.md`, `present.pdf` (5 slide) và soát checkpoint nộp.

## Đối chiếu kết quả

| Artifact | Kết quả xác nhận |
| --- | --- |
| `r2_L4_T.csv` | 95 cuboid (94 ≤50 m): kế thừa `20` hộp `E2` đã hạ đáy từ `r1_L4_K2.csv` và sửa lớp `s04f20` ID `1380` từ `Bus → Truck` sau khi đối chiếu ảnh camera `cam01` (xe tải thùng trắng, `7,69 × 2,07 × 2,64 m` theo `R-NHA-03`/`R-NHA-05`). Chạy `checks_starter.py` còn **0 cờ (`E2=0, E3=0, E6=0`)**. |
| `r2_L2_K1.csv` | Kiểm K1 vòng 2 trên `r2_L2_T.csv` (65 cuboid, 64 ≤50 m): `0` cờ hình học (`E2=0, E3=0, E6=0`). |
| `r1_L2_K2.csv` & `audit_log_r1.csv` | Hoàn tất K2 vòng 1 của `L2` (`2` dòng `E2` đã sửa, đưa `r1_L2_K2.csv` về **0** cờ). |

- **Chỉ số theo dõi cá nhân (`E2` trên 10 cuboid ≤50 m ở `L4`):**
  - Vòng 1 (`r1_L4_T.csv`): **`2,13`** (`20 / 94`, tương đương `21,3%`).
  - Vòng 2 (`r2_L4_T.csv`): **`0,00`** (`0 / 94`, tương đương `0%`).
  - Mục tiêu đề ra: `≤ 0,50` → **Đạt `100%` mục tiêu cải thiện (`min(1, (0,00 - 2,13) / (0,50 - 2,13)) = 1,00`)**.

## Tự đánh giá và việc tiếp theo

Tôi đã hoàn tất toàn bộ các lượt gán nhãn và kiểm chéo đã mở khóa của mình (`r0_L4.csv`, `r1_L4_T.csv`, `r1_L3_K1.csv`, `r1_L2_K2.csv`, `r2_L4_T.csv`, `r2_L2_K1.csv`, `audit_log_r1.csv`, `qc5.csv`, `qc5-frames.csv`, `decision.md`, `ket-qua/TEAM.md`). Các đầu việc còn lại phụ thuộc đồng đội: `r2_L3_K2.csv` chờ `r2_L3_T/K1`, chạy lại QC 5 chính thức chờ khóa đủ `r2_L*_K2.csv` + `guideline_v1.md`, cùng `gold_report.md` và `present.pdf` sau khi Coach mở Gold.

---

# Báo cáo cá nhân v1 · Nguyễn Quốc Hưng

**MSSV:** `2A202604038`

**Tài khoản:** `Hungcui`

**Nhóm:** N36 · L2

## Phần việc vòng 2 và kiểm chéo

Theo lịch `schedule_r2.csv`, ở vòng 2 tôi giữ tác giả `L2`, kiểm lần 1 (`K1`) của `L4` và kiểm lần 2 (`K2`) của `L1`; đồng thời cập nhật `audit_log_r1.csv`, `audit_log_r2.csv` và báo cáo `audit_report_r1.json`, `audit_report_r2.json`.

## Kết quả đối chiếu và chỉ số cải thiện

| Artifact | Kết quả xác nhận |
| --- | --- |
| `schedule_r2.csv` | Đã tạo lịch vòng 2 đổi chỗ `K1/K2` đúng thứ tự 4 bí danh. |
| `audit_log_r1.csv` & `audit_report_r1.json` | Tổng **62 dòng audit** đủ mã, mức và bằng chứng (`25` dòng `L1/K1`, `21` dòng `L4/K2` của `Hungcui`; `16` dòng `L3/K1` của `ntha291`). Sau chỉnh sửa ở `r1_L1_K1.csv` và `r1_L4_K2.csv`, cả hai snapshot đều còn **0 cờ `E2`**. |
| `r2_L1_K2.csv` & `audit_log_r2.csv` | Kiểm K2 vòng 2 cho `L1` (`r2_L1_K1.csv`, 85 cuboid): ghi **15 dòng audit** (`8 E2`, `7 E3`, `co_bi_script_co=co`); đã hạ đáy toàn bộ `8` hộp `E2`, bản `r2_L1_K2.csv` còn **0 cờ `E2`** (giữ `7 E3` chờ camera). |
| `r2_L2_T.csv` | Tác giả `L2` vòng 2 (65 cuboid, 64 ≤50 m): sửa hết 2 lỗi đáy `E2` (`s02f00` ID `2953`, `s02f20` ID `2992`), chạy lại `checks_starter.py` còn **0 cờ (`E2=0, E3=0, E6=0`)**. |
| `r2_L4_K1.csv` | Kiểm K1 vòng 2 cho `L4` (`r2_L4_T.csv`, 95 cuboid / 94 ≤50 m): chạy `checks_starter.py` trên `Data-VF` đạt **0 cờ (`E2=0, E3=0, E6=0`)**, xác nhận bản sạch và xuất `r2_L4_K1.csv`. |

- **Kết quả chỉ số theo dõi (`E2` trên 10 cuboid ≤50 m ở `L2`):**
  - Vòng 1 (`r1_L2_K1.csv`): **`0,31`** (`2 / 64`)
  - Vòng 2 (`r2_L2_T.csv`): **`0,00`** (`0 / 64`)
  - Mục tiêu: `0,00` → **Đạt `100%` mục tiêu cải thiện (`(0,00 - 0,31) / (0,00 - 0,31) = 1,00`)**.

## Việc còn lại chờ đồng đội chốt vòng 2

- Tôi đã hoàn tất toàn bộ phần việc của `Hungcui` (T1, lịch/audit, L2 T vòng 1 & 2, L1 K1/K2, L4 K2/K1). Còn chờ `r1_L3_K2.csv` & `r1_L4_K1.csv` & `r2_L1_T.csv` & `r2_L3_K1.csv` & `r2_L4_K2.csv` & `guideline_v1.md` + `cr_form.csv` (`Nhan1724`), `r2_L2_K2.csv` & `r2_L3_T.csv` & `checks.py` + `script_report.md` (`damtranminhquang125-oss`), `r2_L3_K2.csv` & `gold_report.md` + `present.pdf` (`ntha291`).

# Báo cáo cá nhân v1 · Đàm Trần Minh Quang

**MSSV:** `2A202603336`

**Tài khoản:** `damtranminhquang125-oss`

**Nhóm:** N36 · L2

## Phần việc vòng 2 và sprint script

Theo `TEAM.md` và `schedule_r2.csv`, tôi phụ trách hoàn thiện `ket-qua/checks.py` (6 luật), báo cáo `ket-qua/script_report.md` và tổng hợp số liệu điểm yếu/hành động; đồng thời ở vòng 2 là tác giả `L3`, kiểm lần 1 (`K1`) của `L1` và kiểm lần 2 (`K2`) của `L2`.

## Kết quả đối chiếu

| Artifact | Kết quả xác nhận |
| --- | --- |
| `checks.py`, `script_eval_r1.json`, `flags_eval_r1.csv`, `script_report.md` | Hoàn thiện `6` luật (`R_DAY`, `R_SIZE`, `R_PTS`, `R_HEADING`, `R_CLASS`, `R_CENTER`); chạy đánh giá trên 8 snapshot vòng 1 đạt recall **`43/43 = 1,000`**, precision tối thiểu **`43/821 = 0,052`** (riêng 3 luật starter: `43/96 = 0,448`), kèm phân tích 3 ca đúng, 3 ca nhầm và 3 ca tự tạo minh họa cho 3 luật mới. |
| `r2_L1_K1.csv` & `audit_log_r2.csv` | Xuất snapshot `K1` vòng 2 của `L1` (`85` cuboid `≤ 50 m`); lượt `K2` (`Hungcui`) ghi nhận còn tồn **`15` lỗi** (`8 E2`, `7 E3`, `15/15` có `co_bi_script_co=co`) chưa xử lý hết trước khi chuyền. |
| `r2_L2_K2.csv` | Hoàn tất snapshot `K2` vòng 2 của `L2` (`65` cuboid, `64 ≤ 50 m`, bản sạch `0` cờ `E2`/`E3`/`E6`). |
| `r2_L3_T.csv` | Hiện có `78` cuboid (`77 ≤ 50 m`), nhưng tọa độ còn trùng `r1_L3_T.csv` (chưa hoàn tất hạ `6 E2` và rà camera `10 E3`). |

- **Chỉ số theo dõi cá nhân (`E3` trên 10 cuboid `≤ 50 m` ở `L3`):**
  - Vòng 1 (`r1_L3_T.csv`): **`1,30`** (`10 / 77`).
  - Vòng 2 hiện tại (`r2_L3_T.csv`): **`1,30`** (`10 / 77`) — chưa cập nhật sau chỉnh sửa.
  - Mục tiêu đề ra: `≤ 0,40` → **Mức đạt hiện tại: `0,00` (`0%`)**.

## Tự đánh giá và việc cần tiếp tục

Tôi đã hoàn tất toàn bộ hồ sơ sprint script (`checks.py`, `script_eval_r1.json`, `flags_eval_r1.csv`, `script_report.md`), bảng tổng hợp điểm yếu/hành động, cùng các snapshot `r1_L1_K2.csv`, `r1_L2_K1.csv`, `r2_L1_K1.csv`, `r2_L2_K2.csv`. Điểm cần khắc phục ngay trước khi chốt bản v1 là: (1) chạy lại cổng QC trên `L3` để hạ hết `6` lỗi `E2` và rà camera `10` lỗi `E3` (`Cyclist`/`Bus`) nhằm cập nhật `r2_L3_T.csv`, (2) luôn chạy `checks.py` trước khi chuyền khi đóng vai `K1` (tránh để sót `8 E2` như trên `r2_L1_K1.csv`), và (3) chạy `script_eval.py --round 2` ngay sau khi nhóm đủ 8 snapshot vòng 2 (`_T`/`_K1`).
