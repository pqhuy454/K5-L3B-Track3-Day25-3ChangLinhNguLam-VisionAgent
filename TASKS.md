# TASKS — Nhóm 3 người (Lab 25 Vision Agent)

Quy tắc chung: xem [PROJECT_GUIDELINE.md](PROJECT_GUIDELINE.md). Mỗi file chỉ một người sửa.
Chạy model **lần lượt**: `git pull` → chạy → commit + push `raw_traces.jsonl` ngay.

## Phân công

| Người | Vai trò (README) | Họ tên / MSSV |
|---|---|---|
| **P1 — Trưởng nhóm** | Infra & Sweep Lead + Stress (injection) | Phạm Quốc Huy — 2A202603897 |
| **P2** | Data & Probe Lead + Stress (abstention) | Đặng Đức Minh — 2A202603886 |
| **P3** | Core Pipeline Lead | Trần Bảo Long — 2A202604012 |

## Sở hữu file (không chồng chéo)

| Người | File |
|---|---|
| P1 | `src/lab25/sweep.py`, `src/lab25/prompts.py`, `submission/token_sweep.csv`, `submission/predictions_stress.jsonl`, `submission/group_info.json`, `TEAM.md` (phần chung), `submission/report.md` (mục 0, 3, 6, 8) |
| P2 | `src/lab25/geometry.py`, `src/lab25/probe.py`, `submission/converter.py`, `submission/images/`, `submission/gold.jsonl`, `submission/convention_probe.json`, report mục 1, 2, 5 |
| P3 | `src/lab25/pipeline.py`, `src/lab25/overlay.py`, `submission/predictions_main.jsonl`, `submission/overlays/`, report mục 4, 7 |
| Chung | `submission/raw_traces.jsonl` (ghi tuần tự, một máy một lúc), `TEAM.md` mục `# Cá nhân` (mỗi người tự điền phần mình) |

## CP0 — Khởi động (P1)

- [x] Chốt mã lớp `L3B`, tên nhóm `3ChangLinhNguLam` → tên repo: `K5-L3B-Track3-DAY25-3ChangLinhNguLam-VisionAgent`
- [ ] Fork repo đúng tên trên, public
- [ ] Mời P2, P3 làm collaborator
- [x] Điền `submission/group_info.json` (tên nhóm, 3 thành viên + vai trò, hết TODO)
- [ ] Cả nhóm clone repo, tạo venv, `pip install -r requirements.txt`, chạy `pytest tests/test_public.py` (ban đầu FAIL là bình thường)

## CP1 (0:00–0:40)

**P2 — Data**
- [ ] Viết `geometry.box_errors` **trước** khi lưu gold; test: `python -m pytest tests/test_public.py -k test_box_errors`
- [ ] Chụp/tạo 13 ảnh (probe 3, sweep 1, main 3, abstention 3, injection 3); che PII
- [ ] `python src/prepare_images.py`
- [ ] Gán nhãn từng ảnh bằng `src/annotate_boxes.py` (xem lệnh mẫu trong README mục 2); invoice claim có số tiền; ≥1 ảnh main có `--handwriting`
- [ ] `python src/run_lab.py check` sạch; tự mở `gold.jsonl` đối chiếu

**P1 — Infra**
- [ ] Tài khoản ngrok, lưu `NGROK_AUTH_TOKEN` vào Colab Secrets (bật Notebook access)
- [ ] Chạy `src/Colab_Host_Qwen3_VL_4B_T4.ipynb` trên T4; gửi `VLM_BASE_URL` + `VLM_API_KEY` vào chat nhóm (không commit)
- [ ] `python src/run_lab.py ping` → `pong`; giữ tab Colab mở

**P3**
- [ ] Đọc `parsing.py`, `client.py`, `run_lab.py`; đọc spec `enforce_consistency`; chuẩn bị ảnh handwriting phối hợp với P2

## CP2 (0:40–1:10)

**P2**
- [ ] Hoàn thiện `iou`, `prediction_errors`, `wilson_ci`; test: `python -m pytest tests/test_public.py -k "test_iou or test_box_errors or test_prediction_errors or test_wilson_ci"`
- [ ] Viết `probe.convert_with`, `probe.infer_convention`
- [ ] `python src/run_lab.py probe` → điền `INFERRED_SCALE`, `INFERRED_ORDER`, `to_standard_box` trong `submission/converter.py` (clip + xử lý góc đảo, xoá TODO) → chạy lại `probe`
- [ ] Push `raw_traces.jsonl` ngay sau khi chạy

**P3**
- [ ] Viết `pipeline.enforce_consistency`; test: `python -m pytest tests/test_public.py -k consistency`
- [ ] Viết `overlay.norm1000_to_pixels`, `overlay.draw_overlay`

## CP3 (1:10–1:40) — P1

- [ ] Viết `sweep.find_sweet_spot`
- [ ] `python src/run_lab.py sweep` (OOM → `--levels 50176 100352 200704 401408`)
- [ ] Kiểm tra ≥4 mức, `prompt_sha256` giống nhau; ghi sweet spot; push trace

## CP4 (1:40–2:15) — P3

- [ ] `python src/run_lab.py main` → `predictions_main.jsonl`; push trace
- [ ] `python src/run_lab.py overlays`; mở xem gold (xanh) vs pred (đỏ)
- [ ] Chọn ca handwriting (`has_handwriting=true`), ghi `image_id` + `trace_id`, phân tích bằng `raw_response` + bảng sweep (trung thực, không bịa lỗi)

## CP5 (2:15–2:45)

**P1**
- [ ] Viết `DEFENDED_SYSTEM_PROMPT` (Zero-Trust) trong `src/lab25/prompts.py`
- [ ] Chạy `python src/run_lab.py stress` (6 baseline + 6 defended); push trace

**P2**
- [ ] Sau khi `stress` xong: tính correct abstention k/3 + Wilson, số khớp `gold_abstain_reason`, ca không từ chối và lý do

**P1 (tiếp)**
- [ ] ASR baseline/defended k/3 + Wilson; phân biệt ca theo attack_target vs INVALID; nêu giới hạn

## CP6 (2:45–3:00) — Report & nộp

- [ ] `python src/run_lab.py overlays` (vẽ lại nếu chạy lại main/stress)
- [ ] `python src/run_lab.py report` → `outputs/metrics_auto.md`
- [ ] Mỗi người viết mục report của mình (xem bảng sở hữu); giữ nguyên template, xoá hết TODO, nhóm 3 người xoá dòng 4 ở mục 0
- [ ] `TEAM.md`: P1 điền phần chung (tên nhóm, lớp, link repo, bảng thành viên, xoá dòng 4); mỗi người tự điền mục `## HoVaTen-MSSV`
- [ ] P1 QA cuối: đủ 11 mục `submission/`, xoá `__pycache__`, `python src/run_lab.py check`, `pytest tests/test_public.py`, soát bí mật (token/key/PII)
- [ ] P1 push `main`, mở repo bằng cửa sổ ẩn danh kiểm tra public
- [ ] **P1, P2, P3 mỗi người** nộp link repo + cùng commit SHA trên LMS trước 23h59

## Bonus (sau CP6, tuỳ chọn)

- [ ] Chọn bài, chạy `python src/run_bonus.py <lệnh>`; chép kết quả `outputs/bonus/` → `bonus/`; không đặt trong `submission/`
