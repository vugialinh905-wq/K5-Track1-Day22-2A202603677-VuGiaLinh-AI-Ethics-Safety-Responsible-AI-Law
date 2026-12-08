# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: <!-- Điền -->
- Thành viên và ngành: Vũ Gia Linh — HR / tuyển dụng; Nguyễn Hoàng Huy — Giáo dục / AI tutor; Nguyễn Huy Tân — Y tế; <!-- Điền: các bạn còn lại -->

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| HR / tuyển dụng (Vũ Gia Linh) | Cao: kết quả lọc hồ sơ quyết định ai được phỏng vấn, ảnh hưởng thẳng tới cơ hội việc làm; ứng viên thường không biết hồ sơ bị AI chấm | Opportunity loss, Dignity loss (iTutorGroup, Workday) | Giả thuyết, nguồn không công bố kiến trúc: logic quyết định do người lập trình (iTutorGroup) và model hoặc dữ liệu huấn luyện (Workday) | Recruiter hoặc HR xem lại mọi hồ sơ bị AI loại trước khi gửi thư từ chối, có quyền gạt kết quả; kiểm định kỳ tỷ lệ qua vòng theo nhóm tuổi và giới tính |
| Giáo dục / AI tutor (Nguyễn Hoàng Huy) | Cao cho chấm điểm, phát hiện gian lận, xếp loại học sinh; Trung bình cho AI tutor giải bài thường ngày: ảnh hưởng tới điểm thi, xét tuyển, kỷ luật, tiền hỗ trợ của học sinh, phần lớn là trẻ vị thành niên | Opportunity loss (Ofqual, Turnitin, Nevada), Dignity loss (Ofqual, Turnitin), Financial loss (Nevada) | Model (Ofqual, Turnitin) và UX (Turnitin) có căn cứ; Safety system ở Ofqual và Nevada là giả thuyết | Giáo viên hoặc giám khảo duyệt mọi kết quả AI làm đổi điểm, gắn cờ gian lận hoặc đổi diện hỗ trợ trước khi công bố, có quyền gạt và ghi lý do; học sinh có kênh khiếu nại với người thật |
| Y tế / symptom checker / health assistant (Nguyễn Huy Tân) | Cao: ảnh hưởng sức khỏe và tính mạng, khó hoặc không sửa lại được; người bệnh khó biết mô hình đúng đến đâu với nhóm của mình | Injury (tổn hại thể chất) là chính, thêm gánh nặng vận hành cho nhân viên y tế (Epic Sepsis Model) | Giả thuyết: Model, vì nghiên cứu đo trực tiếp đầu ra mô hình và thấy phân biệt kém; nguồn không công bố dữ liệu huấn luyện | Bác sĩ hoặc điều dưỡng xác nhận trước khi hành động theo gợi ý AI; chuyển ngay sang người khi có triệu chứng nguy hiểm; đội lâm sàng kiểm định mô hình trước khi triển khai và định kỳ sau đó |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Y tế cao nhất, vì tổn hại là sức khỏe và tính mạng, khó hoặc không sửa lại được. Giáo dục và HR đều ở mức Cao nhưng tổn hại về cơ hội, có thể sửa một phần: điểm Ofqual bị đổi lại sau 4 ngày. | Epic Sepsis Model (Tân — Y tế): 67% ca nhiễm trùng huyết bị bỏ sót; Ofqual (Huy — Giáo dục): 10,3% thí sinh bị hạ tổng từ 3 bậc; iTutorGroup (Linh — HR): hơn 200 ứng viên bị loại tự động |
| Harm nào hay lặp lại? | Opportunity loss (mất cơ hội) lặp lại ở cả HR và Giáo dục; Dignity loss đi kèm ở hai ngành này. Y tế khác: harm chính là Injury (tổn hại thể chất). | Opportunity loss: iTutorGroup, Workday (Linh — HR), Ofqual, Turnitin (Huy — Giáo dục). Injury: Epic Sepsis Model (Tân — Y tế) |
| Layer nào hay bắt đầu lỗi? | Model (hoặc logic quyết định trong hệ thống) xuất hiện ở cả ba ngành, nhưng phần lớn là giả thuyết vì nguồn hiếm khi công bố kiến trúc. UX là lớp lỗi có căn cứ rõ ở Turnitin. | Epic Sepsis Model (Model, giả thuyết), Ofqual (Model, có căn cứ một phần), Turnitin (Model và UX, có căn cứ), iTutorGroup (logic quyết định, giả thuyết), Workday (Model và dữ liệu huấn luyện, giả thuyết) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | Y tế cần chặt nhất: người có chuyên môn xác nhận trước khi hành động, chuyển ngay sang người khi có triệu chứng nguy hiểm, kiểm định mô hình trước khi triển khai. HR và Giáo dục cần người xem lại mọi kết quả AI làm loại hồ sơ hoặc đổi điểm trước khi công bố. | Epic Sepsis Model (Tân — Y tế): triển khai ở hàng trăm bệnh viện dù hiệu năng kém; iTutorGroup (Linh — HR): loại tự động ngay lúc nộp hồ sơ; Ofqual (Huy — Giáo dục): điểm tính được công bố trước khi duyệt các ca lệch |
