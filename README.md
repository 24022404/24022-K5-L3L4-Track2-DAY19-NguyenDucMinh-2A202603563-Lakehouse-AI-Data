# Lab 19 — Lakehouse và quản lý dữ liệu AI có phiên bản

**Bài cá nhân · K5 · L3/L4 · Track2 · Day19.**
Buổi thực hành theo đề: 03/12/2026, 15:45–17:35 GMT+7 (110 phút); kiểm tra tại lớp 17:35–18:00. Hạn nộp: **23:59 GMT+7 ngày 03/12/2026**, trừ thông báo riêng của coach/LMS.

## Bạn sẽ làm ra gì?

Bạn hoàn thiện `src/template.py` trên dữ liệu tổng hợp LogiX-VN, giữ kết quả tự kiểm và tự viết báo cáo `report/individual/MSSV_HoTen.md`. Trọng tâm là truy lại phiên bản dữ liệu, quan sát xóa logic/vật lý và chỉ tính lại vector cho nội dung đổi.
Mỗi checkpoint có sản phẩm và dấu hiệu hoàn thành trong [CHECKPOINTS.md](CHECKPOINTS.md). Điểm và bằng chứng nằm ở [RUBRIC.md](RUBRIC.md).

## Chuẩn bị và bắt đầu

Repo đề bài: [K5-L3L4-Track2-Day19-Lakehouse-AI-Data](https://github.com/VinUni-AI20k/K5-L3L4-Track2-Day19-Lakehouse-AI-Data). Tải hoặc clone repo này trước khi thực hiện các bước bên dưới.

Dùng Python 3.10 trở lên; core chạy trên laptop, không cần API key, tài khoản cloud hoặc Docker. Cài dependency cần Internet một lần; sau đó core chạy cục bộ. Mở terminal tại thư mục chứa README này:

```bash
python -m venv .venv
```

Kích hoạt môi trường trước khi cài dependency. PowerShell dùng `.venv\Scripts\Activate.ps1`; Bash dùng `source .venv/bin/activate` trên Linux/macOS hoặc `source .venv/Scripts/activate` trên Git Bash/Windows. Sau khi kích hoạt, chạy:

```bash
python -m pip install -r config/requirements.txt
python src/template.py
python tools/test_lab.py tests/autograder -q -m "not stretch"
```

Nếu PowerShell chặn activation, dùng trực tiếp `.venv\Scripts\python.exe` cho các lệnh Python. Starter smoke phải kết thúc không crash; test chức năng ban đầu chưa đạt vì các TODO chưa được làm. Pytest mặc định kiểm **bài học viên**.

## Cấu trúc và phạm vi chỉnh sửa

```text
README.md / CHECKPOINTS.md / RUBRIC.md / RULES.md / SUBMISSION.md
src/                 # template.py là bài làm; engine được cấp
tests/               # autograder, test biên và test FROZEN
config/              # dependency, cấu hình pytest và FROZEN.sha256
docs/                # hướng dẫn, HTML offline và tài liệu tham khảo
raw-data/            # dữ liệu tổng hợp dùng chung
report/individual/   # mẫu báo cáo phải đổi tên
results/             # log và bằng chứng chạy bài
tools/               # lệnh kiểm FROZEN, chạy test và dựng HTML
```

Chỉ sửa `src/template.py`; giữ `lakehouse_engine.py`, dữ liệu và bộ kiểm thử. Đọc [hướng dẫn](docs/student_guide.md), làm [bài tập](docs/exercises.md), rồi đối chiếu [luật](RULES.md) và [cách nộp](SUBMISSION.md).

## Hướng dẫn HTML offline và tự kiểm FROZEN

Mở [docs/guide/index.html](docs/guide/index.html) trực tiếp trong trình duyệt sau khi tải toàn bộ repo. Giữ index.html, styles.css và app.js cùng thư mục guide; không cần server, CDN hoặc Internet để đọc nội dung và dùng mô phỏng. Hướng dẫn gồm checkpoint, đề bài, rubric, luật, cách đặt tên và mẫu báo cáo. Xem [cách sử dụng](docs/visual-guide.md).

Trước khi chạy test và trước khi nộp, kiểm file khóa:

```bash
python tools/check_frozen.py
```

FROZEN OK cho biết các file trong [config/FROZEN.sha256](config/FROZEN.sha256) khớp bản phát hành. Pytest cũng kiểm FROZEN trước khi thu thập test; nếu file khóa bị sửa/mất hoặc manifest hỏng, pytest dừng và chỉ rõ file cần khôi phục. Code học viên trong src/template.py, báo cáo và results không nằm trong danh sách khóa.

## Giới hạn mô phỏng

Engine dùng JSON/JSONL mô phỏng một số khái niệm Iceberg v2/v3; không tạo bảng Iceberg hay Puffin chuẩn để DuckDB/Spark mở trực tiếp. Embedder là test double bằng hash, không phải model Qwen.
Xem [phạm vi và nguồn tham khảo](docs/references/README.md). Stretch v2→v3 là tùy chọn +5, tách khỏi 100 điểm core; dùng marker stretch để kiểm riêng.

## Nguồn cấu trúc

Nguồn quy ước: [skeleton-lab](https://github.com/khvavuong/skeleton-lab) và [quy ước chung](https://docs.google.com/document/d/1B8_fm3z2rF3puF3ehDucY5ZThoDqWEu2QV7tPaaq13g/edit). Dùng tên khóa K5, level L3/L4 và Track2 như Lab17; giữ số Day của đề.
Tên repo đề bài là `K5-L3L4-Track2-Day19-Lakehouse-AI-Data` theo quy ước trên.


## Các lệnh thường dùng

```bash
python tools/check_frozen.py
python src/template.py
python tools/test_lab.py tests/autograder -q -m "not stretch"
python tools/test_lab.py tests/test_edge_cases.py tests/test_frozen.py -q
```

tools/test_lab.py tự chọn config/pytest.ini và root repo. Dùng lệnh này khi tự kiểm để có cùng cấu hình trên Windows và Linux; pytest luôn kiểm bài học viên trừ khi coach chọn reference trong bản supporter. Học viên chỉ sửa src/template.py, báo cáo và kết quả theo RULES.md.
