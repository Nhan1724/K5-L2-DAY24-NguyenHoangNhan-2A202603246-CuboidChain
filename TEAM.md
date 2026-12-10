# Phân công nhóm · Day 24

## Thành viên và trách nhiệm chính

| Thành viên | Vai trò chính | Việc phụ trách |
| --- | --- | --- |
| **Nhân (`Nhan1724`)** | Trưởng nhóm; guideline và mã lỗi | Chốt quy ước làm việc, soạn `guideline_v0.md` và đề xuất cập nhật thành `guideline_v1.md`; rà mã lỗi và cách ghi bằng chứng trong hai audit; duyệt thay đổi trước khi áp dụng. |
| **Hungcui** | Lịch chuyền, snapshot và audit | Tạo `session.md`, `schedule.csv`/`schedule_r2.csv`; điều phối xuất và lưu snapshot theo từng lượt; gom `audit_log_r1.csv` và `audit_log_r2.csv`, kiểm tra ID/frame khớp lịch. |
| **damtranminhquang125-oss** | Sprint script và báo cáo script | Tạo `checks.py` từ starter, phát triển ít nhất sáu luật; chạy đánh giá precision/recall trên snapshot đúng lượt; chuẩn bị `script_report.md` và số liệu điểm yếu/hành động. |
| **ntha291** | Nghiệm thu QC5 và bàn giao | Điều phối mẫu cuboid và quét frame; hoàn thiện `qc5.csv`, `qc5-frames.csv`, `decision.md`/`qc5.pdf`; kiểm tra `gold_report.md`, đủ năm slide trong `present.pdf` và checkpoint nộp. |

Mỗi người tự ghi phần việc và chỉ số cải thiện của mình vào `member_report_v0.md` và `member_report_v1.md`. Người phụ trách chính điều phối đầu ra; cả nhóm cùng kiểm tra nội dung và giữ bằng chứng nhất quán. Chỉ áp dụng thay đổi guideline đã được nhóm duyệt.

## Luân phiên phần việc L1–L4

| Phần việc | Tác giả | K1 vòng 1 | K2 vòng 1 | K1 vòng 2 | K2 vòng 2 |
| --- | --- | --- | --- | --- | --- |
| L1 | Nhan1724 | Hungcui | damtranminhquang125-oss | damtranminhquang125-oss | Hungcui |
| L2 | Hungcui | damtranminhquang125-oss | ntha291 | ntha291 | damtranminhquang125-oss |
| L3 | damtranminhquang125-oss | ntha291 | Nhan1724 | Nhan1724 | ntha291 |
| L4 | ntha291 | Nhan1724 | Hungcui | Hungcui | Nhan1724 |

Lịch này phân vai luân phiên cho bốn người; vòng 2 giữ tác giả và sáu frame của mỗi phần việc, đồng thời đổi K1/K2. Hungcui nhận **24 mã frame chính thức từ Coach** (mỗi mã một dòng trong `local/frames.txt`, theo thứ tự Coach giao), rồi chạy từ thư mục gốc repo:

```sh
python scripts/session.py local/frames.txt Nhan1724 Hungcui damtranminhquang125-oss ntha291 --out ket-qua/schedule.csv
```

Lệnh in SHA256 danh sách frame ra terminal; ghi giá trị đó vào `ket-qua/session.md`. Hiện `local/frames.txt` là danh sách nhóm tự chọn để chuẩn bị lịch, chưa được Coach xác nhận. Nếu Coach giao frame khác, thay danh sách rồi tạo lại lịch trước khi mở task/nộp hồ sơ.

## Cách phối hợp và bàn giao

1. Tác giả hoàn thiện nhãn, lưu và xuất snapshot `T`; K1 rồi K2 kiểm tra trên máy tác giả, ghi audit và xuất snapshot ngay sau mỗi lượt.
2. Dùng tên snapshot và mẫu audit trong `SUBMISSION.md`; mỗi lỗi cần có mã lỗi, mức độ và bằng chứng quan sát được. Giữ nguyên snapshot gốc và không sửa dữ liệu sau khi đã khóa bản dùng cho QC5.
3. Sprint script đánh giá snapshot `T` và `K1` theo hướng dẫn trong `ngay-24/lab-24.md`. Kiểm tra các cờ bằng dữ liệu CVAT trước khi kết luận cờ đúng/sai; không đưa dữ liệu Gold vào fork.
4. QC5 lấy mẫu từ đúng các snapshot `r2_L<n>_K2.csv` đã khóa. Ghi riêng frame đã quét và căn cứ quyết định Release/Hold/Rework.
5. Chỉ đưa hồ sơ văn bản và bảng kết quả được phép vào `ket-qua/`. Không commit dữ liệu BIN/PCD, ảnh camera, ảnh BEV, thông tin đăng nhập CVAT hoặc dữ liệu Gold.

## Mốc rà soát

| Mốc | Đầu ra cần rà | Người điều phối |
| --- | --- | --- |
| Vòng 1 | `session.md`, `schedule.csv`, `guideline_v0.md`, snapshot r0/T/K1/K2 và `audit_log_r1.csv` | Hungcui, Nhân |
| Sprint và vòng 2 | `checks.py`, `script_report.md`, CR đã duyệt, `schedule_r2.csv`, guideline v1, snapshot và audit vòng 2 | damtranminhquang125-oss, Nhân |
| QC5 và nộp | Hai CSV QC5, quyết định lô, báo cáo thành viên, báo cáo Gold, `present.pdf` | ntha291; cả nhóm rà soát |
