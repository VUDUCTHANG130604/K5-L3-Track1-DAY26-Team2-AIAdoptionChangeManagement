# Dashboard Hành Động v2 · Rà hồ sơ Day26 bằng Codex

## 1. Phạm vi

- **Công cụ AI:** Codex trong workspace của nhóm, dùng để đọc Markdown, đối chiếu tiêu chí và đề xuất bản sửa.
- **Nhóm người dùng chính:** người phụ trách rà hồ sơ Markdown của Team2. Nhóm trưởng tiếp nhận kết quả rà, xác nhận nội dung cần thiết và quyết định có nộp hồ sơ hay chưa.
- **Mục tiêu công việc:** giao một kết quả rà có thể kiểm lại trên đúng phiên bản, kèm những mục đã đạt, lỗi cần sửa và điều kiện còn chờ. Người rà có thể chốt kết quả **Đạt** hoặc **Chưa đạt** sau khi đối chiếu từng tiêu chí. Chỉ hồ sơ đủ điều kiện mới được chuyển sang nộp.

| Mã và workflow | Bắt đầu và đầu vào | Các bước hiện tại quan sát được | Đầu ra và điểm kết thúc | Ngoài phạm vi |
|---|---|---|---|---|
| W1 · Rà thông tin nhóm | Người rà nhận yêu cầu kiểm danh sách, bản `TEAM.md` và tiêu chí nộp. | Codex đọc bảng thành viên, đối chiếu trường nhóm trưởng, mục INDIVIDUAL và thay đổi cục bộ. Người rà cần xác nhận với nhóm các thông tin còn thiếu. | Ca kết thúc khi người rà chuyển trạng thái Đạt hoặc Chưa đạt cùng danh sách mục cần xác nhận cho nhóm trưởng. | Thu thập thông tin từ tài khoản cá nhân, suy đoán danh sách hoặc ghi thay đóng góp cá nhân. |
| W2 · Rà sản phẩm và liên kết nộp bài | Người rà nhận yêu cầu kiểm bản nộp, danh mục tệp, README và hướng dẫn nộp. | Codex kiểm kê tệp, so với hai đường dẫn bắt buộc và đọc README. Khi đủ tệp, người rà có thể đối chiếu chỉ số và quyết định giữa dashboard với memo. | Ca kết thúc khi người rà chuyển trạng thái Đạt hoặc Chưa đạt cùng đường dẫn và nội dung cần sửa cho nhóm trưởng. | Đẩy thay đổi lên GitHub, gửi bài trên LMS hoặc kiểm chứng dữ liệu pilot nằm ngoài repo. |

**Triệu chứng quan sát được.** Khi người rà tổng hợp kết quả để bàn giao cho nhóm trưởng ở lượt rà đầu ngày 12/12/2026 (UTC+7), các điều kiện chưa đạt phải được ghép từ những nguồn riêng. W1 có dòng nhóm trưởng bỏ trống dù bảng đã ghi người giữ vai trò đó, cùng các mục phân công và đóng góp chưa điền. W2 có 0/2 tệp sản phẩm ở thời điểm kiểm kê. Hai checklist đều có lý do cụ thể để ghi **Chưa đạt**. Đây là quan sát trên một hồ sơ Team2 ở thời điểm trước khi tạo sản phẩm. Số lượt tra lại và thời gian xử lý **Chưa đo**.

**Đơn vị quan sát.** Một ca là một lượt rà một checklist (W1 hoặc W2) cho một đợt bàn giao. Ghi phiên bản đầu vào và phiên bản bàn giao, gồm commit và trạng thái thay đổi cục bộ nếu có. Các lượt kiểm lại trước lần bàn giao đầu tiên tính vào thời gian ca ban đầu (M2). Nếu phát hiện lỗi rà sau bàn giao, mở lại cùng mã ca và theo dõi bằng M3. Chỉ tạo ca mới khi có yêu cầu bàn giao mới trên phiên bản mới. Loại bản chạy thử kỹ thuật, yêu cầu trùng và ca ngoài phạm vi. Ca gặp thiếu dữ liệu hoặc cần chuyển người vẫn được giữ trong mẫu, với lý do ghi riêng. Mỗi ca mang một mã nội bộ. Dữ liệu đo dùng mã thay cho thông tin cá nhân.

Tiêu chí gốc xem ở [hướng dẫn nộp bài](../SUBMISSION.md) và [rubric](../RUBRIC.md).

## 2. Chẩn đoán

| Vùng | Trạng thái | Tín hiệu ở lượt rà ngày 12/12/2026 | Điều còn phải kiểm |
|---|---|---|---|
| Sẵn sàng | Có tín hiệu | Ở lượt đầu, trường nhóm trưởng và phần đóng góp còn trống. Nhóm đã xác nhận có hai thành viên. | Nhóm trưởng xác nhận danh sách đầy đủ và phạm vi dữ liệu được dùng trong pilot. Mỗi người xác nhận phần đóng góp của mình. |
| Workflow | Có tín hiệu | Lượt rà dùng danh mục tệp, nội dung TEAM và hướng dẫn nộp để ra hai kết quả riêng. Phiên bản ban đầu chưa có bảng kết quả gắn từng tiêu chí với trạng thái W1/W2. | Đo xem mất bao lâu để tập hợp kết quả và có phải mở lại ca để tìm các mục bỏ sót hay không. |
| Con người | Chưa đủ dữ liệu | Yêu cầu của nhóm nêu cần kiểm lại sau mỗi bước và sửa khi phát hiện lỗi. | Chưa quan sát nhiều lượt bàn giao và chưa biết người dùng có áp dụng đều checklist hay không. |
| Tin cậy | Có tín hiệu | Tên vai trò có trong bảng TEAM, trong khi trường nhóm trưởng bên trên chưa được điền. Cần đối chiếu các vị trí có liên quan trước khi báo đạt. | Chưa biết tần suất Codex bỏ sót lỗi hoặc diễn giải sai bằng chứng. |
| Đo lường | Chưa đủ dữ liệu | Có thể kiểm đếm tệp và trạng thái mục ngay trên repo. | Chưa có nhật ký ca với thời điểm nhận, thời điểm bàn giao và kết quả đối chiếu độc lập. |

### Khối A · Chẩn đoán và can thiệp

| Mã và workflow | Nguyên nhân chọn và cơ chế | Căn cứ và giới hạn | Framework và thay đổi chính | Chỉ số Khối B |
|---|---|---|---|---|
| A1 · W1, W2 | Ở lượt rà đầu, các yêu cầu nằm trong nhiều tệp. Thiếu nơi ghi kết quả từng tiêu chí theo phiên bản khiến người rà phải ghép lại căn cứ khi bàn giao. | E3 cho thấy khoảng trống trong cách ghi kết quả. E1 và E2 là hai ví dụ cần đối chiếu. Ảnh hưởng đến thời gian và số ca mở lại còn là giả thuyết. | **Chuỗi kiểm soát tin cậy** giúp xác định lúc cần kiểm phiên bản, lúc phải đối chiếu kết quả AI và lúc cần đính chính. Người rà bàn giao một bảng để nhóm trưởng truy được căn cứ, trạng thái và người xử lý của từng mục. | M1, M2, M3 |

- **E1 · W1.** Lượt đọc `TEAM.md` và thay đổi cục bộ ngày 12/12/2026 thấy trường nhóm trưởng bỏ trống, vai trò nhóm trưởng có trong bảng, và mục INDIVIDUAL còn dòng mẫu. Đơn vị là một checklist W1 trên một tệp. Việc đọc tệp chưa xác định được số thành viên thực tế hay phần đóng góp của họ.
- **E2 · W2.** Lượt kiểm kê workspace ngày 12/12/2026 trước khi soạn bài, đối chiếu với hướng dẫn nộp, thấy thiếu hai đường dẫn sản phẩm, tức **0/2** tệp đã có. Đơn vị là một checklist W2 với hai tệp bắt buộc. Đây là trạng thái lúc bắt đầu làm bài và chưa phản ánh kết quả workflow sau khi đưa Codex vào thử.
- **E3 · W1 và W2.** Kiểm tra ngày 12/12/2026 trên commit `27cbdb7` bằng `git show 27cbdb7:CHECKPOINTS.md` và `git ls-tree -r --name-only 27cbdb7`. Cả hai bảng trong [CHECKPOINTS.md](../CHECKPOINTS.md) đều hướng dẫn tự kiểm theo mốc. Số bảng có cột ghi trạng thái từng tiêu chí kèm phiên bản là **0/2**. Thư mục `report/` ở commit này chỉ có README. Phép kiểm giới hạn ở bản lưu trong repo, chưa xác định nhóm có ghi kết quả ở nơi khác hay không.
- **Cách giải thích cần phân biệt.** Hồ sơ trong lúc soạn có thể thiếu dữ liệu dù cách rà đã tốt. Ghi riêng lỗi bỏ sót, nội dung thực sự còn thiếu và thời gian chờ xác nhận. So sánh ca có cùng workflow và tình trạng đầu vào tương đương. Nếu thời gian chờ chiếm phần lớn chênh lệch, kiểm lại khâu xác nhận trước khi quy thay đổi cho cách dùng Codex.

## 3. Thiết kế can thiệp

**Can thiệp A1.** Người phụ trách rà dùng một bảng kết quả cho từng đợt bàn giao. Mỗi dòng ghi mã ca, phiên bản, workflow, tiêu chí, vị trí căn cứ, trạng thái và người xử lý. Trạng thái từng tiêu chí là **Đạt**, **Chưa đạt** hoặc **Chờ xác nhận**. Checklist chỉ được đánh Đạt khi tất cả tiêu chí đã đạt. Checklist có mục Chưa đạt hoặc Chờ xác nhận được bàn giao với trạng thái chung Chưa đạt, giữ nguyên lý do của từng dòng.

| Workflow | AS-IS · Lượt rà ghi nhận | TO-BE · Luồng pilot theo cùng mốc nhận và bàn giao |
|---|---|---|
| W1 · Rà thông tin nhóm | Nhận yêu cầu → Codex đọc TEAM và đối chiếu quy định → ghi các trường thiếu để hỏi nhóm. | Người rà xác định phiên bản và ẩn danh đầu vào → Codex lập nháp W1 theo bốn mục và chỉ vị trí căn cứ → người rà đối chiếu với bản gốc → bàn giao kết quả cho nhóm trưởng. |
| W2 · Rà sản phẩm và liên kết | Nhận yêu cầu → Codex kiểm kê tệp và đọc hướng dẫn → ghi nhận thiếu tệp. | Người rà xác định phiên bản và đường dẫn → Codex lập nháp W2 theo bốn mục → người rà mở từng liên kết, so phạm vi, chỉ số và quyết định → bàn giao kết quả cho nhóm trưởng. |

| Checklist | Tiêu chí cố định trước mỗi kỳ đo |
|---|---|
| W1 | W1.1 Có danh sách đầy đủ được nhóm trưởng xác nhận. W1.2 Trường nhóm trưởng khớp vai trò trong bảng. W1.3 Mỗi người có họ tên, MSSV, vai trò và phân công. W1.4 Mỗi người có mục INDIVIDUAL ghi việc đã làm, minh chứng và điều đã học. |
| W2 | W2.1 Dashboard và memo ở đúng đường dẫn và mở được. W2.2 README mở đúng cả hai tệp. W2.3 Phạm vi và mã chỉ số khớp giữa hai tài liệu. W2.4 Ngưỡng, trạng thái đo và quyết định nhất quán. |

**Cách chấm khi thiếu dữ liệu.** Mục có bằng chứng vi phạm được ghi Chưa đạt. Mục cần thông tin để kết luận được ghi Chờ xác nhận. Chẳng hạn, khi thiếu memo, W2.1 Chưa đạt. Kiểm riêng các liên kết của W2.2 và giữ W2.3 và W2.4 ở trạng thái Chờ xác nhận đến khi có đủ hai tệp. Cả bốn mục vẫn thuộc mẫu chấm M1 nếu ca đã giao Codex.

**Trách nhiệm.** Codex tạo nháp phát hiện, nêu vị trí và đề xuất sửa. Người rà kiểm trên tệp gốc, quyết định trạng thái từng mục và duyệt bản bàn giao. Nhóm trưởng xác nhận thông tin nhóm, xử lý ngoại lệ và duyệt phiên bản được phép nộp.

Trong Team2, thành viên phụ trách workflow và QA thực hiện lượt rà. Nhóm trưởng lập kết quả đối chiếu độc lập cho ca đó từ cùng phiên bản và tiêu chí, trước khi xem nháp Codex hoặc kết quả của người rà. Nếu nhóm trưởng trực tiếp rà một ca, thành viên còn lại thực hiện đối chiếu độc lập. Mục W1 cần xác nhận từ nhóm trưởng được kiểm bằng dấu vết xác nhận có tại thời điểm bàn giao.

| Khi nào bàn giao | Ai chuyển, ai nhận, bàn giao gì | Hạn đề xuất và đường lui |
|---|---|---|
| W1 có mục thiếu hoặc dữ liệu mâu thuẫn | Người rà → nhóm trưởng. Gửi mã mục, vị trí tệp và điều cần xác nhận qua kênh nội bộ. | Nhóm trưởng phản hồi trong một ngày làm việc hoặc trước mốc nộp nội bộ, lấy mốc đến trước. Quá hạn thì giữ Chờ xác nhận và báo tình trạng Chưa đạt của checklist. |
| W2 có tệp hoặc link lỗi, hoặc dashboard và memo không khớp | Người rà → người phụ trách tài liệu, đồng thời cập nhật nhóm trưởng. Gửi đường dẫn, phiên bản, mục lỗi và cách tái kiểm. | Người phụ trách sửa trong một ngày làm việc hoặc trước mốc nộp nội bộ, lấy mốc đến trước. Người rà kiểm lại. Quá hạn thì báo nhóm trưởng với trạng thái Chưa đạt và mục còn mở. |
| Codex không dùng được, thiếu căn cứ hoặc trả sai | Người rà giữ quyền xử lý và báo nhóm trưởng nếu lỗi ảnh hưởng quyết định. Ghi loại lỗi và mục bị ảnh hưởng. | Trong lượt rà, chuyển sang checklist thủ công dựa trên tệp gốc và hướng dẫn nộp. Dừng sử dụng kết quả sai, ghi nhận lỗi và tiếp tục rà thủ công. |

| Thời điểm kiểm soát | Người chịu trách nhiệm và hành động | Dấu vết để kiểm lại |
|---|---|---|
| Trước khi dùng Codex | Người rà kiểm quyền đọc, phiên bản repo và checklist. W1 chỉ chuyển phần đã ẩn danh cần cho phép kiểm, ví dụ dùng mã thay cho thông tin thành viên. Nếu chưa có dữ liệu được phép dùng, rà thủ công. | Mã phiên bản, phiên bản checklist, kết quả kiểm quyền và xác nhận ẩn danh. |
| Khi Codex trả kết quả | Người rà mở từng căn cứ, đối chiếu cả mục bị bỏ sót và chuyển Chờ xác nhận khi căn cứ chưa đủ. Chỉ chốt Đạt sau khi mọi mục thuộc workflow được kiểm. | Kết quả gốc được đối chiếu trong nơi được phép lưu, trạng thái do người duyệt xác nhận và các lỗi bị chặn. Repo công khai chỉ giữ số tổng hợp. |
| Sau khi bàn giao | Người kiểm độc lập đối chiếu các ca trong mẫu đo trong hai ngày làm việc đầu sau bàn giao. Người rà báo ngay lỗi có thể làm đổi quyết định, đính chính trong ngày làm việc và chuyển sang rà thủ công nếu gặp điều kiện Dừng. Nhóm trưởng xác nhận khi lỗi đã được xử lý. | Nhật ký ẩn danh có mã lỗi, giờ báo, xử lý, người phụ trách, kết quả kiểm lại và thời điểm đóng. |

### Lộ trình 30–60–90 ngày

Ngày 0 là ngày nhóm trưởng duyệt kế hoạch và phân công người đo. Các mốc dưới đây thuộc lộ trình đề xuất.

| Mốc | Việc và người phụ trách | Dữ liệu kiểm và điều kiện qua mốc | Nếu chưa qua |
|---|---|---|---|
| Ngày 30 | Nhóm trưởng chốt quyền dữ liệu, phiên bản checklist, người duyệt và người kiểm độc lập. Người rà thu baseline cho W1/W2 và kiểm thử đường lui. | Baseline đủ mẫu theo Khối B, M2 dương ở cả hai workflow, có chuẩn đối chiếu trên từng ca và mỗi workflow đã thử xử lý thủ công khi Codex thiếu căn cứ. | Giữ rà thủ công, hoàn tất quyền hoặc phép đo còn thiếu, rà lại sau 14 ngày. |
| Ngày 60 | Người rà chạy pilot giới hạn trong W1/W2, ghi đầu ra Codex thô và thời gian xử lý. Người kiểm độc lập rà phát hiện bị bỏ sót. | Kỳ gần nhất đã hết 14 ngày đủ mẫu và đủ thời gian theo dõi, M1–M3 đạt ngưỡng Tiếp tục và chưa chạm điều kiện Dừng. | Áp dụng Sửa hoặc Dừng theo Khối B. Rà sau 14 ngày với Sửa, hoặc sau khi khắc phục và có xác nhận với Dừng. |
| Ngày 90 | Nhóm trưởng xem kết quả, năng lực duy trì và trách nhiệm vận hành. | Hai kỳ đo liên tiếp đều hợp lệ và đạt M1–M3 ở cả W1/W2, qua kiểm soát dữ liệu và đã bàn giao checklist, nhật ký cùng người vận hành. Khi đủ, tiếp tục theo quy mô đã duyệt và cân nhắc phạm vi tiếp theo. | Giữ phạm vi giới hạn để sửa, hoặc quay lại rà thủ công nếu có điều kiện Dừng. |

## 4. Khối B · Đo lường

Kỳ đo dài 14 ngày. Kỳ baseline đầu tiên dùng ca nhận từ ngày 1 đến hết ngày 14. Kỳ pilot bắt đầu khi qua mốc Ngày 30. Lấy tất cả ca hợp lệ nhận liên tiếp trong kỳ. M2 và M3 cần ít nhất 5 ca W1 và 5 ca W2 mỗi kỳ. M1 cần ít nhất 5 ca được giao Codex có kết quả tham chiếu cho mỗi workflow. Xác định quyền sử dụng đầu vào trước khi giao Codex và giữ ca đã giao trong mẫu M1 kể cả khi Codex không trả lời. Ca phải rà thủ công từ đầu vì giới hạn dữ liệu vẫn nằm trong mẫu M2 và M3. Khi thiếu mẫu, ghi số ca, giữ quyết định Sửa và mở một kỳ 14 ngày mới ở cùng giai đoạn. Hai dấu vết E1/E2 chỉ mô tả lượt rà đầu và nằm ngoài baseline.

**Thiết kế so sánh.** Vì lượt rà ban đầu đã dùng Codex, nhóm cần thu mới baseline thủ công. Cả hai kỳ dùng cùng bảng kiểm và quy tắc bàn giao. Ở baseline, người rà hoàn tất và bàn giao trước khi chạy Codex riêng để chấm M1. Ở pilot, người rà nhận nháp Codex ngay trong lúc làm việc. So sánh M2 và M3 cho biết thay đổi khi thêm bước hỗ trợ AI vào quy trình đã chuẩn hóa. Tác động riêng của bảng kiểm cần một phép so sánh khác.

**Chốt phiên bản.** Người kiểm độc lập dùng phiên bản đầu vào của Codex để chấm M1 và phiên bản bàn giao để chấm M3. Nếu tệp được bổ sung giữa hai thời điểm, giữ cả hai trạng thái. Ví dụ, Codex báo đúng việc thiếu memo ở đầu vào vẫn được tính đúng dù người viết đã thêm memo trước khi bàn giao.

Người rà báo số ca theo từng workflow, tình trạng đầu vào, số ca chuyển cấp và số ca phải rà thủ công. Dùng cùng định nghĩa ca, mốc thời gian và cách tính trước/sau. Khi cơ cấu ca thay đổi, so theo nhóm tương đương hoặc thu thêm dữ liệu. Nếu hồ sơ Day26 phát sinh quá ít yêu cầu hợp lệ, giữ trạng thái Chưa đủ dữ liệu. Chạy lại cùng một bản để kiểm thử vẫn chỉ là một lượt kiểm kỹ thuật.

| Mã và cấp | Công thức và đơn vị | Baseline và kế hoạch đo | Mục tiêu đề xuất áp dụng cho từng workflow | Trường dữ liệu và tần suất | Owner và hành động khi xấu |
|---|---|---|---|---|---|
| M1 · Sản phẩm · Tỷ lệ mục Codex đánh giá đúng | 100 × số mục có trạng thái đúng và căn cứ dùng được / tổng mục cố định trên các ca được giao Codex. Mỗi ca có 4 mục. Mục thiếu, sai hoặc thiếu căn cứ tính 0 ở tử số. | **Chưa đo.** Trước Ngày 30, người rà chạy Codex riêng trên cùng bản ẩn danh của các ca baseline, sau khi hoàn tất rà thủ công. Người kiểm độc lập chấm đầu ra gốc. Bản chạy riêng phục vụ M1 và nằm ngoài thời gian M2. | **≥90%**. Dưới 90% thì Sửa, trừ trường hợp chạm điều kiện Dừng. | Mã ca, workflow, mã mục, trạng thái Codex thô, vị trí căn cứ, trạng thái tham chiếu và kết quả đối chiếu. Ghi theo ca, soát mỗi tuần, tổng hợp mỗi kỳ. | Người rà sửa mẫu checklist hoặc cách cung cấp căn cứ cho Codex, rà thủ công phần bị ảnh hưởng và đo lại. |
| M2 · Workflow · Trung vị thời gian rà và bàn giao | Trung vị số phút từ nhận yêu cầu đến bàn giao kết quả checklist đã được người rà duyệt. Gồm thời gian tra lại và sửa trước bàn giao, kể cả thời gian chờ phát sinh trong khoảng đó. | **Chưa đo.** Người rà đo trên các ca rà thủ công thuộc kỳ baseline, tổng hợp để xét mốc Ngày 30. | **≤80% baseline** của cùng workflow. Cao hơn thì Sửa. Baseline phải dương và dùng được để so sánh. | Mã ca, workflow, thời điểm nhận và bàn giao, trạng thái ban đầu, phút chờ xác nhận, ca chưa bàn giao. Ghi ở từng mốc, tổng hợp mỗi kỳ. | Người rà xem điểm tốn thời gian, rút phần nhập lặp hoặc sửa tuyến xác nhận, giữ nguyên bước xác minh và đo lại. |
| M3 · Workflow · Tỷ lệ ca phải mở lại vì lỗi rà | 100 × số ca đã bàn giao bị mở lại ít nhất một lần trong 2 ngày làm việc vì checklist bỏ sót hoặc đánh giá sai / tổng số ca đã bàn giao và có đủ cửa sổ theo dõi. | **Chưa đo.** Người rà ghi số ca phải mở lại trong mẫu rà thủ công ban đầu, và người kiểm độc lập rà nguyên nhân trước Ngày 30. | **≤10% và ≤ baseline** của cùng workflow. Vượt một trong hai ngưỡng thì Sửa. | Mã ca, workflow, thời điểm bàn giao/mở lại, lý do, kết quả xác nhận, dấu hiệu đủ hai ngày theo dõi. Ghi theo ca và tổng hợp sau cửa sổ theo dõi. | Người rà mở lại mục lỗi, sửa checklist hoặc cách kiểm bằng chứng và thử lại trên bản tương đương. |

M2 ghi riêng các ca còn mở khi kỳ đo kết thúc. Chốt kỳ sau khi mọi ca trong kỳ đã bàn giao và đủ hai ngày làm việc theo dõi M3. Nếu đến mốc quyết định mà vẫn còn ca chưa đủ dữ liệu, kỳ đó chưa đủ điều kiện Tiếp tục. Ca mở lại để bổ sung thông tin mới sau khi đã ghi Chờ xác nhận nằm ngoài tử số M3. Mẫu số bằng 0, thiếu bản tham chiếu hoặc thiếu thời điểm đo được ghi **Chưa đủ dữ liệu**. Kết quả công bố chỉ gồm dữ liệu tổng hợp, kỳ và số ca.

## 5. Quy tắc quyết định

**Trạng thái hiện tại: Sửa.** Nhóm chuẩn hóa checklist và thu baseline cho W1/W2 để quyết định có chạy pilot hay không. E1 và E2 giải thích vì sao cần ghi rõ trạng thái khi bàn giao. M1–M3 hiện **Chưa đo**.

Đọc quy tắc theo thứ tự ưu tiên từ trên xuống. Ở mốc 60 và 90, dùng kỳ gần nhất đã hết 14 ngày thu mẫu. Nếu kỳ này thiếu mẫu hoặc chưa đủ thời gian theo dõi, chọn Sửa. Khi xét mở rộng ở ngày 90, kiểm hai kỳ gần nhất liền nhau. Sự cố Dừng có hiệu lực ngay khi phát hiện, kể cả trong kỳ đang thu mẫu.

Tại mốc Ngày 30, nhóm trưởng cho chạy pilot giới hạn khi baseline đủ mẫu, baseline M2 dương ở cả hai workflow, kiểm soát đạt và đường lui đã thử thành công. Các ngưỡng kết quả M1–M3 áp dụng từ kỳ pilot.

| Ưu tiên và quyết định | Điều kiện và lúc kiểm | Hành động, người phụ trách và mốc kiểm lại |
|---|---|---|
| 1 · **Dừng** | Phát hiện ở bất kỳ thời điểm nào dữ liệu bị chuyển sai quyền, hồ sơ thật bị gửi tự động hoặc checklist đã bàn giao bị xác nhận Đạt sai khi còn mục bắt buộc chưa đạt hoặc chưa xác nhận. | Người rà ngừng dùng Codex trong cả W1/W2, chuyển sang rà thủ công. Nhóm trưởng chặn nộp bản bị ảnh hưởng, đính chính kết quả và xử lý sự cố. Kiểm lại trước khi chạy tiếp bằng cách tái kiểm soát bị lỗi và tái diễn tình huống trên bản được phép dùng. Nhóm trưởng duyệt thử lại sau khi khắc phục. |
| 2 · **Sửa** | **Ngày 30, trước pilot:** baseline thiếu, mẫu chưa đủ, M2 bằng 0 ở một trong hai workflow, kiểm soát chưa đạt hoặc đường lui chưa thử thành công. **Kỳ pilot, kể cả mốc 60/90:** thiếu dữ liệu hoặc mẫu không đủ, kiểm soát có lỗi, M1 <90%, M2 >80% baseline, hoặc M3 >10% hay vượt baseline ở bất kỳ workflow nào. | Nhóm trưởng giữ cách rà thủ công cho ca vận hành khi chưa qua mốc 30. Nếu đang pilot, hạn chế thử trong phạm vi đã duyệt, sửa nguồn lỗi theo Khối B và rà thủ công các mục bị ảnh hưởng. Người rà và người kiểm độc lập đánh giá ở kỳ 14 ngày tiếp theo. |
| 3 · **Tiếp tục** | Tại mốc 60/90 hoặc khi chốt kỳ pilot hợp lệ, đã qua kiểm soát và **W1 lẫn W2** cùng có M1 ≥90%, M2 ≤80% baseline, M3 ≤10% và ≤ baseline. | Nhóm trưởng tiếp tục pilot trong phạm vi hiện tại, theo dõi kỳ 14 ngày sau. Đến ngày 90, chỉ xem xét mở rộng khi hai kỳ đo liên tiếp đều hợp lệ và đạt, đồng thời có người tiếp quản checklist, dữ liệu đo và xử lý lỗi. |

### Kiểm thử quyết định bằng dữ liệu giả lập

Trong các ví dụ dưới đây, W1 đạt cả ba ngưỡng. W2 có 10 ca với 40 mục, baseline M2 là 10 phút và baseline M3 là 10%. Từng dòng thay đổi một điều kiện so với dòng đầu. Đây là dữ liệu kiểm thử. M1–M3 thực tế vẫn **Chưa đo**.

| Tình huống W2 | Kết quả kiểm | Lý do |
|---|---|---|
| Đúng 36/40 mục, trung vị 8 phút, mở lại 1/10 ca | Tiếp tục | Cả ba chỉ số vừa đạt ngưỡng. |
| Đúng 35/40 mục | Sửa | M1 chỉ đạt 87,5%. |
| Trung vị 8,01 phút | Sửa | M2 vượt 8 phút. |
| Mở lại 2/10 ca | Sửa | M3 đạt 20%, vượt cả hai giới hạn. |
| Baseline M3 bằng 0% | Sửa | M3 hiện tại là 10%, cao hơn baseline. |
| Chưa đủ hai ngày làm việc theo dõi | Sửa | Chưa chốt được M3. |
| Phát hiện dữ liệu bị chuyển sai quyền | Dừng | Sự cố có ưu tiên cao nhất. |

## Kết quả rà hồ sơ ngày 12/12/2026

**W1 còn thiếu thông tin. W2 đạt 4/4 mục kiểm kỹ thuật.** Bảng ghi kết quả Codex rà bản làm việc cục bộ sau khi soạn bài, trên nền commit `27cbdb7` có thay đổi ở TEAM, hai README, dashboard và memo. Đây là lần kiểm thử kỹ thuật của cùng hồ sơ, nằm ngoài mẫu M1–M3. Nhóm trưởng duyệt lại khi có thay đổi.

| Tiêu chí | Kết quả | Căn cứ ở lần rà này | Người phụ trách kiểm lại |
|---|---|---|---|
| W1.1 | Chờ xác nhận | Nhóm xác nhận có hai người. Danh sách trong [TEAM.md](../TEAM.md) còn thiếu tên thứ hai. | Nhóm trưởng xác nhận danh sách sau khi bổ sung. |
| W1.2 | Đạt | Tên nhóm trưởng khớp người giữ vai trò này ở dòng 1. | Nhóm trưởng |
| W1.3 | Chưa đạt | Dòng 2 có vai trò, phân công và còn thiếu họ tên, MSSV. | Thành viên 2 bổ sung hai trường này. |
| W1.4 | Chờ xác nhận | Cả hai mục INDIVIDUAL còn nội dung dự kiến. | Mỗi người xác nhận việc đã làm, minh chứng và điều đã học. |
| W2.1 | Đạt | Mở được cả dashboard và [memo](decision-memo.md) trong thư mục report. | Người rà |
| W2.2 | Đạt | Hai liên kết tại mục Bài làm của Team2 trong [README](../README.md) trỏ đúng tệp. | Người rà |
| W2.3 | Đạt | Hai tài liệu cùng xét Codex, W1/W2 và ba chỉ số M1–M3. | Người rà |
| W2.4 | Đạt | Ngưỡng M1–M3, các điều kiện Dừng và quyết định Sửa khớp nhau. Cả hai tài liệu ghi Chưa đo. | Nhóm trưởng |
