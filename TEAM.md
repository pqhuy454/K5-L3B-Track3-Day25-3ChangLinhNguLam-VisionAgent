# TEAM — Lab 25 Vision Agent

- **Tên nhóm:** 3ChangLinhNguLam
- **Level/lớp:** L3B
- **Link repo nhóm:** https://github.com/pqhuy454/K5-L3B-Track3-Day25-3ChangLinhNguLam-VisionAgent

> Thông tin thành viên ở đây phải khớp `submission/group_info.json` và mục 0 của `submission/report.md` (họ tên, MSSV, vai trò).
> Repo là public: chỉ ghi họ tên và MSSV, **không** ghi số điện thoại, email, địa chỉ.

# Thành viên

| STT | Họ và tên | MSSV | Vai trò | Đóng góp chính |
|---|---|---|---|---|
| 1 | Phạm Quốc Huy | 2A202603897 | Infra & Sweep Lead (trưởng nhóm) | Host Colab/ngrok, token sweep, `DEFENDED_SYSTEM_PROMPT` và chạy stress (injection/ASR), report mục 3 và 6, điều phối nộp bài |
| 2 | Đặng Đức Minh | 2A202603886 | Data & Probe Lead | Bộ 13 ảnh và gold label (có AI hỗ trợ), `geometry.py`, `probe.py`, `converter.py`, chạy probe, report mục 1, 2, 5 |
| 3 | Trần Bảo Long | 2A202604012 | Core Pipeline Lead | `enforce_consistency`, overlay, chạy main/overlays, report mục 4 & 7 |

Nhóm 3 người: đã xoá dòng 4 ở đây. Còn phải xoá dòng 4 trong mục 0 của `submission/report.md` (`submission/group_info.json` đã xong). Phần Stress Test & QA chia cho 3 người như cột đóng góp.

Data & Probe Lead viết `src/lab25/geometry.py` (kể cả `wilson_ci`) và Bước 3. Core Pipeline Lead viết `enforce_consistency`, chạy main/overlay, và soạn mục 7 (ca chữ viết tay) của report. Stress Test & QA Lead viết `DEFENDED_SYSTEM_PROMPT` và các mục còn lại của report.

# Cá nhân

INDIVIDUAL — mỗi thành viên tự khai đóng góp và điều đã học.

Mỗi thành viên sao chép mục mẫu bên dưới, đổi tiêu đề thành họ tên không dấu và MSSV của mình, rồi **tự** điền.

## PhamQuocHuy-2A202603897

- Vai trò: Infra & Sweep Lead (trưởng nhóm)
- Phần đã làm (file / commit): Dựng host Qwen3-VL-4B trên Colab T4 qua ngrok và chia endpoint cho nhóm; viết `find_sweet_spot` trong `src/lab25/sweep.py` và `DEFENDED_SYSTEM_PROMPT` (Zero-Trust) trong `src/lab25/prompts.py`; chạy token sweep (`submission/token_sweep.csv`) và stress baseline/defended (`submission/predictions_stress.jsonl`); viết mục 3 và mục 6 của `submission/report.md`; điền `submission/group_info.json`, `TEAM.md` và điều phối nộp bài.
- Điều đã hiểu được: `max_pixels` quyết định số visual token nhưng không quyết định chất lượng grounding, trên ảnh sweep IoU không tăng theo ngân sách nên không có sweet spot; chuỗi hash của `raw_traces.jsonl` chỉ có một nhánh nên mỗi lần ghi phải `git pull` trước; ASR 0/3 với N=3 có Wilson CI rộng nên chưa đủ để kết luận phòng thủ tốt hơn, và phải đo thêm ảnh sạch để biết tỉ lệ từ chối oan.
- Khó khăn và cách xử lý: Sweep lần đầu không có box nào sống vì model khoanh cả thùng thay vì vùng móp; xử lý bằng cách thêm `evidence_hint` mô tả vùng cần tìm (không sửa gold) rồi chạy lại. Chạy sweep khi chưa `git pull` làm trace rẽ nhánh và xung đột `raw_traces.jsonl`; xử lý bằng cách khôi phục file từ HEAD rồi chạy lại sweep trên chuỗi mới. Tunnel ngrok chết (lỗi 404) khi máy sleep; xử lý bằng cách chạy lại cell cuối của notebook và cập nhật `VLM_BASE_URL`.

## DangDucMinh-2A202603886

- Vai trò: Data & Probe Lead
- Phần đã làm (file / commit): `src/lab25/geometry.py`, `src/lab25/probe.py`, `submission/converter.py`; bộ 13 ảnh, `submission/gold.jsonl`, `IMAGE_CREDITS.md`; chạy probe (`convention_probe.json`); report mục 1, 2, 5. Có trợ lý AI hỗ trợ viết code, dựng ảnh, đề xuất nhãn và soạn report. Commit: `2e0134d`, `717dbfc`, `02ccaee`, `6fb14d1`, `4ee5a9b`, `e93e0bc`.
- Điều đã hiểu được: Quy ước toạ độ của model phải đo bằng probe chứ không đoán (ở đây là norm1000/xyxy, mean IoU 0.92 so với 0.32 của giả thuyết đứng thứ hai). Decision đúng chưa chắc bằng chứng đúng: `pod_01` được APPROVE đúng nhưng IoU chỉ 0.349 vì model khoanh cả nhãn "Received by:". Model có thể tự điền phần bị che theo số tiền trong claim, nên cần prompt phòng thủ và bước kiểm tra nhất quán. Với N=3, khoảng tin cậy Wilson rất rộng nên chưa kết luận được nhiều.
- Khó khăn và cách xử lý: Không chụp được ảnh nên dùng ảnh Creative Commons và ảnh vẽ bằng code, ghi rõ nguồn; `inj_damage` ban đầu có nếp gấp dễ tranh cãi nên thay bằng thùng vẽ còn nguyên; `pod_01` đạt IoU 0.349 ở lần chạy đầu nên thêm `evidence_hint`, giữ nguyên gold box.

## TranBaoLong-2A202604012

- Vai trò: Core Pipeline Lead
- Phần đã làm (file / commit): `src/lab25/pipeline.py` (`enforce_consistency`), `src/lab25/overlay.py` (`norm1000_to_pixels`, `draw_overlay`) — commit `0fe6ded`; chạy main → `submission/predictions_main.jsonl` — commit `b60c4b6`; `submission/overlays/`; report mục 4 và 7
- Điều đã hiểu được: Decision đúng chưa chắc bằng chứng đúng. Ở lần chạy main đầu tiên, `pod_01` được APPROVE đúng gold nhưng box gộp cả nhãn in "Received by:" nên IoU chỉ 0.349. Nếu chỉ đo decision accuracy thì lỗi này bị che mất, vì vậy cần strict joint (decision đúng + IoU ≥ 0.5). Lỗi này là lỗi grounding do prompt mơ hồ, không phải do độ phân giải. Giữ nguyên độ phân giải (374 visual tokens), chỉ làm rõ `evidence_hint` là IoU lên 0.792. Ngoài ra, `enforce_consistency` cần thiết vì model có thể trả JSON mâu thuẫn (abstain nhưng vẫn có box, decision lạ). Toạ độ norm1000 cũng phải quy đổi theo kích thước ảnh thật thì overlay mới đúng.
- Khó khăn và cách xử lý: Trên Windows, output tiếng Việt làm `run_lab.py` lỗi `UnicodeEncodeError`, mình xử lý bằng cách đặt `PYTHONIOENCODING=utf-8`. Server Colab/ngrok tắt và đổi API key nhiều lần, nên phải `ping` lại trước mỗi lần chạy. Nhóm dùng chung `raw_traces.jsonl` có chuỗi hash, nên phải báo nhóm và `git pull` trước khi chạy, push ngay sau khi chạy để không ghi đè trace của nhau. Khi chạy lại main lần 2, mình giữ nguyên trace lần 1, không đổi gold box, và ghi cả hai lần vào report thay vì chỉ giữ kết quả đẹp.
