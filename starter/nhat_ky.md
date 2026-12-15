# Nhật ký giữ - sửa - loại bỏ: phần mở rộng "Câu hỏi thường gặp"

Họ tên: Đào Tuấn Đạt
Lớp: CNTT3

Chỉ làm tệp này nếu bạn làm phần mở rộng (mục 6 của đề). Đặt tệp cạnh `index.html`, trong thư mục `starter`.
Mỗi dòng là một đoạn mã do AI viết mà bạn đã soát. Ít nhất 3 dòng, trong đó ít nhất 1 dòng "Sửa" hoặc "Loại bỏ" nếu AI viết điều không hợp phạm vi của buổi (nếu không thấy điều phải sửa, ghi rõ bạn đã kiểm bằng cách nào).
Cột bằng chứng ghi điều công cụ báo hoặc số đo bạn đọc được: tên mục của script, thông báo của trình kiểm W3C, điều thấy ở Thẻ Elements.

| Đoạn mã AI viết | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| Tiêu đề `<h2>Câu hỏi thường gặp</h2>` đặt sau mục "Đăng ký" và trước `<hr>` | Giữ | Cùng cấp mục lớn với "Đăng ký", đúng vị trí đề yêu cầu | Script `kiem_tra.py`: mục "Đúng một h1, cấp tiêu đề không nhảy bậc" và "Dàn ý của trang khớp với đề" đạt |
| Ba cặp `<h3>` câu hỏi và `<p>` câu trả lời bên dưới `<h2>Câu hỏi thường gặp</h2>` | Giữ | Đúng cấp mục con của `<h2>`, chỉ dùng thẻ cơ bản của Session 01, không dùng CSS hay thẻ bố cục ngữ nghĩa (`section`, `details`) | Script `kiem_tra.py`: mục "Chỉ dùng thẻ đã học ở buổi này" và "Không có CSS và JavaScript" đạt |
| Cấu trúc thụt lề 2 khoảng trắng, thẻ đóng đầy đủ cho toàn bộ mục mở rộng | Giữ | Đúng quy ước mã của môn học | Script `kiem_tra.py`: mục "Thẻ mở nào cũng có thẻ đóng, đóng đúng thứ tự" và "Thẻ lồng nhau đúng quan hệ cha con" đạt; W3C Validator: 0 lỗi, 0 cảnh báo (`messages: []`); Trình duyệt 390 px: hiển thị rõ ràng, ảnh hiện đầy đủ |

## Câu lệnh đã gửi cho AI

Chạy kiem_tra.py
