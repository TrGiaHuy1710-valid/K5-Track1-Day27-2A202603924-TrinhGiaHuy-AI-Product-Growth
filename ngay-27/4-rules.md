# Trạm 4 · Luật xử lý

Các luật dùng ngưỡng đã chốt ở `3-thresholds.md`. Tất cả số tháng đầu trong dashboard là giả định để luyện cách vận hành; khi có dữ liệu thật, giữ nguyên ngưỡng và thay số đo.

## Luật 1 · L1 — kích hoạt trung tâm
- NẾU: tỷ lệ kích hoạt trung tâm `<50%` (ĐỎ)
- TRONG: 2 tuần liên tiếp
- VÀ: ít nhất 5 trung tâm đã được mời onboarding
- THÌ: sửa luồng onboarding, gọi lại từng trung tâm chưa gửi bài và chạy lại hướng dẫn trong 7 ngày
- KHÔNG THÌ: không tăng ngân sách quảng cáo hoặc ký thêm trung tâm trước khi xác định điểm rơi onboarding

## Luật 2 · L2 — thời gian tới bài đầu tiên ⏹
- NẾU: thời gian trung vị tới bài chấm đầu tiên `>14 ngày` (ĐỎ)
- TRONG: 2 cohort liên tiếp
- VÀ: mỗi cohort có ít nhất 5 trung tâm
- THÌ: tạm dừng mở rộng pilot, chuyển Customer Success sang onboarding 1:1 và đo lại sau 14 ngày
- KHÔNG THÌ: không tuyên bố sản phẩm đã đạt activation chỉ vì khách đã ký hợp đồng

## Luật 3 · O3 — nhận bản nháp không sửa lớn ⏹
- NẾU: tỷ lệ nhận bản nháp không sửa lớn `<75%` (ĐỎ)
- TRONG: 2 tuần liên tiếp
- VÀ: QA đã xem ít nhất 50 bài có giáo viên kiểm tra
- THÌ: dừng gửi nhận xét AI tự động, chuyển 100% bài sang giáo viên duyệt và sửa bộ tiêu chí/prompt trước khi mở lại
- KHÔNG THÌ: không tăng sản lượng bằng cách bỏ bước giáo viên kiểm tra hoặc hạ chuẩn chất lượng

## Luật 4 · O4 — chi phí AI mỗi bài
- NẾU: chi phí AI mỗi bài `>2.200đ` (ĐỎ)
- TRONG: 2 chu kỳ thanh toán liên tiếp
- VÀ: mẫu có ít nhất 500 bài chấm thành công
- THÌ: giới hạn độ dài đầu vào, chuyển tác vụ phù hợp sang model rẻ hơn và rà chi phí gọi lại trong 7 ngày
- KHÔNG THÌ: không giảm thời lượng kiểm tra của giáo viên hoặc tăng giá trước khi biết khoản chi phí nào gây vượt ngưỡng

## Luật 5 · G2 — biên lợi nhuận sau chia đối tác ⏹
- NẾU: biên lợi nhuận gộp sau chia đối tác `<45,0%` (ĐỎ)
- TRONG: 2 tháng liên tiếp
- VÀ: đã đối chiếu doanh thu, chia đối tác và chi phí AI theo cùng một mẫu số
- THÌ: dừng mở rộng kênh đối tác, chạy lại gói giá và chỉ giữ pilot có biên đạt chuẩn
- KHÔNG THÌ: không ký thêm chiết khấu hoặc mở rộng khách dùng nhiều khi mỗi bài đang làm xấu biên

## Guardrail

- Khi đẩy O2 (số bài chấm mỗi trung tâm/tuần) lên, O3 không được xuống dưới **75%** và O4 không được vượt **2.200đ/bài**; nếu một trong hai vi phạm, thay đổi sản lượng không được tính là thắng.
- Không mở rộng dù L1 hoặc O2 xanh nếu O3 đang đỏ hoặc G2 dưới **45,0%**.
