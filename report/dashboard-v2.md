# Dashboard Hành Động v2 · Rà hồ sơ Day26 bằng Codex

> **Quyết định đề xuất ngày 12/12/2026 — Sửa.** Hai dòng thành viên đã đủ thông tin và cả hai liên kết nộp bài đều đúng. Chưa có ca vận hành đủ dữ liệu để tính M1–M3. Team2 cần đo quy trình thủ công trước khi quyết định thử Codex. Xem [memo quyết định](decision-memo.md).

<a id="nhom-truong"></a>

### Phần phụ trách của Vũ Đức Thắng

Theo [phân công của Team2](../TEAM.md), **Vũ Đức Thắng** là nhóm trưởng, chịu trách nhiệm chốt phạm vi, kiểm tra căn cứ và quyết định có triển khai. Bùi Mạnh Linh thực hiện lượt rà và tổng hợp số liệu. Khi Thắng trực tiếp rà, Linh kiểm độc lập.

| Việc nhóm trưởng cần quyết định | Căn cứ hiện có | Việc cần hoàn tất |
|---|---|---|
| Hồ sơ nào được chuyển sang bước nộp? | Tại `7f44fc3`, W1 có 8/8 trường đã điền. W2 có 2/2 tệp và 2/2 liên kết đúng. | Kiểm lại W1.1–W1.4, W2.1–W2.5 và [memo](decision-memo.md) trên cùng bản cuối. Xác nhận đúng nhánh, quyền xem và đường dẫn theo [hướng dẫn nộp](../SUBMISSION.md). |
| Có cho chạy thử Codex trong W1/W2? | M1–M3 **Chưa đo**. Những số đếm từ Git chỉ cho thấy tình trạng hồ sơ. | Duyệt quyền, checklist và người kiểm ở ngày 0. Xét mẫu thủ công và đường lui ở ngày 30. |
| Có duy trì hoặc mở rộng? | Chưa có kỳ thử hợp lệ. | Xét kết quả riêng cho W1 và W2 ở ngày 60. Ngày 90 chỉ xét mở rộng sau hai kỳ đạt liên tiếp và có người tiếp quản. |

**Hai quyết định độc lập.** “Sửa” ở đây áp dụng cho cách triển khai Codex. Nhóm trưởng có thể nộp bài Day26 khi hồ sơ đáp ứng yêu cầu của lớp mà không cần chờ kết quả thử nghiệm 90 ngày.

**Chuỗi logic của bài.** Mỗi dòng đọc từ trái sang phải. Chi tiết của từng ô nằm ở các mục bên dưới.

| Mã  | Triệu chứng                                                                    | Bằng chứng | Nguyên nhân gốc                                                 | Framework               | Can thiệp                                                    | Chỉ số | Quyết định                    |
| --- | ------------------------------------------------------------------------------ | ---------- | --------------------------------------------------------------- | ----------------------- | ------------------------------------------------------------ | ------ | ----------------------------- |
| A1 | Người rà phải ghép căn cứ từ nhiều tệp khi bàn giao W1/W2 | E1, E3 | Vị trí nguồn và phiên bản chưa được ghi đồng đều theo từng mục | Mollick | Codex lập nháp bảng kết quả, người rà chốt trạng thái | M2, M3 | Sửa, thu baseline trước pilot |
| A2 | Kết quả Đạt của W2 chưa cho biết đã kiểm đủ nội dung nào | E2, E4 | Checklist cũ thiếu bước đối chiếu nội dung với rubric | Chuỗi kiểm soát tin cậy | Bổ sung W2.5, kiểm nguồn và đối chiếu độc lập | M1, M3 | Sửa, chấm nháp trên cùng đầu vào |

## 1. Khóa phạm vi

| Phải xác định | Team2                                                                                                                                                   |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Product**   | Codex trong workspace của nhóm. Codex đọc Markdown, đối chiếu tiêu chí và đề xuất bản sửa. Codex không đẩy commit lên GitHub và không nộp bài trên LMS. |
| **User**      | Người phụ trách rà hồ sơ Markdown của Team2. Nhóm trưởng nhận kết quả rà, xác nhận thông tin nhóm và quyết định có nộp hay chưa.                        |
| **Workflow**  | W1 · Rà thông tin nhóm. W2 · Rà sản phẩm và liên kết nộp bài.                                                                                           |
| **Symptom**   | Khi bàn giao, người rà phải ghép các điều kiện chưa đạt từ nhiều tệp riêng lẻ.                                                                          |

**Ranh giới quyết định.** Người rà có quyền ghi Chưa đạt hoặc Chờ xác nhận. Nhóm trưởng xử lý ngoại lệ và chốt bản nộp. Nếu còn một mục bắt buộc chưa đủ căn cứ, Thắng giữ bản đó lại, chỉ định người sửa và yêu cầu kiểm lại trước hạn.

| Mã và workflow                       | Bắt đầu và đầu vào                                                             | Các bước hiện tại quan sát được                                                                                                              | Đầu ra và điểm kết thúc                                                                                          | Ngoài phạm vi                                                                                        |
| ------------------------------------ | ------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| W1 · Rà thông tin nhóm               | Người rà nhận yêu cầu kiểm danh sách, kèm bản `TEAM.md` và tiêu chí nộp.       | Codex đọc bảng thành viên, đối chiếu trường nhóm trưởng, mục INDIVIDUAL và thay đổi cục bộ. Người rà hỏi lại nhóm những thông tin còn thiếu. | Ca kết thúc khi người rà chuyển trạng thái Đạt hoặc Chưa đạt, kèm danh sách mục cần nhóm trưởng xác nhận.        | Lấy thông tin từ tài khoản cá nhân, đoán danh sách thành viên hoặc ghi thay đóng góp của người khác. |
| W2 · Rà sản phẩm và liên kết nộp bài | Người rà nhận yêu cầu kiểm bản nộp, kèm danh mục tệp, README và hướng dẫn nộp. | Codex kiểm kê tệp, so với hai đường dẫn bắt buộc và đọc README. Khi đủ tệp, người rà đối chiếu chỉ số và quyết định giữa dashboard với memo. | Ca kết thúc khi người rà chuyển trạng thái Đạt hoặc Chưa đạt, kèm đường dẫn và nội dung cần sửa cho nhóm trưởng. | Đẩy thay đổi lên GitHub, gửi bài trên LMS hoặc kiểm chứng dữ liệu pilot nằm ngoài repo.              |

**Triệu chứng quan sát được.** Khi bàn giao ngày 12/12/2026 (UTC+7), người rà phải ghép căn cứ từ nhiều nơi. Ví dụ, để xác minh W1.3 tại `61b21ee`, phải so dòng thành viên thứ hai với hướng dẫn nộp. Để xác minh W2.4, phải so bảng chỉ số với các ngưỡng trong memo. Đây là một hồ sơ. Thời gian tra lại và số lỗi lọt qua khâu rà **Chưa đo**.

**Đơn vị quan sát.** Một ca là một lượt rà một checklist (W1 hoặc W2) cho một đợt bàn giao. Mỗi ca ghi phiên bản đầu vào và phiên bản bàn giao, gồm commit và trạng thái thay đổi cục bộ nếu có. Các lượt kiểm lại trước lần bàn giao đầu tiên được tính vào thời gian ca ban đầu (M2). Nếu phát hiện lỗi rà sau bàn giao, mở lại cùng mã ca và theo dõi bằng M3. Chỉ tạo ca mới khi có yêu cầu bàn giao mới trên phiên bản mới. Không tính bản chạy thử kỹ thuật, yêu cầu trùng và ca ngoài phạm vi. Ca thiếu dữ liệu hoặc phải chuyển người vẫn giữ trong mẫu, với lý do ghi riêng. Mỗi ca có một mã nội bộ, và dữ liệu đo dùng mã này thay cho thông tin cá nhân.

Tiêu chí gốc xem ở [hướng dẫn nộp bài](../SUBMISSION.md) và [rubric](../RUBRIC.md).

## 2. Chẩn đoán

### 2.1 Quét năm vùng

| Vùng      | Trạng thái      | Tín hiệu ở lượt rà ngày 12/12/2026                                                                                                                        | Điều còn phải kiểm                                                                                                    | Chọn xử lý?                                                                                                        |
| --------- | --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Sẵn sàng | Có tín hiệu | TEAM đã ghi hai thành viên và phân công. | Thắng kiểm quyền sử dụng dữ liệu, nguồn ca và người kiểm độc lập. | Chưa chọn làm nguyên nhân. Xác nhận trước khi đo, kiểm lại ngày 30. |
| Workflow  | Có tín hiệu     | Lượt rà dùng danh mục tệp, nội dung TEAM và hướng dẫn nộp để ra hai kết quả riêng. Phiên bản ban đầu chưa có bảng gắn từng tiêu chí với trạng thái W1/W2. | Đo thời gian tập hợp kết quả và số ca phải mở lại vì bỏ sót.                                                          | **Có, A1**                                                                                                         |
| Con người | Chưa đủ dữ liệu | Nhóm yêu cầu kiểm lại sau mỗi bước và sửa khi phát hiện lỗi.                                                                                              | Chưa quan sát nhiều lượt bàn giao, chưa biết người rà có áp dụng checklist đều hay không.                             | Không. Chưa có bằng chứng người dùng không muốn hoặc không biết cách dùng.                                         |
| Tin cậy | Có tín hiệu | Nhãn vai trò trong mẫu chưa xác nhận danh tính (E1). Bốn mục W2 cũ chưa kiểm riêng độ bao phủ rubric (E4). | Chưa biết tần suất Codex bỏ sót lỗi hoặc diễn giải sai bằng chứng. | **Có, A2** |
| Đo lường  | Chưa đủ dữ liệu | Có thể đếm tệp và trạng thái từng mục ngay trên repo.                                                                                                     | Chưa có nhật ký ca ghi thời điểm nhận, thời điểm bàn giao và kết quả đối chiếu độc lập.                               | Không chọn làm nguyên nhân. Khối B bổ sung trường đo còn thiếu.                                                    |

<a id="bang-chung"></a>

### 2.2 Bằng chứng

**Căn cứ để nhóm trưởng đối chiếu trên một hồ sơ Team2 ngày 12/12/2026 (UTC+7).** Có thể kiểm lại bằng `git show <commit>:<đường-dẫn>`. Bản `27cbdb7` là mẫu đề, hai bản sau là bài làm của nhóm.

| Bằng chứng | `61b21ee` | `7f44fc3` | Cách đếm và giới hạn |
|---|---:|---:|---|
| E1 · W1.3, trường đã điền | 6/8 (75%) | 8/8 (100%) | Đếm họ tên, MSSV, vai trò và phân công của hai dòng trong TEAM. Không tính ô trống hoặc “Chờ bổ sung”. |
| E1 · W1.3, dòng đủ bốn trường | 1/2 | 2/2 | Dòng 2 đã bổ sung họ tên và MSSV. Trường có nội dung vẫn cần chủ thể xác nhận. |
| E2 · W2.1, tệp sản phẩm | 2/2 | 2/2 | Kiểm tra hai đường dẫn trong `report/` có nội dung theo SUBMISSION. |
| E2 · W2.2, liên kết | 2/2 | 2/2 | Mở hai đích từ README gốc ở cùng commit. Phép kiểm này chưa đánh giá chất lượng nội dung. |

- **E1 · Phân biệt vai trò với danh tính.** Ở `27cbdb7`, dòng 1 có sẵn nhãn “Nhóm trưởng” nhưng tên còn là ô mẫu. Thắng kiểm tên ở đầu tệp, dòng vai trò và xác nhận danh sách trước khi duyệt W1.1–W1.2.
- **E2 · Phân biệt tình trạng tệp với hiệu quả rà.** Repo đề có 0/2 sản phẩm vì nhóm chưa soạn bài. Cả hai bản nhóm đều có đủ tệp. Không dùng chênh lệch này để tính mức cải thiện do Codex.
- **E3 · Truy lại căn cứ.** Tại `27cbdb7`, 0/2 bảng trong [CHECKPOINTS](../CHECKPOINTS.md) ghi trạng thái từng mục kèm phiên bản. Tại `61b21ee`, bảng cuối dashboard đã ghi tám kết quả và mô tả chung bản làm việc. W1.3 chỉ rõ dòng 2 của TEAM, còn W2.4 chỉ nói các ngưỡng khớp. Người nhận phải tìm lại các dòng tương ứng trong dashboard và memo. A1 xử lý sự thiếu nhất quán này. Chưa biết nhóm có sổ ghi khác bên ngoài repo hay không.
- **E4 · Phạm vi kiểm W2.** Bùi Mạnh Linh ghi nhận bản `61b21ee` đạt 4/4 mục W2 theo checklist lúc đó. Bản này đã mô tả kiểm soát trước, trong và sau khi dùng AI. Điểm còn thiếu là một mục kiểm trực tiếp nội dung theo [rubric](../RUBRIC.md). [Hướng dẫn dashboard](../docs/05-do-luong-va-dashboard.md) nêu các nội dung cần có, không ấn định số cột.
- **Thử lại W2.5 trên bản sao.** Bỏ bảng năm vùng ở mục 2 của bản `61b21ee`, giữ nguyên các tệp khác. Số hàng chẩn đoán giảm từ 5/5 xuống 0/5. Bốn phép kiểm kỹ thuật về tệp, liên kết, mã phạm vi và nhãn ngưỡng vẫn đạt 4/4. Khi đối chiếu C1 của rubric, W2.5 phải báo Chưa đạt. Đây là lỗi chủ động tạo trên bản sao để kiểm checklist, chưa có bằng chứng về một lần bàn giao chính thức Đạt sai.
- **Cách giải thích khác cần loại trừ.** Hồ sơ đang soạn có thể thiếu dữ liệu dù cách rà đã tốt. Vì vậy ghi riêng ba loại: lỗi bỏ sót, nội dung thực sự còn thiếu và thời gian chờ xác nhận. Chỉ so các ca cùng workflow và có tình trạng đầu vào tương đương. Nếu thời gian chờ chiếm phần lớn chênh lệch, kiểm lại khâu xác nhận trước khi quy thay đổi cho cách dùng Codex.

### 2.3 Chọn framework và lý do

Framework được chọn theo vùng có vấn đề. Nhóm không dùng đủ ba framework trong hộp công cụ.

| Công cụ                        | Vùng          | Dùng?  | Vì sao                                                                                                                                                  | Thay đổi tạo ra trong thiết kế                                                                                                                                                                       |
| ------------------------------ | ------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Mollick** (nhìn công việc)   | Workflow · A1 | **Có** | Người rà phải tìm lại căn cứ. Codex có thể đề xuất vị trí nguồn, còn người duyệt phải kiểm tra nội dung và thẩm quyền. | Gắn từng bước với Just Me hoặc Delegated (mục 3.2). Codex chỉ lập nháp theo tiêu chí cố định, người rà luôn chốt trạng thái. Không bước nào là Automated vì một kết quả Đạt sai dẫn tới nộp sai bản. |
| **Chuỗi kiểm soát tin cậy** | Tin cậy · A2 | **Có** | E4 cho thấy ngay cả khi hai tài liệu khớp nhau, một nội dung bắt buộc vẫn có thể bị bỏ sót. | Thắng duyệt W2.5 trước khi đo. Người rà kiểm tệp gốc và chỉ rõ căn cứ. Thành viên còn lại đối chiếu độc lập trong 2 ngày làm việc. |
| Readiness Check (nhìn tổ chức) | Sẵn sàng      | Không  | Tín hiệu ở vùng Sẵn sàng là hồ sơ còn thiếu dữ liệu lúc soạn, tức đầu vào của W1, chứ không phải tổ chức thiếu điều kiện nền.                           | Không dùng. Điều kiện nền (quyền dữ liệu, người kiểm độc lập, đường lui) đã nằm trong cổng ngày 30.                                                                                                  |
| ADKAR (nhìn con người)         | Con người     | Không  | Vùng Con người chưa đủ dữ liệu. Không có bằng chứng người rà không muốn dùng hoặc không biết dùng.                                                      | Chỉ dùng nếu M2/M3 xấu và quan sát cho thấy người rà bỏ qua bảng kết quả. Khi đó chấm ADKAR theo thứ tự từ Awareness.                                                                                |

### Khối A · Chẩn đoán và can thiệp

| Mã · Triệu chứng                                                                                 | Vùng     | Bằng chứng                                                                                              | Nguyên nhân gốc                                                                                                                                                                            | Framework                                                             | Can thiệp · owner                                                                                                                                                              | Chỉ số B       |
| ------------------------------------------------------------------------------------------------ | -------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------- |
| **A1** · W1, W2 · Người rà phải ghép căn cứ khi bàn giao | Workflow | E1, E3. W1.3 có vị trí cụ thể, W2.4 cần tìm lại ngưỡng trong hai tệp. | Cách ghi vị trí và phiên bản chưa đồng nhất. Tác động đến thời gian còn là giả thuyết. | Mollick, tách lập nháp khỏi duyệt | **Bùi Mạnh Linh** bàn giao bảng theo phiên bản. Codex lập nháp, người rà mở nguồn và chốt từng mục. | M2 (chính), M3 |
| **A2** · W2 · Nhãn Đạt chưa cho biết đã kiểm đủ nội dung nào | Tin cậy | E2, E4. Việc đủ tệp và khớp ngưỡng chưa phát hiện thiếu phần chẩn đoán trong bản thử. | Checklist cũ chưa buộc đối chiếu riêng với yêu cầu nội dung. | Chuỗi kiểm soát tin cậy | **Vũ Đức Thắng** duyệt W2.5, yêu cầu căn cứ và tổ chức kiểm độc lập cho cả W1 và W2. | M1 (chính), M3 |

## 3. Thiết kế can thiệp

### 3.1 Nguyên nhân, can thiệp và dấu hiệu hoàn thành

| Nguyên nhân                                                 | Can thiệp · owner                                                                                                                                                                                                                    | Dấu hiệu hoàn thành                                                                                      |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------- |
| A1 · Vị trí căn cứ chưa được ghi đồng đều | Mỗi đợt bàn giao dùng một bảng kết quả. Mỗi dòng ghi mã ca, phiên bản, workflow, tiêu chí, vị trí căn cứ, trạng thái và người xử lý. Codex lập nháp, người rà chốt. · **Người rà (Bùi Mạnh Linh)**                                       | Mọi ca trong kỳ pilot được bàn giao bằng bảng có đủ mã ca, phiên bản và vị trí căn cứ cho từng tiêu chí. |
| A2 · Chưa đối chiếu đủ nội dung rubric                   | Bộ tiêu chí W1/W2 có nguồn tham chiếu (SUBMISSION, RUBRIC, mẫu Khối A/B), có thêm W2.5. Người rà mở tệp gốc cho mọi tiêu chí trước khi chốt. Thành viên còn lại kiểm độc lập trong 2 ngày làm việc. · **Nhóm trưởng (Vũ Đức Thắng)** | Bộ tiêu chí v2 được duyệt trước ngày 30. Mọi ca trong mẫu có kết quả đối chiếu độc lập đúng hạn.         |

**Quy tắc trạng thái.** Mỗi tiêu chí nhận một trong ba trạng thái: **Đạt**, **Chưa đạt** hoặc **Chờ xác nhận**. Checklist chỉ được đánh Đạt khi mọi tiêu chí đều Đạt. Nếu còn mục Chưa đạt hoặc Chờ xác nhận, checklist được bàn giao với trạng thái chung Chưa đạt và giữ nguyên lý do của từng dòng.

| Checklist  | Tiêu chí cố định trước mỗi kỳ đo                                                                                                                                                                                                                                                                                                                       |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| W1 (4 mục) | W1.1 Danh sách đầy đủ đã được nhóm trưởng xác nhận. W1.2 Trường nhóm trưởng khớp vai trò trong bảng. W1.3 Mỗi người có họ tên, MSSV, vai trò và phân công. W1.4 Mỗi người có mục INDIVIDUAL ghi việc đã làm, minh chứng và điều đã học.                                                                                                                |
| W2 (5 mục) | W2.1 Dashboard và memo ở đúng đường dẫn và mở được. W2.2 README mở đúng cả hai tệp. W2.3 Phạm vi và mã chỉ số khớp giữa hai tài liệu. W2.4 Ngưỡng, trạng thái đo và quyết định nhất quán. **W2.5** Đối chiếu nội dung theo P1–P2 (phạm vi), C1–C3 (chẩn đoán), T1–T3 (can thiệp), D1–D3 (đo lường) và M1–M2 của rubric memo. Mỗi nhóm yêu cầu có vị trí căn cứ và người kiểm. |

**Cách chấm khi thiếu dữ liệu.** Mục có bằng chứng vi phạm ghi Chưa đạt. Mục còn thiếu thông tin để kết luận ghi Chờ xác nhận. Ví dụ, khi thiếu memo thì W2.1 Chưa đạt. Các liên kết của W2.2 được kiểm riêng, còn W2.3–W2.5 giữ Chờ xác nhận đến khi có đủ hai tệp. Nếu ca đã giao Codex, mọi mục của checklist đó vẫn thuộc mẫu chấm M1.

### 3.2 Phân chia việc người–AI theo Mollick

| Bước trong TO-BE                                                          | Loại          | Ai làm                    | Ai duyệt hoặc nhận            |
| ------------------------------------------------------------------------- | ------------- | ------------------------- | ----------------------------- |
| 1 · Xác định phiên bản, kiểm quyền đọc và ẩn danh đầu vào                 | Just Me       | Người rà                  | Người rà                      |
| 2 · Đọc tệp, lập nháp trạng thái từng tiêu chí kèm vị trí căn cứ          | **Delegated** | Codex                     | Người rà kiểm ở bước 3        |
| 3 · Mở tệp gốc cho mọi tiêu chí, tìm cả mục Codex bỏ sót, chốt trạng thái | Just Me       | Người rà                  | —                             |
| 4 · Bàn giao bảng kết quả. Xác nhận thông tin nhóm, quyết định có nộp     | Just Me       | Người rà → nhóm trưởng    | Nhóm trưởng                   |
| 5 · Kiểm độc lập trong 2 ngày làm việc sau bàn giao                       | Just Me       | Thành viên không rà ca đó | Nhóm trưởng xác nhận đóng lỗi |

**Ranh giới trách nhiệm.** Codex không bao giờ chốt trạng thái Đạt. Mọi kết quả Codex trả về là nháp cho tới khi người rà mở căn cứ trên tệp gốc. Không bước nào được xếp **Automated**. Bước rủi ro thấp nhất là kiểm kê tệp (W2.1), nhưng nó vẫn quyết định bản nào được nộp, và lỗi chỉ lộ ra sau hạn nộp. Việc đẩy commit lên GitHub và nộp LMS nằm ngoài phạm vi của Codex.

### 3.3 AS-IS và TO-BE

| Workflow                     | AS-IS · lượt rà ngày 12/12/2026                                                                                             | TO-BE · pilot, giữ nguyên mốc nhận và mốc bàn giao                                                                                                                                                                           |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| W1 · Rà thông tin nhóm       | Nhận yêu cầu → Codex đọc TEAM và đối chiếu quy định → người rà ghi các trường thiếu để hỏi nhóm → ghép kết quả để bàn giao. | Người rà xác định phiên bản và ẩn danh đầu vào → Codex lập nháp W1 theo 4 mục kèm vị trí căn cứ → người rà đối chiếu với bản gốc và chốt → bàn giao bảng kết quả cho nhóm trưởng → kiểm độc lập trong 2 ngày làm việc.       |
| W2 · Rà sản phẩm và liên kết | Nhận yêu cầu → Codex kiểm kê tệp và đọc hướng dẫn → ghi nhận thiếu tệp → ghép kết quả để bàn giao.                          | Người rà xác định phiên bản và đường dẫn → Codex lập nháp W2 theo 5 mục → người rà mở từng liên kết, so phạm vi, chỉ số, quyết định và đối chiếu mẫu (W2.5) → bàn giao cho nhóm trưởng → kiểm độc lập trong 2 ngày làm việc. |

### 3.4 Owner và cơ chế handoff

| Khi nào bàn giao                                                                 | Ai chuyển, ai nhận, bàn giao gì                                                                                     | Hạn phản hồi và đường lui                                                                                                                                                            |
| -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| W1 có mục thiếu hoặc dữ liệu mâu thuẫn                                           | Người rà → nhóm trưởng. Gửi mã mục, vị trí tệp và điều cần xác nhận qua kênh nội bộ.                                | Nhóm trưởng phản hồi trong một ngày làm việc hoặc trước mốc nộp nội bộ, tùy mốc nào đến trước. Quá hạn thì giữ Chờ xác nhận và báo checklist Chưa đạt.                               |
| W2 có tệp hoặc link lỗi, dashboard và memo không khớp, hoặc thiếu nội dung theo rubric | Người rà → người phụ trách tài liệu, đồng thời báo nhóm trưởng. Gửi đường dẫn, phiên bản, mục lỗi và cách kiểm lại. | Người phụ trách sửa trong một ngày làm việc hoặc trước mốc nộp nội bộ, tùy mốc nào đến trước. Người rà kiểm lại. Quá hạn thì báo nhóm trưởng trạng thái Chưa đạt kèm các mục còn mở. |
| Codex không dùng được, thiếu căn cứ hoặc trả sai                                 | Người rà giữ quyền xử lý, báo nhóm trưởng nếu lỗi ảnh hưởng quyết định. Ghi loại lỗi và mục bị ảnh hưởng.           | Ngay trong lượt rà, chuyển sang checklist thủ công dựa trên tệp gốc và hướng dẫn nộp. Bỏ kết quả sai, ghi nhận lỗi và rà tiếp bằng tay.                                              |

### 3.5 Kiểm soát trust

| Lớp kiểm soát         | Người chịu trách nhiệm và hành động                                                                                                                                                                                                                                                    | Dấu vết để kiểm lại                                                                                                       |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Trước khi Codex xử lý | Người rà kiểm quyền đọc, phiên bản repo và phiên bản checklist. Bộ tiêu chí phải là bản đã được nhóm trưởng duyệt, có nguồn tham chiếu. W1 chỉ chuyển phần đã ẩn danh cần cho việc kiểm, ví dụ dùng mã thay cho thông tin thành viên. Nếu chưa có dữ liệu được phép dùng, rà thủ công. | Mã phiên bản, phiên bản checklist, kết quả kiểm quyền và xác nhận ẩn danh.                                                |
| Khi Codex trả kết quả | Người rà mở từng căn cứ, tìm cả mục bị bỏ sót, chuyển sang Chờ xác nhận khi căn cứ chưa đủ. Chỉ chốt Đạt sau khi đã kiểm mọi mục của workflow.                                                                                                                                         | Kết quả gốc lưu ở nơi được phép, trạng thái do người duyệt xác nhận, các lỗi đã chặn. Repo công khai chỉ giữ số tổng hợp. |
| Sau khi bàn giao      | Trong 2 ngày làm việc đầu, người kiểm tự ghi đáp án theo phiên bản gốc trước khi xem nháp Codex và kết quả của người rà. Nếu có bất đồng, hai người mở lại nguồn, ghi lý do và giữ Chờ xác nhận khi chưa đủ căn cứ. Người rà báo ngay lỗi có thể làm đổi quyết định, đính chính trong ngày làm việc và chuyển sang rà thủ công nếu gặp điều kiện Dừng. Nhóm trưởng xác nhận khi lỗi đã được xử lý.                             | Nhật ký ẩn danh gồm mã lỗi, giờ báo, cách xử lý, người phụ trách, kết quả kiểm lại và thời điểm đóng.                     |

### 3.6 Lộ trình 30–60–90 ngày

Ngày 0 là ngày nhóm trưởng duyệt kế hoạch và phân công người đo. Các mốc dưới đây là lộ trình đề xuất, không phải hạn nộp lab.

| Mốc     | Việc phải xong và người phụ trách                                                                                                                                                              | Dữ liệu kiểm và điều kiện qua mốc                                                                                                                                                                           | Nếu chưa qua                                                                                                                 |
| ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Ngày 30 | **Vũ Đức Thắng** kiểm lại các điều kiện đã duyệt ngày 0, xác minh kết quả đối chiếu và chốt M3. **Bùi Mạnh Linh** ghi ca nhận ngày 1–14, chạy Codex riêng sau khi rà tay và thử đường lui cho từng workflow. | Mỗi workflow đủ mẫu M1–M3, M2 gốc dương, có quyền dữ liệu, đủ thời gian theo dõi và hoàn tất được một ca thử khi Codex không dùng được. | Giữ rà thủ công. Bổ sung phần thiếu và xét lại sau 14 ngày. |
| Ngày 60 | **Bùi Mạnh Linh** chạy pilot giới hạn trong W1/W2, ghi đầu ra Codex thô và thời gian xử lý. **Vũ Đức Thắng** kiểm độc lập các phát hiện bị bỏ sót.                                                 | Kỳ gần nhất đã đủ 14 ngày, đủ mẫu và đủ thời gian theo dõi. M1–M3 đạt ngưỡng Tiếp tục, chưa chạm điều kiện Dừng.                                                                                            | Áp dụng Sửa hoặc Dừng theo mục 5. Với Sửa, xét lại sau 14 ngày. Với Dừng, chỉ xét lại sau khi đã khắc phục và được xác nhận. |
| Ngày 90 | **Vũ Đức Thắng** xem kết quả, khả năng duy trì và trách nhiệm vận hành.                                                                                                                        | Hai kỳ đo liên tiếp đều hợp lệ và đạt M1–M3 ở cả W1 và W2. Đã qua kiểm soát dữ liệu, đã bàn giao checklist, nhật ký và người vận hành. Khi đủ, tiếp tục theo quy mô đã duyệt và cân nhắc phạm vi tiếp theo. | Giữ phạm vi giới hạn để sửa, hoặc quay lại rà thủ công nếu có điều kiện Dừng.                                                |

## 4. Khối B · Đo lường

**Kỳ đo và mẫu.** Một kỳ đo dài 14 ngày. Kỳ baseline đầu tiên gồm các ca nhận từ ngày 1 đến hết ngày 14. Kỳ pilot bắt đầu sau khi qua mốc ngày 30. Mỗi kỳ lấy tất cả ca hợp lệ nhận liên tiếp. M2 và M3 cần ít nhất 5 ca W1 và 5 ca W2 mỗi kỳ. M1 cần ít nhất 5 ca đã giao Codex có kết quả tham chiếu cho mỗi workflow. Quyền dùng đầu vào được xác định trước khi giao Codex. Ca đã giao Codex vẫn nằm trong mẫu M1 kể cả khi Codex không trả lời. Ca phải rà thủ công từ đầu vì giới hạn dữ liệu vẫn nằm trong mẫu M2 và M3. Khi thiếu mẫu, ghi số ca, giữ quyết định Sửa và chỉ mở kỳ 14 ngày mới ở cùng giai đoạn khi có nguồn ca. E1–E4 là các quan sát và kiểm thử kỹ thuật và nằm ngoài baseline.

**Nguồn ca.** Day26 hiện chỉ có một hồ sơ với hai lượt kiểm kỹ thuật. Trước ngày 1, Thắng xác nhận có đợt bàn giao mới nào thuộc phạm vi W1/W2. Nếu không có đủ ca thực tế, giữ **Sửa** và hoãn pilot. Chỉ xem xét các bài Markdown tiếp theo của Team2 sau khi duyệt lại phạm vi, quyền và tính tương đương của checklist. Không tính việc chạy lại cùng bản để đủ số lượng.

**Thiết kế so sánh.** Lượt rà ban đầu đã dùng Codex, nên nhóm phải thu baseline thủ công mới. Cả hai kỳ dùng cùng bảng kiểm và quy tắc bàn giao. Ở baseline, người rà hoàn tất và bàn giao trước, sau đó mới chạy Codex riêng để chấm M1. Ở pilot, người rà nhận nháp Codex ngay trong lúc làm. So sánh M2 và M3 cho biết thay đổi khi thêm bước hỗ trợ AI vào một quy trình đã chuẩn hóa. Muốn biết tác động riêng của bảng kiểm thì cần một phép so sánh khác.

**Chốt phiên bản.** Người kiểm độc lập dùng phiên bản đầu vào của Codex để chấm M1 và phiên bản bàn giao để chấm M3. Nếu tệp được bổ sung giữa hai thời điểm, giữ cả hai trạng thái. Ví dụ, Codex báo đúng việc thiếu memo ở đầu vào thì vẫn được tính đúng, dù người viết đã thêm memo trước khi bàn giao.

| Mã · Chỉ số · Cấp                                         | Công thức và đơn vị                                                                                                                                                                                   | Baseline                                                                                                                                                                                                | Target                                   | Nguồn dữ liệu và tần suất                                                                                                                                             | Owner                      | Hành động nếu xấu                                                                                                                                | Nối A  |
| --------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------ |
| **M1** · Tỷ lệ mục Codex đánh giá đúng · **Sản phẩm**     | 100 × số mục có trạng thái đúng và căn cứ dùng được / tổng số mục cố định trên các ca giao Codex. Mỗi ca W1 có 4 mục, mỗi ca W2 có 5 mục. Mục thiếu, sai hoặc thiếu căn cứ tính 0 ở tử số. Đơn vị: %. | **Chưa đo.** Trước ngày 30, Bùi Mạnh Linh chạy Codex riêng trên bản ẩn danh của các ca baseline, sau khi đã rà thủ công xong. Vũ Đức Thắng chấm đầu ra gốc. Thời gian của bản chạy riêng không tính vào M2. | **≥90%** cho từng workflow               | Bảng kết quả ca: mã ca, workflow, mã mục, trạng thái Codex thô, vị trí căn cứ, trạng thái tham chiếu, kết quả đối chiếu. Ghi theo ca, soát mỗi tuần, tổng hợp mỗi kỳ. | Phụ trách QA · Bùi Mạnh Linh   | Dưới 90%: sửa mẫu checklist hoặc cách cung cấp căn cứ cho Codex, rà thủ công các mục bị ảnh hưởng, đo lại ở kỳ sau.                              | A2     |
| **M2** · Trung vị thời gian rà và bàn giao · **Workflow** | Trung vị số phút từ lúc nhận yêu cầu đến lúc bàn giao kết quả checklist đã được người rà duyệt. Tính cả thời gian tra lại, sửa và chờ phát sinh trước bàn giao. Đơn vị: phút.                         | **Chưa đo.** Bùi Mạnh Linh đo trên các ca rà thủ công của kỳ baseline, tổng hợp để xét mốc ngày 30. Baseline phải dương.                                                                                    | **≤80% baseline** của cùng workflow      | Nhật ký ca: mã ca, workflow, thời điểm nhận và bàn giao, tình trạng đầu vào, phút chờ xác nhận, ca chưa bàn giao. Ghi ở từng mốc, tổng hợp mỗi kỳ.                    | Người rà · Bùi Mạnh Linh       | Cao hơn 80% baseline: tìm bước tốn thời gian, bỏ phần nhập lặp hoặc sửa tuyến xác nhận, giữ nguyên bước xác minh, đo lại.                        | A1     |
| **M3** · Tỷ lệ ca mở lại vì lỗi rà · **Workflow**         | 100 × số ca đã bàn giao bị mở lại ít nhất một lần trong 2 ngày làm việc vì checklist bỏ sót hoặc đánh giá sai / tổng số ca đã bàn giao và đủ thời gian theo dõi. Đơn vị: %.                           | **Chưa đo.** Bùi Mạnh Linh ghi số ca mở lại trong mẫu rà thủ công. Vũ Đức Thắng rà nguyên nhân trước ngày 30.                                                                                               | **≤10% và ≤ baseline** của cùng workflow | Nhật ký lỗi: mã ca, workflow, thời điểm bàn giao và mở lại, lý do, kết quả xác nhận, dấu hiệu đủ 2 ngày theo dõi. Ghi theo ca, tổng hợp sau thời gian theo dõi.       | Nhóm trưởng · Vũ Đức Thắng | Vượt một trong hai ngưỡng: chặn nộp các bản bị ảnh hưởng, mở lại mục lỗi, sửa checklist hoặc cách kiểm bằng chứng, thử lại trên bản tương đương. | A1, A2 |

**Quy tắc đếm.** M2 ghi riêng các ca còn mở khi kỳ đo kết thúc. Kỳ chỉ được chốt khi mọi ca trong kỳ đã bàn giao và đủ 2 ngày làm việc theo dõi M3. Nếu đến mốc quyết định mà vẫn còn ca chưa đủ dữ liệu, kỳ đó chưa đủ điều kiện Tiếp tục. Ca mở lại để bổ sung thông tin mới sau khi đã ghi Chờ xác nhận không tính vào tử số M3. Mẫu số bằng 0, thiếu bản tham chiếu hoặc thiếu thời điểm đo thì ghi **Chưa đủ dữ liệu**, không ghi 0%. Kết quả công bố chỉ gồm số tổng hợp, kỳ đo và số ca.

### Bảng xét điều kiện của nhóm trưởng

| Chỉ số | W1 | W2 | Vũ Đức Thắng kiểm gì trước khi ký kết quả kỳ? |
|---|---|---|---|
| M1 · Độ đúng của nháp | Chưa đo | Chưa đo | Có ít nhất 5 ca giao Codex mỗi workflow, đối chiếu đủ 4 mục/ca W1 và 5 mục/ca W2. AI không trả lời tính sai cả ca. Thiếu đáp án độc lập thì chưa chốt. |
| M2 · Thời gian bàn giao | Chưa đo | Chưa đo | Mỗi ca có giờ nhận và giờ bàn giao đầu tiên, tính cả chờ. Đối chiếu trung vị từng workflow với kỳ gốc tương đương. Không dùng giờ commit thay giờ xử lý. |
| M3 · Mở lại do lỗi rà | Chưa đo | Chưa đo | Chỉ xác nhận sau 2 ngày làm việc kể từ bàn giao của từng ca, kể cả ca nhận ngày 14. Kiểm lý do mở lại, mỗi mã ca chỉ tính một lần. |

**Cách đọc ngưỡng.** M1 ≥90% giới hạn số mục sai ở mức tối đa 1/10. M2 ≤80% baseline yêu cầu giảm ít nhất 20% thời gian. M3 ≤10% và ≤ baseline giữ tỷ lệ làm lại không tăng. Với 5 ca, 1 ca mở lại đã bằng 20%. Đây là ngưỡng đề xuất cho thử nghiệm giới hạn. Nhóm trưởng chốt ngưỡng trước khi xem kết quả pilot.

<a id="quyet-dinh"></a>

## 5. Quy tắc quyết định

Đọc quy tắc theo thứ tự ưu tiên từ trên xuống. Ở mốc 60 và 90, dùng kỳ gần nhất đã đủ 14 ngày thu mẫu. Nếu kỳ này thiếu mẫu hoặc chưa đủ thời gian theo dõi, chọn Sửa. Khi xét mở rộng ở ngày 90, xét hai kỳ gần nhất liền nhau. Sự cố Dừng có hiệu lực ngay khi phát hiện, kể cả khi kỳ đang thu mẫu.

**Khi các chỉ số trái chiều,** chất lượng và rủi ro được ưu tiên hơn tốc độ. Nếu M2 đạt nhưng M1 hoặc M3 xấu, vẫn chọn Sửa: rà nhanh hơn mà phải mở lại nhiều hơn thì không tạo giá trị.

Tại mốc ngày 30, nhóm trưởng cho chạy pilot giới hạn khi baseline đủ mẫu, baseline M2 dương ở cả hai workflow, kiểm soát đạt và đường lui đã thử thành công. Ngưỡng kết quả M1–M3 áp dụng từ kỳ pilot.

| Ưu tiên và quyết định | Điều kiện và lúc kiểm                                                                                                                                                                                                                                                                                                   | Hành động, người phụ trách và mốc kiểm lại                                                                                                                                                                                                                                                              |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 · **Dừng**          | Ở bất kỳ thời điểm nào phát hiện: dữ liệu bị chuyển sai quyền, hồ sơ thật bị gửi tự động, hoặc checklist đã bàn giao chính thức bị xác nhận Đạt sai trong khi còn mục bắt buộc chưa đạt hoặc chưa xác nhận.                                                                                                                        | Bùi Mạnh Linh ngừng dùng Codex cho cả W1 và W2, chuyển sang rà thủ công. Vũ Đức Thắng chặn nộp bản bị ảnh hưởng, đính chính kết quả và xử lý sự cố. Trước khi chạy lại, kiểm lại lớp kiểm soát bị lỗi và dựng lại tình huống trên bản được phép dùng. Vũ Đức Thắng duyệt chạy thử lại sau khi đã khắc phục. |
| 2 · **Sửa**           | **Ngày 30, trước pilot:** baseline thiếu, mẫu chưa đủ, M2 bằng 0 ở một trong hai workflow, kiểm soát chưa đạt hoặc đường lui chưa thử thành công. **Kỳ pilot, kể cả mốc 60/90:** thiếu dữ liệu hoặc mẫu không đủ, kiểm soát có lỗi, M1 <90%, M2 >80% baseline, hoặc M3 >10% hay cao hơn baseline ở bất kỳ workflow nào. | Chưa qua mốc 30: Vũ Đức Thắng giữ rà thủ công cho các ca vận hành. Đang pilot: giới hạn thử trong phạm vi đã duyệt, sửa nguồn lỗi theo hành động ở Khối B, rà thủ công các mục bị ảnh hưởng. Bùi Mạnh Linh và Vũ Đức Thắng đánh giá lại ở kỳ 14 ngày tiếp theo.                                             |
| 3 · **Tiếp tục**      | Tại mốc 60/90 hoặc khi chốt một kỳ pilot hợp lệ: đã qua kiểm soát, và **cả W1 lẫn W2** có M1 ≥90%, M2 ≤80% baseline, M3 ≤10% và ≤ baseline.                                                                                                                                                                             | Vũ Đức Thắng cho tiếp tục pilot trong phạm vi hiện tại, theo dõi kỳ 14 ngày sau. Đến ngày 90, chỉ xét mở rộng khi hai kỳ đo liên tiếp đều hợp lệ và đạt, đồng thời đã có người tiếp quản checklist, dữ liệu đo và xử lý lỗi.                                                                            |

> **Kết luận ngày 12/12/2026 — Sửa.** M1–M3 đều Chưa đo. Ngày 0 tính từ khi Vũ Đức Thắng duyệt kế hoạch, phiên bản W1/W2, quyền sử dụng và người kiểm độc lập. Ghi ngày duyệt thực tế vào biên bản. Tại ngày 30, chỉ cho chạy thử khi đủ điều kiện ở mục 3.6.

**Phân loại lỗi.** Lỗi trên bản thử hoặc nháp được chặn trước bàn giao cần sửa và kiểm lại. Nếu cùng lỗi lặp trong kỳ, Thắng tạm ngưng bước AI liên quan và yêu cầu rà tay đến khi tái kiểm đạt. Sự cố về quyền dữ liệu hoặc tự động gửi hồ sơ thật luôn kích hoạt Dừng.

**Biên bản mỗi mốc** ghi ngày xét, phiên bản checklist, số ca W1/W2, kết quả và mẫu số M1–M3, sự cố, quyết định, lý do, người xử lý và ngày xét lại. Thắng lưu nội bộ và chỉ công bố số tổng hợp.

### Kiểm thử quy tắc bằng dữ liệu giả lập

Trong các ví dụ dưới đây, W1 đạt cả ba ngưỡng. W2 có 10 ca, tức 50 mục, baseline M2 là 10 phút và baseline M3 là 10%. Điều kiện không nêu ở các dòng sau giữ nguyên như dòng đầu. **Đây là dữ liệu kiểm thử. M1–M3 thực tế vẫn Chưa đo.**

| Tình huống W2                                   | Kết quả  | Lý do                                                                |
| ----------------------------------------------- | -------- | -------------------------------------------------------------------- |
| Đúng 45/50 mục, trung vị 8 phút, mở lại 1/10 ca | Tiếp tục | Cả ba chỉ số vừa chạm ngưỡng: M1 = 90%, M2 = 80% baseline, M3 = 10%. |
| Đúng 44/50 mục                                  | Sửa      | M1 chỉ đạt 88%.                                                      |
| Trung vị 8,01 phút                              | Sửa      | M2 vượt 8 phút (80% của 10 phút).                                    |
| Trung vị 6 phút nhưng mở lại 2/10 ca            | Sửa      | M2 đạt nhưng M3 = 20%. Chất lượng được ưu tiên hơn tốc độ.           |
| Baseline M3 bằng 0%                             | Sửa      | M3 hiện tại là 10%, cao hơn baseline.                                |
| Chưa đủ 2 ngày làm việc theo dõi                | Sửa      | Chưa chốt được M3.                                                   |
| Phát hiện dữ liệu bị chuyển sai quyền           | Dừng     | Sự cố có ưu tiên cao nhất.                                           |
| Đã giao chính thức kết quả Đạt dù còn một mục bắt buộc chưa xác nhận | Dừng | Thắng chặn nộp bản đó và yêu cầu rà thủ công cả W1 và W2. |
| Nháp Codex bỏ sót mục bắt buộc trong bản thử trước pilot | Sửa | Người rà chặn nháp, sửa cách kiểm và thử lại trước khi giao. |

## 6. Kết quả rà hồ sơ theo phiên bản

Hai lượt dưới đây là kiểm thử kỹ thuật trên chính hồ sơ này, nằm ngoài mẫu M1–M3. Nhóm trưởng duyệt lại sau mỗi thay đổi.

- **Lượt 1:** Codex rà bản làm việc trên nền commit `27cbdb7`, kết quả được commit trong `61b21ee`.
- **Lượt 2:** Bùi Mạnh Linh rà bản sửa theo mẫu của đề ngày 12/12/2026, có dùng trợ lý AI (ghi ở cuối memo). Người rà đã tự đối chiếu từng mục trên tệp gốc.

| Tiêu chí | Lượt 1 | Lượt 2 | Căn cứ ở lượt 2                                                                                                      | Người phụ trách kiểm lại    |
| -------- | ------ | ------ | -------------------------------------------------------------------------------------------------------------------- | --------------------------- |
| W1.1     | Chờ xác nhận | Đạt | [TEAM.md](../TEAM.md) có đủ 2 dòng. Nhóm trưởng đã xác nhận danh sách hai thành viên. | Vũ Đức Thắng |
| W1.2     | Đạt | Đạt | Trường nhóm trưởng khớp người giữ vai trò này ở dòng 1. | Vũ Đức Thắng |
| W1.3     | Chưa đạt | Đạt | Cả hai dòng có họ tên, MSSV, vai trò và phân công. | Bùi Mạnh Linh |
| W1.4     | Chờ xác nhận | Đạt | Cả hai mục INDIVIDUAL có việc đã làm, minh chứng và điều đã học, đã được từng người xác nhận. | Vũ Đức Thắng |
| W2.1     | Đạt | Đạt | Mở được dashboard và [memo](decision-memo.md) trong thư mục `report/`. | Bùi Mạnh Linh |
| W2.2     | Đạt | Đạt | Hai liên kết ở mục Bài làm của Team2 trong [README](../README.md) trỏ đúng tệp. | Bùi Mạnh Linh |
| W2.3     | Đạt | Đạt | Hai tài liệu cùng xét Codex, W1/W2, A1/A2 và M1–M3. | Bùi Mạnh Linh |
| W2.4     | Đạt | Đạt | Ngưỡng M1–M3, điều kiện Dừng và quyết định Sửa khớp nhau. Cả hai tài liệu ghi Chưa đo. | Vũ Đức Thắng |
| W2.5 | Chưa có tiêu chí | Đạt theo lượt tự rà cũ | Bản `7f44fc3` kiểm bố cục hai khối và năm ý trong memo. Khi duyệt bản mới, kiểm từng nhóm nội dung theo mục 3.1. | Bùi Mạnh Linh |

**Kết quả đã ghi trong `7f44fc3`.** Lượt 2 ghi W1 Đạt 4/4, W2 Đạt 5/5. Lượt 1 giữ kết quả của `61b21ee`. Đây là lịch sử tự rà. Khi nội dung thay đổi, Vũ Đức Thắng cần xác nhận lại phiên bản cuối trước khi nộp.

### Đối chiếu bản cập nhật ngày 12/12/2026

| Nội dung nhóm trưởng duyệt | Kết quả rà tài liệu | Vị trí kiểm lại |
|---|---|---|
| W2.3 · Phạm vi | Hai tài liệu cùng xét Codex, người rà Team2, W1/W2 và M1–M3. | Mục 1 và 4 của dashboard, mục 1 và 4 của [memo](decision-memo.md). |
| W2.4 · Số đo và quyết định | Cùng ghi Chưa đo, đề xuất Sửa, cùng kỳ 14 ngày, tối thiểu 5 ca mỗi chỉ số ở mỗi quy trình và cùng ngưỡng M1–M3. | Khối B và mục 5 của dashboard, mục 4–5 của memo. |
| W2.5 · Nội dung theo rubric | P1–P2 có phạm vi và đơn vị ca. C1–C3 có năm vùng, E1–E4 và lý do chọn khung. T1–T3 có luồng, bàn giao và lộ trình. D1–D3 có phép đo và quy tắc. Hai tiêu chí memo có quyết định và người làm tiếp. | Mục 1–5 của dashboard và memo. Kiểm lại C1 bằng phép thử ở mục 2.2. |

Kết quả này chỉ xác nhận nội dung đã đối chiếu trong repo. Nhóm trưởng kiểm tra quyền xem của bản trên GitHub và xác nhận nộp riêng trên LMS.

## 7. Tự rà theo dấu hiệu bài đạt

| Dấu hiệu                                      | Vị trí trong bài                                                                                                                               |
| --------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Phạm vi cụ thể, không nói chung về AI         | Mục 1: một công cụ, một nhóm người dùng, W1/W2 có điểm bắt đầu và đầu ra, đơn vị quan sát.                                                     |
| Không nhầm triệu chứng với nguyên nhân | Tách việc ghép căn cứ khi bàn giao khỏi A1 (vị trí nguồn chưa đồng nhất) và A2 (độ bao phủ của checklist). |
| Framework tạo ra quyết định hoặc thiết kế mới | Mục 2.3: Mollick quyết định không có bước Automated và Codex không chốt Đạt. Chuỗi kiểm soát tạo ra W2.5, kiểm độc lập và điều kiện Dừng.      |
| Chỉ số có nguồn và hành động khi xấu          | Khối B: M1–M3 đủ baseline, target, nguồn, owner, hành động. Mỗi dòng A nối với ít nhất một M.                                                  |
| Có quyết định Tiếp tục, Sửa hoặc Dừng | Mục 5 ghi đề xuất Sửa và điều kiện đổi quyết định tại từng mốc. |
