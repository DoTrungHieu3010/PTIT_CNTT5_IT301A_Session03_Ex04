# Phân tích và thiết kế: bảng doanh số TGDĐ

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
| --- | --- | --- | --- |
| 1 | Cách xem | Cách 1 in theo thứ tự bảng gốc; cách 2 in xếp hạng doanh số giảm dần | Bảng rỗng: Chưa có nhân viên nào. Chọn sai: Lựa chọn không hợp lệ |
| 2 | Thao tác; mã nhân viên; với thao tác 1 thêm doanh số mới | Thao tác 1 cộng doanh số và in Đã cập nhật kèm thông tin nhân viên; thao tác 2 xóa và in Đã xóa cùng số nhân viên còn lại | Không có mã: Lỗi: Không có nhân viên kèm mã. Doanh số sai: Lỗi: Doanh số phải là số nguyên dương. Chọn sai: Lựa chọn không hợp lệ |
| 3 | Không nhập | In dòng Cao nhất và dòng Thấp nhất | Bảng rỗng: Chưa có nhân viên nào |
| 4 | Cách thống kê; với cách 1 thêm ngưỡng KPI | Cách 1 in số nhân viên có doanh số lớn hơn hoặc bằng ngưỡng; cách 2 in doanh số trung bình 1 chữ số thập phân dùng dấu phẩy | Bảng rỗng: Chưa có nhân viên nào. Ngưỡng sai: Lỗi: Ngưỡng KPI phải là số nguyên dương. Chọn sai: Lựa chọn không hợp lệ |
| Menu chính, menu phụ | Lựa chọn chức năng | Chạy chức năng 1 đến 4; chọn 5 in Đã chốt bảng doanh số. Tạm biệt! và thoát | Menu chính sai: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. Menu phụ sai: Lựa chọn không hợp lệ |

## 2. Luồng chương trình

Tạo bảng mẫu gồm 5 nhân viên từ NV01 đến NV05
Lặp lại việc in menu chính và đọc lựa chọn từ 1 đến 5
Chọn 1: nếu bảng rỗng thì thông báo; ngược lại hiện menu phụ để in bảng gốc hoặc in bảng xếp hạng giảm dần
Chọn 2: hiện menu phụ để cộng doanh số đơn mới hoặc xóa nhân viên nghỉ việc; nếu mã hoặc số nhập sai thì báo lỗi và giữ nguyên bảng
Chọn 3: duyệt một lượt tìm người cao nhất và thấp nhất rồi in ra; nếu bảng rỗng thì báo Chưa có nhân viên nào
Chọn 4: nếu bảng rỗng thì thông báo; ngược lại hiện menu phụ để đếm người đạt KPI hoặc tính doanh số trung bình
Chọn 5: in lời chào và dừng vòng lặp. Chọn sai menu chính thì báo lỗi rồi hỏi lại

## 3. Xếp hạng: sort() hay sorted()

-sort(): sắp xếp trực tiếp trên bảng gốc nên làm đổi thứ tự chấm công của danh sách ban đầu, bộ nhớ phụ ít hơn
-sorted(): tạo ra một list mới đã sắp xếp, tốn thêm bộ nhớ phụ O(n) để chứa list mới nhưng giữ nguyên thứ tự của bảng gốc và giữ thứ tự tương đối khi doanh số bằng nhau
-Lựa chọn: dùng sorted() vì yêu cầu bắt buộc không được làm đổi thứ tự bảng gốc dùng để chấm công, đồng thời vẫn đảm bảo hai người bằng doanh số giữ đúng vị trí trước sau

## 4. Cao nhất và thấp nhất trong một lượt

| Cách | Big-O thời gian | Bộ nhớ phụ |
| --- | --- | --- |
| Một lượt duyệt | O(n) | O(1) |
| Sắp xếp rồi lấy đầu, cuối | O(n log n) | O(n) |

Nhận xét: Duyệt một lượt chỉ cần 2 biến lưu người cao nhất và thấp nhất nên nhanh hơn nhiều và không tốn bộ nhớ tạo bảng sao, phù hợp khi chuỗi cửa hàng có hàng trăm nghìn nhân viên
