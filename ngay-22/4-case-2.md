# 4 · Case study 2 — Workday: hệ thống gợi ý ứng viên bị kiện vì phân biệt tuổi (Mobley v. Workday)

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Workday, Inc. · nền tảng tuyển dụng Workday Recruiting, gồm hệ thống gợi ý ứng viên bằng AI, công cụ Candidate Skills Match (CSM) và Workday Assessment Connector (WAC) |
| 2. Thời gian, địa điểm / bối cảnh | Vụ kiện nộp ngày 21/02/2023 tại Tòa án Liên bang quận Bắc California (Mỹ); lệnh cho phép khởi kiện tập thể sơ bộ ngày 16/05/2025 · nhiều doanh nghiệp thuê Workday để thu thập và sàng lọc hồ sơ ứng viên |
| 3. AI được dùng để làm gì | Theo cáo buộc, hệ thống AI của Workday chấm điểm, sắp xếp, xếp hạng hoặc sàng lọc ứng viên rồi gửi kết quả cho nhà tuyển dụng; CSM so khớp kỹ năng trong hồ sơ với tin tuyển dụng và báo kết quả là "strong, good, fair, low, pending, unable to score" |
| 4. Vấn đề hoặc sự kiện đáng chú ý | **Cáo buộc, chưa có phán quyết về nội dung:** nguyên đơn Derek Mobley và 4 người cùng tham gia kiện, tất cả trên 40 tuổi, nói họ nộp hàng trăm hồ sơ qua Workday và gần như lần nào cũng bị từ chối mà không được phỏng vấn, và cho rằng hệ thống AI phân biệt đối xử theo tuổi. Tòa chỉ quyết định cho phép thông báo mở rộng nhóm nguyên đơn (preliminary collective certification) cho khiếu nại về tuổi. |
| 5. Số liệu có nguồn | Mobley nói từ 2017 đã nộp hơn 100 vị trí tại các công ty dùng tính năng sàng lọc của Workday và bị từ chối ở tất cả [1] <br> 4 nguyên đơn tham gia thêm, đều trên 40 tuổi, mỗi người nói đã nộp "hundreds" hồ sơ và bị từ chối gần như mọi lần [1] <br> Nhóm được cho phép thông báo: tất cả người từ 40 tuổi trở lên, từ 24/09/2020 đến nay, đã nộp hồ sơ qua nền tảng của Workday và bị từ chối "employment recommendations" [1] <br> Workday suy đoán nhóm này có thể lên tới "hundreds of millions" người; tòa ghi nhận đây là suy đoán của Workday [1] |
| 6. Nguồn | [1] Mobley v. Workday, Inc., Case 3:23-cv-00770-RFL, Order Granting Preliminary Collective Certification (Dkt. 128), Judge Rita F. Lin, Tòa án Liên bang quận Bắc California, 16/05/2025 · https://storage.courtlistener.com/recap/gov.uscourts.cand.408645/gov.uscourts.cand.408645.128.0.pdf · docket: https://www.courtlistener.com/docket/66831340/mobley-v-workday-inc/ (truy cập 08/12/2026) |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận (lệnh của tòa [1]):** tòa cho phép nhóm khởi kiện tập thể sơ bộ cho khiếu nại tuổi, dựa trên việc Mobley "đã nêu đủ" về một chính sách chung là dùng hệ thống gợi ý AI để chấm, sắp xếp, xếp hạng hoặc sàng lọc ứng viên; tòa nói rõ đây là bước sơ bộ và Workday sau đó có thể đề nghị bỏ nhóm. Các điều khác ở mục 5 là lời cáo buộc và lời khai của nguyên đơn mà tòa thuật lại. <br> **Nhận định của tôi:** nếu nhà tuyển dụng chỉ nhận danh sách đã được AI xếp hạng thì họ không thấy ứng viên nào đã bị đẩy xuống; đây là suy luận từ cáo buộc, lệnh nêu rằng mức độ các nhà tuyển dụng dựa vào gợi ý khác nhau. Một vụ kiện được cho phép tiếp tục không chứng minh hệ thống phân biệt. <br> **Chưa có bằng chứng:** hệ thống thực sự lệch theo tuổi (tòa chưa phán nội dung); Workday dùng dữ liệu huấn luyện nào; có bao nhiêu người bị ảnh hưởng; tôi chưa kiểm diễn biến sau 16/05/2025 của vụ kiện dù docket có cập nhật tới 12/2026. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Hồ sơ ứng viên được nộp qua nền tảng Workday và hệ thống AI chấm điểm, sắp xếp hoặc sàng lọc **trước khi** nhà tuyển dụng quyết định; ứng viên có thể nhận email từ chối tự động [1] |
| 2. Stakeholder bị ảnh hưởng | Ứng viên từ 40 tuổi trở lên (kể cả người không biết hồ sơ bị chấm bằng AI); nhà tuyển dụng là khách hàng của Workday; Workday; nhân viên HR dùng nền tảng |
| 3. Failure mode | Thiên lệch (bias / fairness) theo tuổi. Căn cứ: đây là **cáo buộc** của nguyên đơn mà tòa thuật lại, và tòa cho phép khiếu nại tiếp tục theo hướng tác động bất lợi [1]; chưa có phán quyết nội dung. |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu. Giả thuyết: Model và dữ liệu huấn luyện, vì nguyên đơn cáo buộc công cụ được thiết kế phản ánh thiên kiến của nhà tuyển dụng và dùng dữ liệu huấn luyện lệch, và WAC cáo buộc học từ việc nhà tuyển dụng ít chọn một số nhóm [1]. Workday nói WAC chỉ là cầu nối tới AI bên thứ ba, không kèm bằng chứng (theo lệnh [1]). |
| 5. Harm xảy ra là gì? | **Ứng viên từ 40 tuổi:** bị từ chối nhiều lần, mất cơ hội phỏng vấn (cáo buộc của 5 nguyên đơn [1], chưa được tòa xác nhận). **Nhà tuyển dụng:** nguy cơ dùng công cụ lệch mà không biết; nguồn không nói ai bị kiện thêm. **Workday:** phải đối mặt vụ kiện tập thể (đã xảy ra [1]). |
| 6. Harm lens | Opportunity loss (mất cơ hội việc làm) · Dignity loss |
| 7. Severity | Cao nếu cáo buộc đúng: nguyên đơn nói bị từ chối "almost every time without an interview" [1]. Chưa được tòa xác nhận. |
| 8. Scale | Chưa đủ dữ liệu để đánh giá. Nguồn chỉ có 5 nguyên đơn nêu tên và suy đoán "hundreds of millions" của Workday, không phải số liệu đã kiểm [1]. |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá. Nguồn chỉ có lời cáo buộc của từng nguyên đơn (Mobley hơn 100 hồ sơ từ 2017 đều bị từ chối) [1], không phải tần suất của cả hệ thống. |
| 11. Vì sao? | Severity theo lời cáo buộc trong lệnh của tòa [1], có ghi rõ chưa được xác nhận. Scale, Probability, Frequency không chấm được vì lệnh của tòa chỉ ở giai đoạn sơ bộ, không công bố số hồ sơ, tỷ lệ từ chối theo nhóm tuổi hay số người bị ảnh hưởng. |
