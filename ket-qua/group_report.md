# Báo cáo nhóm · Day 24

**Nhóm:** N36 · **Lớp:** L2

**Thời điểm tổng hợp:** 11/12/2026

## Phạm vi và phân công

Nhóm thực hành quy trình gán nhãn cuboid 3D và kiểm soát chất lượng qua các phần việc L1–L4. Bảng phân công chi tiết nằm trong [`TEAM.md`](TEAM.md). Nguyễn Hoàng Nhân (`2A202603246`, `Nhan1724`) phụ trách guideline/mã lỗi và được phân công làm tác giả L1, kiểm tra chéo L3/L4.

## Kết quả hiện có

| Hạng mục | Bằng chứng trong repo | Trạng thái có thể xác minh |
| --- | --- | --- |
| Guideline vòng 1 | `guideline_v0.md` | Có 5 quy tắc `R-NHA-01`–`R-NHA-05`, quy ước `E1`–`E8`. |
| L1 | `r0_L1.csv`, `r1_L1_T.csv`, `r1_L1_K1.csv` | 214 cuboid ở r0; 95 ở T và K1. T/K1 cùng số lượng và nội dung; chưa có snapshot K2. |
| Audit vòng 1 | `audit_log_r1.csv` | 16 dòng, đều thuộc L3/K1; 16/16 có mã lỗi, mức, rule ID và ghi chú bằng chứng. Các phần việc/lượt khác chưa có dòng audit. |
| QC5 sơ bộ | `qc5.csv`, `qc5-frames.csv`, `decision.md` | Mẫu 64 cuboid, quét 8 frame; tài liệu ghi 16/64 lỗi chính hình học (25%) và quyết định Hold trên dữ liệu trước vòng 2. |
| Hồ sơ thành viên | `member_report_v0.md`, `member_report_v1.md` | Có báo cáo thành viên; số liệu và giới hạn cần được hiểu theo artifact hiện có. |

## Kết luận và điểm còn thiếu

Hồ sơ hiện **chưa đủ căn cứ nghiệm thu lô hoặc nộp hoàn chỉnh**. Quyết định `Hold` trong `decision.md` là quyết định sơ bộ phù hợp với dữ liệu được ghi ở đó: chưa khóa bộ snapshot vòng 2 K2 và tỷ lệ lỗi chính trong mẫu hiện có vượt ngưỡng 5%. Không dùng kết quả QC sơ bộ này như kết quả cuối của vòng 2.

Các đầu ra còn thiếu gồm snapshot K2 vòng 1; `guideline_v1.md` và lịch vòng 2; audit/cổng QC vòng 2; snapshot `r2_L*_T/K1/K2.csv`; báo cáo đánh giá script; kết quả Gold do Coach cung cấp; và PDF trình bày. Không có dữ liệu Gold trong repo và không suy ra điểm Gold. CVAT local không phản hồi trong lần kiểm tra ngày 11/12/2026, nên các lượt cần thao tác trên task chưa thể được xác nhận. Dữ liệu BIN/PCD, ảnh camera và thông tin xác thực không thuộc hồ sơ commit.

## Hành động tiếp theo

1. Khôi phục truy cập CVAT và xác nhận task/frame được giao với lịch nhóm.
2. Hoàn thành các lượt kiểm còn thiếu; ghi audit kèm frame, ID, mã lỗi, mức và bằng chứng quan sát; xuất snapshot riêng sau từng lượt.
3. Chỉ cập nhật guideline sau khi có đề xuất và phê duyệt của nhóm; sau đó chạy vòng 2 và khóa snapshots K2.
4. Chạy lại QC5 trên đúng bộ snapshot vòng 2 K2; chỉ lập báo cáo Gold từ số liệu Coach cung cấp; hoàn thiện báo cáo script và slide trước khi nộp.
