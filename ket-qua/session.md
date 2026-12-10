# Thông tin phiên thực hành · Day 24

- **Mã nhóm:** Nhóm 36 (`N36`) · **Lớp:** L2
- **SEED:** `ai20k`
- **SHA256 danh sách 24 frame (`local/frames.txt`):** `dc642721581575eaf0b0daadd85654300408f34c7d4fc99934dd6f13ba6109fa`
- **Lệnh tạo lịch vòng 1:** `python scripts/session.py local/frames.txt Nhan1724 Hungcui damtranminhquang125-oss ntha291 --out ket-qua/schedule.csv`

## Thành viên và vai phụ trách

| STT | Bí danh / Tài khoản | Họ và tên / MSSV | Vai trò chính |
|---:|---|---|---|
| 1 | `Nhan1724` | Nguyễn Hoàng Nhân (`2A202603246`) | Trưởng nhóm; `guideline_v0.md` → `guideline_v1.md`, rà mã lỗi & bằng chứng |
| 2 | `Hungcui` | Nguyễn Quốc Hưng (`2A202604038`) | Lịch chuyền (`session.md`, `schedule.csv`, `schedule_r2.csv`), snapshot & gom `audit_log_r1/r2.csv` |
| 3 | `damtranminhquang125-oss` | Đàm Trần Minh Quang (`2A202603336`) | Sprint script `checks.py` (≥ 6 luật), đánh giá precision/recall & `script_report.md` |
| 4 | `ntha291` | Nguyễn Thế Anh (`2A202603242`) | Nghiệm thu QC5 (`qc5.csv`, `qc5-frames.csv`, `decision.md`/`qc5.pdf`), `gold_report.md` & `present.pdf` |

## Bảng phân công phần việc · Vòng 1 (`ket-qua/schedule.csv`)

| Phần việc | Frames (6 frame/người) | Tác giả (`T`) | Kiểm 1 (`K1`) | Kiểm 2 (`K2`) |
|---|---|---|---|---|
| `L1` | `s01f00 s01f10 s01f20 s01f30 s01f40 s01f50` | `Nhan1724` | `Hungcui` | `damtranminhquang125-oss` |
| `L2` | `s02f00 s02f10 s02f20 s02f30 s02f40 s02f50` | `Hungcui` | `damtranminhquang125-oss` | `ntha291` |
| `L3` | `s03f00 s03f10 s03f20 s03f30 s03f40 s03f50` | `damtranminhquang125-oss` | `ntha291` | `Nhan1724` |
| `L4` | `s04f00 s04f10 s04f20 s04f30 s04f40 s04f50` | `ntha291` | `Nhan1724` | `Hungcui` |
