# Memo quyết định · Rà hồ sơ Day26 bằng Codex

**Sửa.** Team2 cần thống nhất bảng kiểm và đo baseline thủ công trước khi thử dùng Codex để rà thông tin nhóm (W1) và sản phẩm nộp bài (W2). M1–M3 đều **Chưa đo**.

Ngày 12/12/2026, lượt rà đầu ghi nhận trường nhóm trưởng còn trống (E1) và mới có 0/2 tệp sản phẩm (E2). Trên commit `27cbdb7`, cả hai bảng trong CHECKPOINTS.md đều thiếu cột ghi kết quả từng tiêu chí theo phiên bản (E3). Người rà phải ghép căn cứ từ nhiều tệp khi bàn giao (A1). [Xem căn cứ và giới hạn trong dashboard](dashboard-v2.md).

Theo **chuỗi kiểm soát tin cậy**, người rà kiểm quyền và ẩn danh đầu vào, đối chiếu nháp Codex với tệp gốc rồi giao bảng kết quả cho nhóm trưởng. Trong hai ngày làm việc đầu sau bàn giao, thành viên còn lại kiểm độc lập. Dùng bản đầu vào để chấm nháp AI và bản bàn giao để xác định lỗi lọt qua khâu rà.

**Dừng ngay** cả W1 và W2 có dùng Codex nếu dữ liệu bị chuyển sai quyền, hồ sơ bị gửi tự động hoặc nhóm đã bàn giao kết quả Đạt sai. Nhóm trưởng chặn nộp bản bị ảnh hưởng, chuyển sang rà thủ công và chỉ duyệt thử lại khi đã sửa, kiểm lại lỗi.

**Tiếp tục** pilot khi kiểm soát đạt và từng workflow đạt cả ba ngưỡng. Mỗi kỳ 14 ngày cần ít nhất 5 ca hợp lệ cho từng chỉ số ở mỗi workflow.

- **M1** yêu cầu tỷ lệ mục Codex đánh giá đúng, có căn cứ **≥90%** trên các ca giao Codex có bản tham chiếu.
- **M2** yêu cầu trung vị thời gian từ nhận yêu cầu đến lần bàn giao đầu tiên **≤80% baseline**.
- **M3** yêu cầu tỷ lệ ca mở lại vì lỗi rà trong hai ngày làm việc **≤10% và ≤ baseline**.

Nếu thiếu dữ liệu, kiểm soát chưa đạt hoặc chỉ số trượt ngưỡng, chọn **Sửa** và kiểm lại trong kỳ 14 ngày tiếp theo.

- **Ngày 30**, nhóm trưởng xét baseline của ca nhận từ ngày 1 đến hết ngày 14. Chỉ vào pilot khi đủ mẫu, baseline M2 dương ở cả hai workflow, quyền dữ liệu đã xác nhận và đã thử thành công cách rà thủ công khi AI lỗi.
- **Ngày 60**, nhóm trưởng xét kỳ gần nhất đã hết 14 ngày thu mẫu, kiểm cả thời gian theo dõi M3.
- **Ngày 90**, chỉ xem xét mở rộng khi hai kỳ gần nhất liên tiếp đều hợp lệ, đạt các ngưỡng và có người tiếp quản việc vận hành.

Codex hỗ trợ đọc repo, soạn bài và kiểm tra công thức, ngưỡng, liên kết. Bản sửa giữ dấu vết kiểm được trên repo, bổ sung cách chấm theo phiên bản và đối chiếu lại các ngưỡng với dashboard.
