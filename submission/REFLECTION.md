# Phản tư kỹ thuật

| Nội dung | Ghi nhận |
|---|---|
| Một quyết định kỹ thuật đã đổi sau phép kiểm. Ghi tên phép kiểm và thay đổi. | Lượt `run.py test` đầu tiên báo PermissionError tại thư mục tạm mặc định của pytest trên Windows. Quá trình kiểm chứng chuyển `PYTEST_DEBUG_TEMPROOT` vào `.work/pytest-temp`, giữ nguyên mã và test frozen; chạy lại được 88 passed, 26 skipped, 2 deselected. |
| Một giới hạn còn lại và tình huống ảnh hưởng đến kết quả. | Detector regex chỉ xử lý các định dạng PII của lab: họ tên hoặc số bị chèn ký tự ngoài mẫu trong ghi chú có thể bị bỏ sót. Nhãn và projection bảo vệ các cột riêng, nhưng chưa thay thế kiểm thử trên dữ liệu đại diện; email đã che và mã đơn vẫn có thể liên kết lại. Các stretch, triển khai dịch vụ thật và workflow GitHub từ xa chưa được kiểm. |
| Mức dùng AI theo RULES, công cụ và phần đã dùng nếu có, cùng cách tự kiểm. | Có dùng OpenAI Codex để đọc tài liệu, sinh mã CP1–CP5, SQL, bước workflow CP3 và soạn báo cáo/phản tư từ kết quả chạy thực tế. Codex đã chạy preflight, baseline, check CP1–CP5, ci-matrix, toàn bộ test và run.py all; evaluate.py ghi D=85/85. |
