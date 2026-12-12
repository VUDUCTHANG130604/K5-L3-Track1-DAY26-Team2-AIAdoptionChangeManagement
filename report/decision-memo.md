# Memo quyết định · Rà hồ sơ Day26 bằng Codex

**Đề xuất ngày 12/12/2026 — Sửa.** Team2 cần bổ sung bước kiểm nội dung và đo quy trình thủ công trước khi thử Codex trong các ca bàn giao. M1–M3 đều **Chưa đo**. Vũ Đức Thắng phụ trách quyết định triển khai và duyệt hồ sơ nộp. Việc nộp bài Day26 không phụ thuộc vào kết quả thử nghiệm 90 ngày.

## 1. Vướng mắc khi bàn giao

Bùi Mạnh Linh phải ghép căn cứ từ nhiều tệp khi rà thông tin nhóm (W1) và sản phẩm nộp bài (W2). Vị trí nguồn chưa được ghi đều theo từng tiêu chí (A1). Bốn mục W2 cũ cũng chưa kiểm riêng mức độ đáp ứng rubric (A2).

## 2. Bằng chứng và cách xử lý

- **A1 · E1–E3.** Từ `61b21ee` đến `7f44fc3`, số trường thành viên đã điền tăng từ 6/8 lên 8/8. Cả hai bản đều có 2/2 tệp và 2/2 liên kết đúng. Ở bản đầu, W1.3 chỉ rõ dòng thiếu, còn W2.4 buộc người nhận tìm lại ngưỡng trong hai tài liệu. Theo Mollick, Codex có thể lập nháp căn cứ, người rà giữ quyền chốt. Chưa biết cách này tiết kiệm bao nhiêu thời gian.
- **A2 · E4.** Khi bỏ bảng năm vùng khỏi một bản sao thử, bốn phép kiểm kỹ thuật vẫn đạt. Đối chiếu yêu cầu C1 mới phát hiện phần thiếu. Nhóm áp dụng chuỗi kiểm soát tin cậy để kiểm tiêu chí trước khi chạy, xác minh nháp và kiểm độc lập sau bàn giao. Xem [dashboard, mục 2.2](dashboard-v2.md#bang-chung).

## 3. Can thiệp chính

| Phụ trách | Việc làm và điều kiện hoàn thành |
|---|---|
| Bùi Mạnh Linh · A1 | Giao bảng có mã ca, phiên bản, trạng thái và vị trí căn cứ từng mục sau khi mở nguồn kiểm lại. |
| Vũ Đức Thắng · A2 | Duyệt W2.5 theo nội dung rubric. Thành viên còn lại lập đáp án độc lập trước khi xem nháp và kiểm từng ca trong 2 ngày làm việc. |

## 4. Điều kiện đổi quyết định

**Dừng ngay** việc dùng Codex cho cả W1 và W2 nếu chuyển dữ liệu sai quyền, tự động gửi hồ sơ thật hoặc bàn giao chính thức kết quả Đạt sai. Linh chuyển sang rà tay. Thắng chặn nộp bản bị ảnh hưởng, đính chính và chỉ duyệt thử lại sau khi khắc phục, kiểm lại. Lỗi nháp bị chặn trước bàn giao được sửa tại chỗ.

**Tiếp tục** thử giới hạn khi kiểm soát đạt và cả W1 lẫn W2 đạt ba ngưỡng trong kỳ 14 ngày, tối thiểu 5 ca hợp lệ cho từng chỉ số ở mỗi quy trình.

- **M1** ≥90% mục Codex đánh giá đúng và có căn cứ trên các ca giao AI, 4 mục/ca W1 và 5 mục/ca W2.
- **M2** ≤80% baseline thủ công cùng quy trình, tính theo trung vị phút từ nhận đến bàn giao lần đầu.
- **M3** ≤10% và ≤ baseline cùng quy trình, tính trên ca đủ 2 ngày làm việc theo dõi việc mở lại do lỗi rà.

**Sửa** nếu thiếu mẫu, chưa đủ thời gian theo dõi, kiểm soát chưa đạt hoặc một chỉ số trượt ngưỡng, kể cả khi xử lý nhanh hơn. Xét lại sau 14 ngày. Nếu chưa có nguồn ca mới, hoãn thử.

## 5. Việc tiếp theo

| Mốc | Trách nhiệm và cách kiểm |
|---|---|
| Ngày 0 | Thắng duyệt kế hoạch, quyền dữ liệu, nguồn ca, phiên bản checklist và người kiểm độc lập. |
| Ngày 1–14 | Linh ghi các ca thủ công nhận liên tiếp. Sau bàn giao mới chạy Codex riêng trên bản ẩn danh để đo M1. |
| Trước ngày 30 | Thắng chấm M1 và chốt M3 sau khi từng ca đủ 2 ngày làm việc. Linh thử đường lui thủ công cho cả hai quy trình. |
| Ngày 30 | Thắng chỉ cho thử khi đủ mẫu và đáp án, M2 gốc dương ở cả hai quy trình, kiểm soát và đường lui đạt. |
| Ngày 60 và 90 | Thắng xét kỳ gần nhất theo [quy tắc quyết định](dashboard-v2.md#quyet-dinh). Ngày 90 chỉ xét mở rộng khi hai kỳ liên tiếp đạt và đã có người tiếp quản. |

**Sử dụng AI.** Codex hỗ trợ soạn, đối chiếu Git và thử checklist trên bản sao. Bùi Mạnh Linh dùng Claude Code để sắp xếp tài liệu và bổ sung W2.5. Bản cuối giữ ngưỡng M1–M3, sửa cách diễn giải E4 và tách số đếm hồ sơ khỏi kết quả vận hành. Các phép kiểm gồm mở tệp theo commit, so ngưỡng giữa hai tài liệu và tính lại các ca biên ở mục 5 của dashboard.
