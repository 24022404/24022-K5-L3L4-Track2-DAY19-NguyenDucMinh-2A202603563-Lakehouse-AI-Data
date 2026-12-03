# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Nguyễn Đức Minh
- MSSV: 2A202603563
- Lớp: L3-Track2
- Repo bài nộp: ducminhnwork/K5-L3L4-Track2-DAY19-NguyenDucMinh-2A202603563-Lakehouse-AI-Data
- Commit được nộp: (điền mã commit CP5 từ `git log --oneline`)
- Python, hệ điều hành và phiên bản dependency thực tế: Python 3.12, Windows, pytest 8.4.2, numpy 2.0.2

## 2. Tóm tắt cách làm

Mô tả cách ghim run manifest, đọc snapshot, xóa logic/vật lý và cập nhật vector theo content hash trong Lab 19. Nêu checkpoint đã hoàn thành và giới hạn của engine JSON/JSONL, embedder bằng hash.

## 3. Kết quả và bằng chứng

Dẫn đến code `../../lab/src/template.py` và log đã tạo trong `../../lab/results`. Không thay hướng dẫn bằng số mẫu của đề nếu chưa chạy ra kết quả đó.

### M1 — Time Travel và Run Manifest

Ghi hành vi quan sát được, lệnh kiểm tra, commit và đường dẫn log. Giải thích bằng kết quả của bạn: Đọc được 1.5% ở snapshot cũ và 2.0% ở latest; current snapshot vẫn là v2.

### M2 — Direct Path và Catalog

Ghi hành vi quan sát được, lệnh kiểm tra, commit và đường dẫn log. Giải thích bằng kết quả của bạn: Direct path đọc 8 dòng và từ chối ghi; catalog ghi được dòng thứ 9, snapshot tiến lên.

### M3 — Delete-But-Still-There

Ghi hành vi quan sát được, lệnh kiểm tra, commit và đường dẫn log. Giải thích bằng kết quả của bạn: Sau delete: latest không có chunk, snapshot cũ và file vẫn còn. Sau expire: API qua catalog không đọc snapshot cũ. Sau cleanup: file thu hồi không còn.

### M4 — Hash-Keyed Incremental Re-Embed

Ghi hành vi quan sát được, lệnh kiểm tra, commit và đường dẫn log. Giải thích bằng kết quả của bạn: Số lần gọi lần lượt là 8, 2 và 8; tổng 18 hàng vector, đồng thời có 64d và 128d.

### M5 — Partition Pruning

Ghi hành vi quan sát được, lệnh kiểm tra, commit và đường dẫn log. Giải thích bằng kết quả của bạn: Plan có 4 file, bỏ qua ít nhất 2 file và trả đúng CHUNK-COD-01A, CHUNK-COD-01B.

### Stretch S1: v2→v3 (tùy chọn, +5)

Nếu làm S1, dẫn log hai test stretch, snapshot 8/7 dòng, row ID và sidecar JSON mô phỏng deletion vector. Điểm +5 ghi riêng ngoài 100 điểm core; nếu bỏ qua, ghi rõ.

## 4. Quyết định kỹ thuật

Chọn một quyết định ảnh hưởng kết quả, giải thích đầu vào/đầu ra và đánh đổi. Phân biệt khái niệm production với phần engine mô phỏng.

## 5. Khó khăn và cách xử lý

Ghi lỗi thực tế, cách tái hiện, sửa đổi và kiểm tra lại.

## 6. Tự đánh giá và sử dụng AI

Đối chiếu từng CP với docs/RUBRIC.md, nêu phần chưa đạt. Ghi công cụ AI, mục đích sử dụng và việc bạn đã tự kiểm chứng.

## 7. Tài liệu tham khảo

Liệt kê nguồn và phần tham khảo, hoặc ghi không dùng nguồn ngoài.


---
## PHỤ LỤC — Số liệu chạy thật

Log: `lab/results/pytest-core.txt` (8 passed), `pytest-edge.txt` (20 passed), `pytest-stretch.txt` (2 passed). Manifest: `lab/results/run_manifest.json`. `check_frozen.py`: FROZEN OK 17/17.

- M1: snap_v1 = 1001, snap_v2 = 1002. Đọc snapshot 1001 thấy 1.5%, latest thấy 2.0%; current snapshot sau time travel vẫn là 1002; 8 chunk_hash.
- M2: direct path đọc 8 dòng và bị chặn ghi (PermissionError); catalog ghi được dòng thứ 9, snapshot tiến lên.
- M3: sau delete: latest không có chunk, snapshot cũ có, file còn. Sau expire: không đọc được snapshot cũ, file vẫn còn. Sau remove_orphan_files: file mất (1 file bị xóa).
- M4: số lần gọi embedder 8, 2, 8; tổng 18 hàng vector; có cả 64d và 128d.
- M5: 4 file, quét 1, bỏ qua 3; kết quả CHUNK-COD-01A, CHUNK-COD-01B.
- S1 (tùy chọn): format version 3, snapshot v2 có 8 dòng, v3 có 7 dòng, có sidecar `puffin/dv-*.json` và `_row_id`.
