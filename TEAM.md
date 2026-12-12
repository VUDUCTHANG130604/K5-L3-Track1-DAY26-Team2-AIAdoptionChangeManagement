# TEAM — Danh sách thành viên nhóm

**Trạng thái hồ sơ.** Team2 có hai thành viên. Danh sách và các mục đóng góp đã được từng người xác nhận ngày 12/12/2026.

- **Tên nhóm:** Team2
- **Nhóm trưởng:** Vũ Đức Thắng

## Thành viên

| STT | Họ và tên     | MSSV        | Vai trò                               | Phân công                                                                                                                                                                                              |
| --: | ------------- | ----------- | ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Vũ Đức Thắng  | 2A202603601 | Nhóm trưởng · Điều phối và quyết định | Chốt phạm vi W1/W2, duyệt memo và hồ sơ nộp. Trong pilot, đối chiếu độc lập khi thành viên 2 rà.                                                                                                       |
|   2 | Bùi Mạnh Linh | 2A202603539 | Phụ trách workflow, đo lường và QA    | Rà AS-IS/TO-BE, kiểm công thức và ngưỡng, đối chiếu dashboard với memo, sửa dashboard và memo theo mẫu của đề. Trong pilot, thực hiện lượt rà W1/W2 và đối chiếu độc lập khi nhóm trưởng trực tiếp rà. |

## INDIVIDUAL — Đóng góp của từng thành viên

Mỗi thành viên đã xác nhận phần việc đã thực hiện và điều đã học.

### Vũ Đức Thắng · 2A202603601

- **Công việc đã làm:** Điều phối nhóm hai người, xác nhận danh sách, điền TEAM.md và liên kết hai sản phẩm từ README. Soạn bản đầu của dashboard và memo, xác định W1/W2, bằng chứng E1–E3, chỉ số M1–M3 và quy tắc quyết định. Phần nhóm trưởng trong bản cập nhật phân biệt kết quả rà hồ sơ với điều kiện thử Codex, nêu rõ cách kiểm mẫu, trách nhiệm kiểm độc lập và các mốc 30–60–90 ngày.
- **Minh chứng:** Bản đầu ở commit `61b21ee`. Xem [phần nhóm trưởng](report/dashboard-v2.md#nhom-truong), [đối chiếu hai phiên bản](report/dashboard-v2.md#bang-chung), [quy tắc quyết định](report/dashboard-v2.md#quyet-dinh) và [memo](report/decision-memo.md).
- **Điều đã học:** Việc điền đủ 8/8 trường thành viên cho thấy hồ sơ đã đầy đủ hơn. Muốn kết luận Codex giúp nhóm làm nhanh và ít lỗi hơn, cần đo thời gian và tỷ lệ mở lại trên các ca tương đương. Khi thiếu dữ liệu, quyết định Sửa phải kèm người phụ trách và mốc xét lại.

### Bùi Mạnh Linh · 2A202603539

- **Công việc đã làm:**
  - **Rà AS-IS/TO-BE W1/W2.** Kiểm để hai luồng giữ cùng mốc nhận và mốc bàn giao, nhờ vậy M2 so được trước và sau. Gắn từng bước TO-BE với Just Me hoặc Delegated theo Mollick, chốt rằng Codex không bao giờ đánh Đạt và không bước nào là Automated.
  - **Kiểm công thức và ngưỡng M1–M3.** Bổ sung W2.5, nên mẫu số M1 đổi thành 4 mục cho mỗi ca W1 và 5 mục cho mỗi ca W2. Tính lại bảng giả lập (45/50 = 90% thì Tiếp tục, 44/50 = 88% thì Sửa). Thêm ca biên M2 đạt nhưng M3 xấu, và quy tắc ưu tiên chất lượng khi chỉ số trái chiều.
  - **Đối chiếu dashboard với memo, ghi lại thành E4.** Bản `61b21ee` ghi W2 đạt 4/4 mục theo checklist cũ. Phần đối chiếu dẫn tới việc bổ sung W2.5 để kiểm riêng nội dung theo rubric.
  - **Sửa dashboard và memo theo mẫu của đề.** Thêm chuỗi logic, bảng chọn framework kèm lý do, tách A1 (Workflow) và A2 (Tin cậy), tách cột Owner và Hành động nếu xấu ở Khối B, thêm gate ngày 0, bảng tự rà và lượt rà 2. Viết lại memo theo 5 ý, kèm bảng việc tiếp theo có owner, hạn và cách kiểm lại.
- **Minh chứng:** [Dashboard v2](report/dashboard-v2.md): mục 2.2 (E4), mục 2.3, Khối A, mục 3.1–3.2, Khối B, mục 5–7. [Memo quyết định](report/decision-memo.md): mục 1–5 và ghi chú sử dụng AI. Commit sửa bài của Bùi Mạnh Linh trên nhánh `main`.
- **Điều đã học:**
  - Kiểm bằng tình huống biên cho thấy chất lượng hoặc tỷ lệ làm lại có thể buộc chọn Sửa, kể cả khi thời gian xử lý đã đạt.
  - Một checklist ra kết quả “Đạt” chỉ đáng tin bằng bộ tiêu chí phía sau nó. Vì vậy tiêu chí phải bám nguồn gốc của đề và cần có lớp kiểm độc lập.
