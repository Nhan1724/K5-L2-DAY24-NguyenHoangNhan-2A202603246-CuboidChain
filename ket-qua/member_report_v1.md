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

- Chỉ số chốt ở báo cáo v0 là **số cờ lỗi đáy (`E2`) trên 10 cuboid ≤50 m ở phần việc `L4`**: vòng 1 đạt `2,13` cờ/10 hộp (`20/94`), mục tiêu vòng 2 là `≤ 0,50` cờ/10 hộp.
- Hiện repo chưa có `guideline_v1.md`, `schedule_r2.csv`, `checks.py` và bộ snapshot vòng 2 (`r2_L*_T/K1/K2.csv`), nên chưa có số đo vòng 2 để tính tỷ lệ đạt mục tiêu (không ghi ước lượng).
- Ở vai trò QC 5, đã lập sẵn bộ mẫu 64 cuboid (`qc5.csv`), nhật ký quét 8 frame (`qc5-frames.csv`) và bản ghi quyết định **`Hold`** (`decision.md`) trên dữ liệu mới nhất hiện có (`16/64 = 25,00%` lỗi chính hình học; cần chạy lại trên bộ `r2_L*_K2.csv` sau khi nhóm hoàn tất vòng 2).

## Tự đánh giá và việc tiếp theo

Tôi đã hoàn tất toàn bộ phần việc thuộc phạm vi cá nhân có dữ liệu đầu vào (`r0_L4.csv`, `r1_L4_T.csv`, `r1_L3_K1.csv`, `audit_log_r1.csv`, `qc5.csv`, `qc5-frames.csv`, `decision.md`, `ket-qua/TEAM.md`). Sau khi đồng đội bổ sung các snapshot vòng 1 còn thiếu, `checks.py`, `guideline_v1.md` và bộ snapshot vòng 2, tôi sẽ hoàn tất vòng 2 cho `L4`/`L2`/`L3`, chạy lại QC 5 trên bộ `r2_L*_K2.csv` đã khóa, điền `gold_report.md` khi Coach chiếu Gold và hoàn thiện `present.pdf`.
