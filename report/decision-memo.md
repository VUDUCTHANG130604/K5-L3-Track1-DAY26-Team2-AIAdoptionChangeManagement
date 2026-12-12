# Memo quyết định · Rà hồ sơ Day26 bằng Codex

**Quyết định: Sửa.** Đây là đề xuất có điều kiện, chưa phải kết luận từ số đo: M1–M3 đều **Chưa đo**. Team2 chuẩn hóa bộ tiêu chí và thu baseline thủ công trước khi thử Codex cho W1 (rà thông tin nhóm) và W2 (rà sản phẩm nộp bài). Phân tích chi tiết ở [dashboard v2](dashboard-v2.md).

## 1. Triệu chứng và nguyên nhân gốc

Người rà hồ sơ Markdown của Team2 phải ghép các điều kiện chưa đạt từ nhiều tệp khi bàn giao W1 và W2 cho nhóm trưởng. Nhóm xử lý hai nguyên nhân:

- **A1 · Workflow.** Luồng rà không có bước ghi kết quả từng tiêu chí theo phiên bản. Codex chỉ đọc và kiểm kê, nên người rà phải ghép căn cứ bằng tay.
- **A2 · Tin cậy.** Không có lớp kiểm soát trước, trong và sau khi Codex tạo đầu ra. Vì vậy một kết quả “Đạt” không truy được căn cứ.

## 2. Bằng chứng, rồi framework

Ngày 12/12/2026, lượt rà đầu thấy:

- trường nhóm trưởng trống trong khi bảng đã ghi vai trò này, tức hai vị trí cho kết quả trái nhau (E1);
- mới có 0/2 tệp sản phẩm (E2);
- trên commit `27cbdb7`, 0/2 bảng trong CHECKPOINTS.md có cột trạng thái theo phiên bản (E3);
- lượt kiểm độc lập trên commit `61b21ee` thấy bảng kết quả ghi W2 4/4 Đạt, trong khi Khối A thiếu 2/6 cột của mẫu (E4).

Từ bằng chứng đó, nhóm chọn hai framework:

- **Mollick** cho A1. Kết quả là Codex chỉ làm phần Delegated (lập nháp trạng thái và vị trí căn cứ), còn người rà giữ phần Just Me (chốt trạng thái). Không bước nào là Automated.
- **Chuỗi kiểm soát tin cậy** cho A2. Kết quả là thêm tiêu chí W2.5 bám mẫu của đề, bắt buộc mở tệp gốc trước khi chốt và kiểm độc lập trong 2 ngày làm việc.

Nhóm không dùng Readiness Check và ADKAR, vì vùng Sẵn sàng và vùng Con người chưa có bằng chứng về một vấn đề cần xử lý.

## 3. Can thiệp chính

| Mã | Thay đổi | Owner | Điều kiện hoàn thành |
|---|---|---|---|
| A1 | Bàn giao bằng bảng kết quả theo phiên bản. Codex lập nháp, người rà chốt. | Người rà · Bùi Mạnh Linh | Mọi ca pilot có mã ca, phiên bản và vị trí căn cứ cho từng tiêu chí. |
| A2 | Bộ tiêu chí v2 có nguồn tham chiếu (thêm W2.5), đối chiếu tệp gốc, kiểm độc lập sau bàn giao. | Nhóm trưởng · Vũ Đức Thắng | Bộ tiêu chí v2 được duyệt trước ngày 30. Mọi ca trong mẫu được kiểm độc lập đúng hạn. |

## 4. Quyết định và căn cứ

Hiện chưa có giá trị M# nào để so với ngưỡng, vì vậy nhóm chọn **Sửa**. Các ngưỡng áp dụng cho từng workflow, mỗi kỳ 14 ngày, với ít nhất 5 ca hợp lệ cho mỗi chỉ số:

- **M1** (sản phẩm): tỷ lệ mục Codex đánh giá đúng và có căn cứ **≥90%**.
- **M2** (workflow): trung vị thời gian từ nhận yêu cầu đến bàn giao **≤80% baseline**.
- **M3** (workflow): tỷ lệ ca mở lại vì lỗi rà trong 2 ngày làm việc **≤10% và ≤ baseline**.

**Điều kiện đổi quyết định:**

- **Dừng ngay** cả W1 và W2 có dùng Codex nếu dữ liệu bị chuyển sai quyền, hồ sơ bị gửi tự động hoặc nhóm đã bàn giao một kết quả Đạt sai. Khi đó nhóm trưởng chặn nộp bản bị ảnh hưởng, nhóm chuyển sang rà thủ công và chỉ chạy thử lại khi đã sửa và kiểm lại lỗi.
- **Chuyển sang pilot** ở ngày 30 khi baseline đủ mẫu, baseline M2 dương ở cả hai workflow, quyền dữ liệu đã được xác nhận và đường lui thủ công đã thử thành công.
- **Tiếp tục** ở ngày 60/90 khi kiểm soát đạt và cả W1 lẫn W2 đạt cả ba ngưỡng. Chỉ xét mở rộng ở ngày 90, khi hai kỳ liên tiếp đều đạt và đã có người tiếp quản vận hành.
- **Khi chỉ số trái chiều,** chất lượng được ưu tiên. Nếu M2 đạt nhưng M1 hoặc M3 xấu, vẫn chọn Sửa.

## 5. Việc tiếp theo và owner

Ngày 0 là ngày nhóm trưởng duyệt kế hoạch.

| Việc | Người thực hiện | Hạn | Cách kiểm lại |
|---|---|---|---|
| Bổ sung MSSV thành viên 2. Mỗi người xác nhận mục INDIVIDUAL, nhóm trưởng xác nhận danh sách. **Đã xong ngày 12/12/2026.** | Bùi Mạnh Linh, Vũ Đức Thắng | 23:59 ngày 12/12/2026 (UTC+7) | W1.1–W1.4 đều Đạt ở lượt rà 2 (mục 6 của dashboard). |
| Duyệt kế hoạch, bộ tiêu chí v2 (có W2.5), quyền dữ liệu và người kiểm độc lập. | Vũ Đức Thắng | Ngày 0 | Biên bản duyệt có mã phiên bản checklist. |
| Thu baseline thủ công cho W1/W2, ít nhất 5 ca mỗi workflow. | Bùi Mạnh Linh | Ngày 1–14 | Đủ số ca, baseline M2 dương, đủ thời gian theo dõi M3. |
| Chạy Codex riêng trên bản ẩn danh của các ca baseline để chấm M1. | Bùi Mạnh Linh chạy, Vũ Đức Thắng chấm | Trước ngày 30 | Mỗi ca có trạng thái tham chiếu và kết quả đối chiếu. |
| Thử đường lui thủ công một lần cho mỗi workflow. | Bùi Mạnh Linh | Trước ngày 30 | Ca thử hoàn tất mà không dùng kết quả Codex. |
| Xét cổng ngày 30: chạy pilot hay tiếp tục Sửa. | Vũ Đức Thắng | Ngày 30 | Đối chiếu quy tắc ở mục 5 của dashboard. |

---

**Sử dụng AI.** Codex hỗ trợ đọc repo và soạn bản đầu. Bùi Mạnh Linh dùng một trợ lý AI (Claude Code) để sắp xếp lại dashboard và memo theo mẫu của đề: thêm cột Triệu chứng/Vùng cho Khối A, tách Owner khỏi Hành động nếu xấu ở Khối B, thêm bảng phân việc theo Mollick, tiêu chí W2.5 và memo theo 5 ý. Phần giữ nguyên: phạm vi, bằng chứng E1–E3, định nghĩa ca, ngưỡng M1–M3 và quy tắc quyết định. E4 lấy từ việc đối chiếu bản `61b21ee` với mẫu của đề. Bùi Mạnh Linh kiểm lại bằng cách so từng mã A#, E#, M# và từng ngưỡng giữa hai tệp, và tính lại các phép chia giả lập: 45/50 = 90%, 44/50 = 88%, 8/10 phút = 80%. Không có số đo nào do AI tạo ra.
