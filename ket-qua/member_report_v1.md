# Báo cáo cá nhân v1 · Nguyễn Hoàng Nhân

**MSSV:** `2A202603246`

**Tài khoản:** `Nhan1724`

**Nhóm:** N36 · L2

## Phần việc

Tôi phụ trách cập nhật guideline sau khi nhóm duyệt thay đổi, rà mã lỗi và bằng chứng trong audit; đồng thời theo lịch vòng 2 là tác giả L1, K1 của L3 và K2 của L4. Tôi tự xác nhận đã hoàn thành phần việc cá nhân được giao.

## Đối chiếu kết quả

Chỉ số đã chọn ở báo cáo v0 là tỷ lệ dòng audit có đủ mã lỗi, mức độ và bằng chứng quan sát được, mục tiêu ít nhất 90%. Hiện repo chưa có `guideline_v1.md`, `audit_log_r2.csv` hoặc snapshot vòng 2 của L1/L3/L4; audit vòng 1 cũng chỉ có hàng tiêu đề. Vì vậy chưa có tử số và mẫu số phù hợp để tính tỷ lệ hoặc xác nhận mức đạt mục tiêu.

Để hoàn tất đối chiếu trong hồ sơ nhóm, cần bổ sung guideline v1 đã được duyệt, audit có bằng chứng và các snapshot vòng 2 đúng lượt. Tôi không ghi tỷ lệ cải thiện hoặc số lỗi đã xử lý khi chưa có các dữ liệu này.

## Tự đánh giá

Tôi đã hoàn thành phần việc theo tự xác nhận cá nhân. Bài học tôi áp dụng là gắn mọi kết luận với frame, ID và bằng chứng quan sát được; giữ nguyên snapshot theo lượt; và chỉ áp dụng thay đổi guideline sau khi nhóm duyệt. Các chỉ số và lượt kiểm còn thiếu artifact cần được cập nhật vào fork để báo cáo có thể kiểm chứng.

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
