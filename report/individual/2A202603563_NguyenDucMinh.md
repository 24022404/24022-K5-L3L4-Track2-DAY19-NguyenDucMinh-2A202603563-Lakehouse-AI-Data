# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Nguyễn Đức Minh
- MSSV: 2A202603563
- Lớp: L3-Track2
- Repo bài nộp: ducminhnwork/K5-L3L4-Track2-DAY19-NguyenDucMinh-2A202603563-Lakehouse-AI-Data
- Commit được nộp: (điền mã commit CP5 từ `git log --oneline`)
- Python, hệ điều hành và phiên bản dependency thực tế: Python 3.12, Windows, pytest 8.4.2, numpy 2.0.2

## 2. Tóm tắt cách làm

Làm 5 checkpoint (M1–M5) và cả stretch S1, mỗi checkpoint một commit trong `lab/src/template.py`. Luồng: nạp corpus v1 vào bảng, ghim run manifest, cập nhật lên v2, đọc lại snapshot cũ, xóa logic rồi xóa vật lý chunk thu hồi, nhúng lại vector theo content hash, và cắt tỉa file theo phân vùng. Giới hạn: engine chỉ mô phỏng bằng JSON/JSONL, embedder là test double bằng hash, không phải Iceberg hay model Qwen thật.

## 3. Kết quả và bằng chứng

Code: `../../lab/src/template.py`. Log: `../../lab/results/pytest-core.txt` (8 passed), `pytest-edge.txt` (20 passed), `pytest-stretch.txt` (2 passed), manifest `run_manifest.json`. Số liệu chi tiết ở Phụ lục.

### M1 — Time Travel và Run Manifest

Commit: CP1. Hàm: `build_run_manifest`, `run_time_travel_proof`. Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k m1 -q`. Đọc snapshot cũ thấy 1.5%, latest thấy 2.0%, current snapshot vẫn là v2.

Time travel là đọc dữ liệu từ một phiên bản cũ; vì đọc chỉ để xem nên bảng không bị rollback. Run manifest ghim lại thông số của một lượt chạy (snapshot, model, dimension, prompt, index) để dựng lại đúng kết quả hôm trước.

### M2 — Direct Path và Catalog

Commit: CP2. Hàm: `run_direct_vs_catalog_drill`. Lệnh: `... -k m2 -q`. Direct path đọc 8 dòng và từ chối ghi; catalog ghi được dòng thứ 9, snapshot tiến lên.

Catalog còn giữ và kiểm phiên bản trước khi commit, nên ghi qua catalog an toàn; đọc trực tiếp theo đường dẫn thì chỉ đọc được.

### M3 — Delete-But-Still-There

Commit: CP3. Hàm: `run_delete_but_still_there_drill`. Lệnh: `... -k m3 -q`. Sau delete, latest không có chunk nhưng snapshot cũ và file vẫn còn. Sau expire không đọc được snapshot cũ nhưng file vẫn còn. Sau remove orphan, file bị xóa thật.

Delete chỉ ẩn dữ liệu; remove orphan mới xóa thật.

### M4 — Hash-Keyed Incremental Re-Embed

Commit: CP4. Hàm: `reembed_incremental`. Lệnh: `... -k m4 -q`. Số lần gọi embedder lần lượt là 8, 2 và 8; tổng 18 hàng vector, có cả 64d và 128d.

Giữ lại các hàng vector cũ để không mất vector đang dùng khi chuyển sang chiều mới. Khi sửa tài liệu chỉ 2 chunk đổi content hash nên chỉ gọi embedder 2 lần.

### M5 — Partition Pruning

Commit: CP5. Hàm: `run_partition_pruning_drill`. Lệnh: `... -k m5 -q`. Plan có 4 file, quét 1 file, bỏ qua 3 file, trả đúng CHUNK-COD-01A và CHUNK-COD-01B.

Pruning bỏ qua các file chắc chắn không khớp trước khi đọc dữ liệu.

### Stretch S1: v2→v3 (tùy chọn, +5)

Commit: S1. Hàm: `run_v2_to_v3_upgrade_drill`. Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -m stretch -q` (2 passed, log `pytest-stretch.txt`). Snapshot v2 có 8 dòng, v3 có 7 dòng, có `_row_id` và sidecar JSON `puffin/dv-*.json` mô phỏng deletion vector.

## 4. Quyết định kỹ thuật

Quyết định: dùng khóa `(chunk_hash, model_id, dimension)` và giữ nguyên các hàng vector cũ. Đầu vào là danh sách chunk và vector đã có; đầu ra là danh sách vector đầy đủ, chỉ gọi embedder cho chunk chưa có khóa. Đánh đổi: tốn thêm chỗ lưu vì giữ cả vector cũ, nhưng không mất vector khi cutover. Đây là engine mô phỏng với embedder bằng hash, không phải model ngữ nghĩa thật.

## 5. Khó khăn và cách xử lý

Không gặp lỗi lớn. `git am` áp dụng được ngay; chỉ cần cài thêm `numpy==2.0.2` theo `lab/config/requirements.txt`, sau đó test đạt.

## 6. Tự đánh giá và sử dụng AI

Tự đánh giá: đủ CP1–CP5 và S1 theo RUBRIC, test đều đạt; chưa thấy phần nào chưa đạt.

Dùng Claude để viết code các hàm; sau đó tôi tự chạy kiểm tra trên máy local (check_frozen.py, 8 passed, 20 passed, 2 passed).

## 7. Tài liệu tham khảo

Tài liệu đề bài trong repo (`docs/`, student_guide) và Claude (dùng để viết code). Không dùng nguồn ngoài khác.


---
## PHỤ LỤC — Số liệu chạy thật

Log: `lab/results/pytest-core.txt` (8 passed), `pytest-edge.txt` (20 passed), `pytest-stretch.txt` (2 passed). Manifest: `lab/results/run_manifest.json`. `check_frozen.py`: FROZEN OK 17/17.

- M1: snap_v1 = 1001, snap_v2 = 1002. Đọc snapshot 1001 thấy 1.5%, latest thấy 2.0%; current snapshot sau time travel vẫn là 1002; 8 chunk_hash.
- M2: direct path đọc 8 dòng và bị chặn ghi (PermissionError); catalog ghi được dòng thứ 9, snapshot tiến lên.
- M3: sau delete: latest không có chunk, snapshot cũ có, file còn. Sau expire: không đọc được snapshot cũ, file vẫn còn. Sau remove_orphan_files: file mất (1 file bị xóa).
- M4: số lần gọi embedder 8, 2, 8; tổng 18 hàng vector; có cả 64d và 128d.
- M5: 4 file, quét 1, bỏ qua 3; kết quả CHUNK-COD-01A, CHUNK-COD-01B.
- S1 (tùy chọn): format version 3, snapshot v2 có 8 dòng, v3 có 7 dòng, có sidecar `puffin/dv-*.json` và `_row_id`.
