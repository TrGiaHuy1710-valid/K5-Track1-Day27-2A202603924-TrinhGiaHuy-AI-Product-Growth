# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Sản phẩm được chọn từ Day24; các số kinh tế dẫn về file `CS9_Workshop.xlsx` của Day24.

## Ba câu hỏi

- Ai trả tiền: Trung tâm ngoại ngữ trả tiền cho ChấmNhanh theo gói tháng (gói cơ sở 3.900.000đ/tháng cho 600 bài, bài vượt 5.500đ/bài); một đối tác phân phối có thể nhận phần chia doanh thu.
- Ai dùng: Giáo viên/trợ giảng và quản lý học vụ của trung tâm mở sản phẩm để gửi bài, xem điểm và nhận xét; họ không nhất thiết là người ký hợp đồng.
- Chạm người dùng cuối: Có trung gian là trung tâm và giáo viên; ChấmNhanh chạm học viên cuối qua bài viết được chấm và nhận xét trả về trong quy trình học của trung tâm, nhưng học viên không trực tiếp thanh toán.

## Câu chốt loại

- Loại: **B2B2C**
- Câu chốt: **Chúng tôi là B2B2C vì trung tâm ngoại ngữ trả tiền, giáo viên/trợ giảng là người dùng vận hành, và ChấmNhanh chạm học viên cuối qua điểm cùng nhận xét trên bài viết do trung tâm giao.**

## Bộ chỉ số của mô hình: đo được hay chưa

Các chỉ số dưới đây là bộ điều hành được chọn cho ChấmNhanh; số đo tháng đầu trong Dashboard là giả định và phải thay bằng log thật khi pilot.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Kích hoạt trung tâm trong 14 ngày | Chưa đo được, làm được trong 2 tuần | Cần CRM/biên bản onboarding: trung tâm đã gửi ít nhất 1 bài chấm thật trong 14 ngày đầu / trung tâm ký pilot. |
| Thời gian tới bài chấm đầu tiên | Chưa đo được, làm được trong 2 tuần | Cần timestamp ký hợp đồng, đào tạo và bài đầu tiên được chấm. |
| Tỷ lệ giáo viên hoạt động hằng tuần | Chưa đo được, làm được trong 2 tuần | Cần log tài khoản giáo viên có ít nhất một bài gửi hoặc xem kết quả mỗi tuần. |
| Số bài chấm mỗi trung tâm hoạt động mỗi tuần | Chưa đo được, làm được trong 2 tuần | Cần log job chấm thành công, chia cho số trung tâm có hoạt động trong tuần. |
| Tỷ lệ nhận bản nháp AI không cần sửa lớn | Chưa đo được, làm được trong 2 tuần | Cần nút/nhãn `accept` hoặc bản sửa của giáo viên trên từng bài chấm. |
| Chi phí AI mỗi bài chấm | Đo được hôm nay | Khối 1 Day24, sheet 1 B21–B24: tổng chi phí mỗi việc 1.619đ; tách tiền gọi AI 769đ/bài. |
| Tỷ lệ trung tâm còn hoạt động sau 30 ngày | Chưa đo được, làm được trong 2 tuần | Cần CRM và log sử dụng theo cohort 30 ngày. |
| Biên lợi nhuận gộp sau chia đối tác | Đo được hôm nay | Khối 1 Day24, sheet 2 và sheet 4: biên cơ sở 68,9%; biên sau chia đối tác được ghi ở bài định giá. |
