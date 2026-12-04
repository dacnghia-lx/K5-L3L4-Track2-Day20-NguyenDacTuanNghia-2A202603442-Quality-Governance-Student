# Báo cáo công bố orders

Trả lời năm câu R7 bằng kết quả của chính lần chạy đã nộp. Mỗi câu 3–6 câu văn, toàn báo cáo tối đa 2 trang. Nêu số đo hoặc ID, đường dẫn và cơ chế tạo kết quả.

Giữ các tiêu đề và viết câu trả lời ngay dưới dòng nguồn số liệu.

## R1 · Chất lượng và đối soát

Trên dữ liệu tích hợp, từng chiều có bao nhiêu đơn vị lỗi và action nào được áp dụng? Rule nào dùng `WARN` thay cho `HOLD`, và điều gì xảy ra nếu đổi mức? Vì sao Gold so theo nhóm? Dẫn chênh lệch O-1042.

Nguồn số liệu: `results/quality.json` (khóa `integration`), `results/integration.json`, `results/gate.json` (`hold.order_diffs`).

Q01 (accuracy) có 32/4.054 đơn vị lỗi và Q02 (consistency) có 8/2.000, cả hai yêu cầu `HOLD`. Q03 (completeness) có 9/4.252 lần nhận lỗi và Q04 (validity) có 27/4.252, đều yêu cầu `QUARANTINE`. Q05 ghi `WARN` cho 162/4.090 khóa bị lặp, nên đổi thành `HOLD` sẽ chặn cả lô có replay mà Silver xử lý được. Q06 có 60/4.252 lần nhận ngoài cửa sổ nhưng tỷ lệ đạt vẫn trên 95%, nên action là `PASS`. Ở ca hold, O-1042 có 240.000 VND ở Silver và 480.000 VND ở ứng viên Gold, và phép so số dòng và số tiền theo ngày UTC, vùng, tiền tệ tại cùng cutoff giúp phát hiện cả sai lệch bù trừ giữa các nhóm. Ở lô tích hợp, ứng viên ban đầu bị giữ, còn ứng viên từ Silver sau xử lý được công bố một lần với 1.630 dòng đơn đã trả tiền, tổng 358.429.000 VND trong 42 nhóm.

## R2 · Nguồn đối chứng

Chỉ ra một đơn cụ thể bị Q01 bắt nhưng qua Q04. Vì sao validity chưa đủ để bảo đảm accuracy và hệ thật cần nguồn đối chứng gì?

Nguồn số liệu: `results/quarantine.jsonl` (dòng `rule_id` = `Q01`), `data/integration/order_events.jsonl` (đọc dòng theo `raw_ref`), `data/integration/payments_ledger.csv`.

Lần nhận `orders:0:816` nằm ở dòng 817 của tệp sự kiện tích hợp, thuộc đơn O-00141 và `source_seq=2`. Trạng thái `paid` và số nguyên không âm 261.500 VND thỏa Q04. Sổ thanh toán ghi 261.000 VND cho cùng khóa, nên Q01 phát hiện chênh 500 VND và nhật ký cách ly ghi `ACCURACY_MISMATCH`. Khi vận hành, cần đối chiếu với giao dịch đã xác nhận từ hệ thống thanh toán độc lập, có khóa và thời điểm chốt tương ứng.

## R3 · Hợp đồng và RACI

Giải thích ba kết quả bằng reason trong JUnit. Đề xuất version, thời gian giữ song song hai cột và người duyệt khi đổi `status` sang `order_status`. Ghi một dòng RACI từ ownership, có đúng một A. Nếu làm S2, đối chiếu với datacontract-cli.

Nguồn số liệu: `results/ci/results.xml`, `results/ci/summary.json`, `contracts/ownership.yaml`.

Đổi tên ở 1.5.0 làm mất `status` và thêm cột bắt buộc `order_status`, nên JUnit ghi `BREAKING_REQUIRES_MAJOR`. Candidate 2.0.0 thiếu duyệt bị chặn với `MISSING_CONSUMER_APPROVAL`, còn ca đủ duyệt theo phiên bản và SHA-256, khớp migration và vượt fixture, ghi `MIGRATION_VERIFIED`. Đề xuất phát hành `order_status` dưới dạng cột tùy chọn ở bản minor, ghi song song hai cột trong hai chu kỳ phát hành và kiểm tra lượt đọc cột cũ trước khi bỏ ở 2.0.0. Cần xác nhận của `revenue_dashboard`, `cancel_training_set` và `orders_agent` trên đúng candidate. Theo ownership, A là `orders_owner`, R là `orders_steward` và `platform_custodian`, C là `privacy_officer` cùng ba consumer.

## R4 · Lineage và độ phủ

Nêu run ID thật của `normalize_orders` và đường tới `serving.orders_agent/order_status`. Coverage 2/3 cho phép kết luận gì về view và cần sự kiện nào để xác nhận?

Nguồn số liệu: `results/lineage/deck/events.jsonl`, `results/lineage/deck/impact.json`, `results/lineage/full/impact.json`.

Trong ca deck, run `normalize_orders` có ID `7924f02e-8cad-5692-bb04-7b3993fccb16`. Hai cạnh quan sát được nối `bronze.order_events/after.status` → `silver.orders/status` → `serving.orders_agent/order_status`, nên thay đổi từ Bronze có tác động đã xác nhận đến view. Với độ phủ 2/3, ảnh hưởng từ `source.orders/status` đến view vẫn là `POSSIBLE_IMPACT`. Ca full bổ sung cặp `START` và `COMPLETE` của `ingest_orders`, với facet cấp cột trên output Bronze nối trường đầu nguồn vào `after.status`. Độ phủ lên 3/3 và toàn bộ đường đi được xác nhận.

## R5 · Quyền đọc và lưu giữ

Đối chiếu một allow và một deny theo request ID. Nêu một ca detector báo nhầm hoặc bỏ sót, hoặc ghi rõ kết quả quan sát nếu không có lỗi. Nhãn hợp đồng bảo vệ gì khi detector bỏ sót? Dựa trên Luật 91/2025/QH15 và Nghị định 356/2025/NĐ-CP, trường nào cần bảo vệ, view đáp ứng đến đâu và đề xuất giữ quarantine bao lâu? Dẫn điều khoản theo [LEGAL_NOTES](../docs/LEGAL_NOTES.md).

Nguồn số liệu: `results/audit.jsonl`, `results/access.json`, `results/pii.json` (`errors`), `docs/LEGAL_NOTES.md`.

`req-01` cho `agent_north` đọc một dòng NORTH qua view với `ALLOW_REGION`, còn `req-03` yêu cầu SOUTH nên ghi `REGION_DENIED`, trả 0 dòng và thực hiện 0 truy vấn. Detector khớp đúng 78 span, không báo nhầm hoặc bỏ sót trên fixture công khai, nên kết quả này chỉ đo các mẫu đã thử. Họ tên, điện thoại, số định danh, email và mã khách hàng có thể liên kết cần bảo vệ theo Điều 2 khoản 1 Luật 91/2025/QH15 và Điều 3 khoản 1, 7, 11 Nghị định 356/2025/NĐ-CP. View loại các cột định danh trực tiếp khỏi projection, che email và giới hạn vùng, còn gateway che span trong ghi chú, nhưng mã đơn và miền email vẫn có thể hỗ trợ liên kết. Theo đề xuất vận hành của lab, giữ quarantine tối đa 30 ngày để đối soát và phát lại, xóa sớm khi xong, ghi người duyệt và lý do nếu phải giữ theo legal hold. Thời hạn 30 ngày là đề xuất theo mục đích, dựa trên nguyên tắc tại Điều 3 khoản 2–4 và Điều 14 khoản 1, 3 của Luật. [Căn cứ của lab](../docs/LEGAL_NOTES.md)
