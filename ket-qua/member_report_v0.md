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
