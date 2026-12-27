# LocalBuddy · Bảng giao việc cho sáu thành viên

Căn cứ phân công là LocalBuddy_FR_NFR_BR_Final.docx (Phụ lục C, D), ma trận docs/UC_TRACE.md, biên bản phỏng vấn, báo cáo toàn văn và ba tập đặc tả UC. Dùng TV1–TV6 để nhóm điền tên. Các gói xếp từ dễ đến khó; mỗi UC có một người chủ trì.

## 1. Phỏng vấn, yêu cầu và đặc tả

| Chủ trì | Người cần hỏi và vấn đề cần chốt | Phạm vi yêu cầu và đặc tả phải bàn giao |
|---|---|---|
| TV2 · G02 · Tìm và chọn Guide | Tourist chọn Guide theo tiêu chí nào? Guide mở hoặc sửa ca có đơn chờ ra sao? | UC.07–11. FR 2.1–2.2, 3.1–3.3; BR-02, BR-04; NFR 1.1. Hồ sơ công khai, giá, lịch rảnh, tìm/lọc và xem chi tiết. |
| TV1 · G01 · Tài khoản và xét CV | Hỏi Tourist, Guide và Admin về hai xác nhận lúc đăng ký, quyền trước/sau duyệt và minh chứng nào đủ để công nhận kinh nghiệm. | UC.01–06. FR 1.1–1.5, 8.2; BR-01; NFR 2.1–2.3. Đăng ký, đăng nhập, khóa/mở tài khoản, nộp và duyệt lại hồ sơ. Phân biệt CV riêng tư và hồ sơ công khai. |
| TV3 · G03 · Đặt lịch và thực hiện tour | Hỏi Tourist và Guide về thông tin cần khi đặt, thời hạn phản hồi, xử lý trùng lịch và xác nhận kết thúc. | UC.12–13, 15–18. FR 4.1–4.3, 4.6–4.7, 5.1–5.3; BR-04, BR-05, BR-08, BR-10; NFR 1.2, 3.2, 3.4. Đặc tả vòng đời đơn và thông báo hai bên. |
| TV6 · G06 · Ví và tài chính | Hỏi Guide và Admin tài chính về số dư khả dụng, tiền mặt đã nhận, giữ tiền khi rút và thời điểm ghi nhận phí. | UC.22–23, 28–29. FR 5.6–5.7, 8.3–8.4; BR-09, BR-13; NFR 4.2. Ví, lệnh rút, báo cáo và cấu hình phí. |
| TV5 · G05 · Hủy và tranh chấp | Hỏi hai bên cùng Admin về mức hoàn/phạt, bằng chứng khiếu nại, thời hạn bổ sung và căn cứ phân xử. | UC.19, 24–25, 27. FR 5.4, 6.1–6.4, 8.1 phần khiếu nại; BR-06, BR-07, BR-12. Bàn giao bảng quyết định theo bên hủy, thời điểm, tình trạng cọc và kết luận tranh chấp. |
| TV4 · G04 · Thanh toán và đánh giá | Hỏi khách, Guide và người đối soát về cọc 30% qua SePay, trả 70% qua SePay/tiền mặt, giao dịch chưa rõ và điều kiện đánh giá. | UC.14, 20–21, 26. FR 4.4–4.5, 5.5, 7.1–7.2, 8.1 phần đối soát; BR-03, BR-11, BR-13 và điều kiện đánh giá ở BR-09; NFR 1.3, 3.3. Ghi riêng trạng thái tour và trạng thái tiền. |

Mỗi người bàn giao câu hỏi, biên bản, bảng nhu cầu trực tiếp/suy ra và liên kết từng nhu cầu với FR/NFR/BR, UC và mã ca kiểm thử. Dùng lại bằng chứng phỏng vấn Tourist và Guide trong hồ sơ; đánh dấu câu hỏi mới cần Admin hoặc người đối soát xác nhận. Tiêu chí CV có ít nhất một kinh nghiệm kèm thời gian, địa điểm, vai trò, công việc và minh chứng là đề xuất cần xác nhận.

## 2. Sơ đồ, thiết kế và kiểm thử

Mỗi người nộp BPMN cho quy trình thuộc gói, UCD theo đúng dải UC trên và Activity Diagram cho tình huống trọng tâm dưới đây. Với BPMN, ghi nhận quy trình hiện tại (AS-IS) từ phỏng vấn và vẽ quy trình đề xuất (TO-BE). Mỗi đặc tả UC có tác nhân, điều kiện trước/sau, luồng chính, luồng thay thế và ngoại lệ.

| Gói | BPMN và tác nhân UCD | Activity / Sequence Diagram | Dữ liệu, giao diện và kiểm thử nghiệm thu |
|---|---|---|---|
| G02 | Mở lịch → tìm → lọc → chọn Guide. Tác nhân: Guide, Tourist. | Activity và Sequence UC.08 khi sửa lịch đã có yêu cầu đặt. | Hồ sơ công khai, ca rảnh, danh mục; màn hình lịch và bộ lọc. Thử ca chồng, ca chỉ rảnh một phần, Guide chưa duyệt và tìm kiếm theo NFR 1.1. |
| G01 | Đăng ký → nộp CV → Admin duyệt/bổ sung/từ chối. Tác nhân: Tourist, Guide, Admin. | Activity và Sequence UC.05 khi yêu cầu bổ sung rồi duyệt. | Ma trận quyền, tài khoản, hai bản ghi chấp thuận, CV và minh chứng; form đăng ký và trang xét hồ sơ. Thử bốn tổ hợp hai ô, nộp lại CV và truy cập sai quyền. |
| G03 | Gửi yêu cầu → phản hồi → nhận kết quả cọc → đi tour → xác nhận hoàn thành. Tác nhân: Tourist, Guide. | Activity và Sequence UC.12; sơ đồ trạng thái Booking dùng chung. | Đơn, lịch giữ, thỏa thuận và thông báo; form đặt và trang theo dõi. Thử hai đơn cùng giờ, Guide hết hạn phản hồi và yêu cầu hoàn thành trước giờ kết thúc. |
| G06 | Ghi thu nhập → yêu cầu rút → duyệt → ghi đã chuyển. Tác nhân: Guide, Admin. | Activity UC.23; Sequence xử lý yêu cầu rút và ghi ví. | Ví, giao dịch ví, phí và lệnh rút; màn hình ví và báo cáo. Thử hai lệnh rút liên tiếp, đổi phí sau khi tạo đơn và so số dư hai phương thức thanh toán. |
| G05 | Hai BPMN: hủy và phân bổ cọc; khiếu nại và phán quyết. Tác nhân: Tourist, Guide, Admin. | Activity UC.24, UC.27; Sequence xác nhận hủy khi cọc còn chờ đối chiếu. | Phiếu hủy, khiếu nại, bằng chứng, phán quyết; màn hình xem trước hoàn/phạt. Thử đúng mốc 24/48 giờ, Guide hủy và khiếu nại đang mở. |
| G04 | Thu cọc → nhận kết quả tour → thu 70% → quyết toán → đánh giá. Tác nhân: Tourist, Guide, SePay; Admin phối hợp khi đối soát. | Activity UC.14, UC.20 với nhánh tiền mặt dẫn tới UC.21; Sequence thông báo giao dịch SePay. | Khoản thu, mã giao dịch, đánh giá; QR, xác nhận tiền mặt, form sao/bình luận. Thử sai mã, sai tiền, thông báo lặp, Guide chưa nhận đủ tiền và gửi đánh giá lần hai. |

## 3. Ghép bài và nghiệm thu chung

| Đầu mối đề xuất | Phần tổng hợp ngoài gói cá nhân |
|---|---|
| TV1 | Ghép danh mục tác nhân, UCD tổng và ma trận quyền. |
| TV2 | Ghép prototype Figma; thống nhất các trường, trạng thái rỗng/lỗi giữa màn hình. |
| TV3 | Ghép BPMN tổng và thống nhất trạng thái Booking giữa các gói. |
| TV4 | Thống nhất mã khoản cọc/số còn lại và trạng thái thanh toán; thay các hình VNPay/OTP cũ bằng luồng SePay trong báo cáo và demo. |
| TV5 | Ghép ma trận truy vết yêu cầu → UC → sơ đồ → ca kiểm thử và rà ngoại lệ toàn hệ thống. |
| TV6 | Tổng hợp các phần dữ liệu do từng gói nộp thành Class Diagram, ERD, lược đồ CSDL và từ điển dữ liệu. |

Hai ca nghiệm thu xuyên gói dùng cùng đơn 1.000.000 đồng, phí 12%. G01 duyệt Guide, G02 mở ca, G03 tạo đơn, G04 nhận cọc 300.000 đồng, G03 xác nhận tour hoàn thành. Nếu thu 700.000 đồng qua SePay, G06 ghi ví 880.000 đồng. Nếu Guide nhận 700.000 đồng tiền mặt, G06 ghi ví 180.000 đồng. Cả hai chỉ mở đánh giá khi đơn đồng thời COMPLETED và PAID. Kiểm thêm nhánh G05: Guide hủy đơn đã cọc trước giờ hẹn thì hoàn đủ cọc và giải phóng ca.
