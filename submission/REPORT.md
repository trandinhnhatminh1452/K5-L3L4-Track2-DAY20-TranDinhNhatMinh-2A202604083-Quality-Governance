# Báo cáo công bố orders

Bằng chứng được sinh bằng `run.py all` và kiểm bằng `evaluate.py`; dữ liệu hoàn toàn giả lập.

## R1 · Chất lượng và đối soát

Nguồn số liệu: `results/quality.json` (khóa `integration`), `results/integration.json`, `results/gate.json` (`hold.order_diffs`).

Trên lô tích hợp, Q01 lỗi 32/4054 và Q02 lỗi 8/2000, đều `HOLD`; Q03 lỗi 9/4252 và Q04 lỗi 27/4252, đều `QUARANTINE`; Q05 lỗi 162/4090, action `WARN`.
Q06 lỗi 60/4252 nhưng tỷ lệ đúng hạn 98,59% vẫn vượt ngưỡng 95%, nên action `PASS`, còn `late_receipt_notice` là `WARN`.
Q05 và Q06 được cấu hình severity/action `WARN`: đổi action thành `HOLD` sẽ chặn lô khi rule không đạt, nhưng không tự làm Q06 đang đạt thành lỗi.
Gold đối soát theo `(cutoff_utc, order_date_utc, region, currency)` để sai lệch giữa các nhóm không triệt tiêu nhau trong tổng tiền.
Ở fixture O-1042, Silver là 240.000 VND còn candidate là 480.000 VND, khiến ca `hold` giữ `gold-prev`.
Lô tích hợp ban đầu bị giữ; sau cách ly và phục hồi, Gold công bố một lần với 1.630 đơn paid, tổng 358.429.000 VND trong 42 nhóm.

## R2 · Nguồn đối chứng

Nguồn số liệu: `results/quarantine.jsonl` (dòng `rule_id` = `Q01`), `data/integration/order_events.jsonl` (đọc dòng theo `raw_ref`), `data/integration/payments_ledger.csv`.

Đơn `O-00141`, seq 2, có `amount_vnd = 261500` và `status = paid` tại `order_events.jsonl#L817`, ingest ID `orders:0:816`.
Giá trị này qua Q04 vì số tiền là số nguyên không âm và trạng thái thuộc miền hợp lệ, nhưng ledger cùng khóa ghi 261.000 VND nên Q01 bắt sai lệch 500 VND.
`results/quarantine.jsonl` ghi rule `Q01`, code `ACCURACY_MISMATCH` và tham chiếu dòng nguồn, giúp kiểm chứng mà không chép payload vào audit.
Validity chỉ kiểm kiểu và miền; accuracy cần ledger thanh toán có thẩm quyền, cùng khóa, đơn vị tiền và mốc dữ liệu để đối chứng.

## R3 · Hợp đồng và RACI

Nguồn số liệu: `results/ci/results.xml`, `results/ci/summary.json`, `contracts/ownership.yaml`.

JUnit ghi `minor_rename` bị `BREAKING_REQUIRES_MAJOR`, `major_unapproved` bị `MISSING_CONSUMER_APPROVAL`, còn `major_approved` đạt `MIGRATION_VERIFIED` và fixture `PASS`.
Đổi tên làm mất cột cũ và thêm cột bắt buộc nên bản bỏ `status` phải tăng từ 1.4.0 lên 2.0.0; phê duyệt phải khớp version và SHA-256 candidate.
Trong tình huống giả lập, đề xuất bản chuyển tiếp 1.5.0 giữ `status` và thêm `order_status` optional với cùng giá trị trong 14 ngày lịch kể từ khi phát hành; chỉ bỏ `status` ở 2.0.0 khi cả ba consumer đã chuyển, kiểm thử đạt, không còn đọc cột cũ và `orders_owner` duyệt, nếu chưa đủ điều kiện sau 14 ngày thì tiếp tục giữ hai cột và ghi thời hạn gia hạn được duyệt.
Các consumer bắt buộc theo ownership là `revenue_dashboard`, `cancel_training_set` và `orders_agent`.
RACI lấy nguyên từ ownership: A=`orders_owner`; R=`orders_steward`, `platform_custodian`; C=`privacy_officer` và các consumer; tệp không khai báo I.
S2 chưa thực hiện nên chưa có đối chiếu datacontract-cli.

## R4 · Lineage và độ phủ

Nguồn số liệu: `results/lineage/deck/events.jsonl`, `results/lineage/deck/impact.json`, `results/lineage/full/impact.json`.

Run ID `normalize_orders` trong ca deck là `7924f02e-8cad-5692-bb04-7b3993fccb16`, có `START` rồi `COMPLETE` và được gắn vào `_ol_run_id` của Silver.
Đường tác động là `source.orders/status` → `bronze.order_events/after.status` → `silver.orders/status` → `serving.orders_agent/order_status`.
Coverage 2/3 chỉ xác nhận hai cạnh sau, nên tác động từ nguồn tới view là `POSSIBLE_IMPACT`, còn từ Bronze tới view là `CONFIRMED_IMPACT`.
Cần bổ sung cặp sự kiện ingest thành công với column lineage từ nguồn tới Bronze, như ca full đạt 3/3, để xác nhận toàn đường.
Run publish bị giữ phát `FAIL`, không có output Gold và không đóng góp cạnh thành công.

## R5 · Quyền đọc và lưu giữ

Nguồn số liệu: `results/audit.jsonl`, `results/access.json`, `results/pii.json` (`errors`), `docs/LEGAL_NOTES.md`.

`req-01` được `ALLOW_REGION`, chạy một SQL và trả O-1042 vùng NORTH với email đã che; `req-03` xin SOUTH bằng principal NORTH bị `REGION_DENIED`, trả rỗng và không chạy SQL.
Bộ span công khai ghi TP=78, FP=0, FN=0, precision=recall=1 và `errors=[]`; kết quả này chưa chứng minh detector đúng với mọi cách viết ngoài mẫu.
Nhãn hợp đồng và projection ngăn xuất họ tên, điện thoại, CCCD dù detector bỏ sót, còn PII trong ghi chú vẫn phụ thuộc detector span.
Theo [LEGAL_NOTES](../docs/LEGAL_NOTES.md), [Luật 91 Điều 2 khoản 1, Điều 3 khoản 2–4](https://congbao.cdnchinhphu.vn/CongBaoCP/VanBan/2025/6/45578/57730-1-2025971-97291-2025-qh15.pdf) và [Nghị định 356 Điều 3 khoản 1, 7, 11](https://datafiles.chinhphu.vn/cpp/files/vbpq/2026/01/356-nd.signed.pdf), cần bảo vệ các trường định danh và thông tin liên kết được với cá nhân.
View giảm cột, che email và lọc vùng nhưng mã đơn, email đã che vẫn có thể liên kết lại; việc bảo vệ tệp nguồn và quarantine cần quyền lưu trữ riêng.
Đề xuất cho lab là giữ quarantine tối đa 30 ngày lịch từ lần đầu cách ly để đối soát/phát lại, việc phát lại không đặt lại hạn lưu và dữ liệu được xóa sớm khi hết mục đích; ngoại lệ lưu giữ bắt buộc hoặc legal hold phải ghi căn cứ, phạm vi, người phê duyệt và ngày rà soát, với `orders_owner` phê duyệt chính sách sau khi tham vấn `privacy_officer` và pháp chế, đây là hạn vận hành đề xuất chứ không phải hạn luật định chung.
