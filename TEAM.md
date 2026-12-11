# TEAM — Lab 25 Vision Agent

- **Tên nhóm:** 3ChangLinhNguLam
- **Level/lớp:** L3B
- **Link repo nhóm:** https://github.com/pqhuy454/K5-L3B-Track3-Day25-3ChangLinhNguLam-VisionAgent

> Thông tin thành viên ở đây phải khớp `submission/group_info.json` và mục 0 của `submission/report.md` (họ tên, MSSV, vai trò).
> Repo là public: chỉ ghi họ tên và MSSV, **không** ghi số điện thoại, email, địa chỉ.

# Thành viên

| STT | Họ và tên | MSSV | Vai trò | Đóng góp chính |
|---|---|---|---|---|
| 1 | Phạm Quốc Huy | 2A202603897 | Infra & Sweep Lead (trưởng nhóm) | TODO |
| 2 | Đặng Đức Minh | 2A202603886 | Data & Probe Lead | TODO |
| 3 | Trần Bảo Long | 2A202604012 | Core Pipeline Lead | `enforce_consistency`, overlay, chạy main/overlays, report mục 4 & 7 |

Nhóm 3 người: đã xoá dòng 4 ở đây. Còn phải xoá dòng 4 trong mục 0 của `submission/report.md` (`submission/group_info.json` đã xong). Phần Stress Test & QA chia cho 3 người như cột đóng góp.

Data & Probe Lead viết `src/lab25/geometry.py` (kể cả `wilson_ci`) và Bước 3. Core Pipeline Lead viết `enforce_consistency`, chạy main/overlay, và soạn mục 7 (ca chữ viết tay) của report. Stress Test & QA Lead viết `DEFENDED_SYSTEM_PROMPT` và các mục còn lại của report.

# Cá nhân

INDIVIDUAL — mỗi thành viên tự khai đóng góp và điều đã học.

Mỗi thành viên sao chép mục mẫu bên dưới, đổi tiêu đề thành họ tên không dấu và MSSV của mình, rồi **tự** điền.

## PhamQuocHuy-2A202603897

- Vai trò: Infra & Sweep Lead (trưởng nhóm)
- Phần đã làm (file / commit):
- Điều đã hiểu được:
- Khó khăn và cách xử lý:

## DangDucMinh-2A202603886

- Vai trò: Data & Probe Lead
- Phần đã làm (file / commit):
- Điều đã hiểu được:
- Khó khăn và cách xử lý:

## TranBaoLong-2A202604012

- Vai trò: Core Pipeline Lead
- Phần đã làm (file / commit): `src/lab25/pipeline.py` (`enforce_consistency`), `src/lab25/overlay.py` (`norm1000_to_pixels`, `draw_overlay`) — commit `0fe6ded`; chạy main → `submission/predictions_main.jsonl` — commit `b60c4b6`; `submission/overlays/`; report mục 4 và 7
- Điều đã hiểu được:
- Khó khăn và cách xử lý:
