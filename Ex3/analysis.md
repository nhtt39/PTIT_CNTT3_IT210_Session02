1. Tại sao thông báo lỗi đăng nhập phải lưu vào Request Scope mà không phải Session Scope? Điều gì sẽ xảy ra nếu lưu nhầm vào Session?

Lý do dùng Request Scope: Request Scope chỉ tồn tại trong một vòng đời duy nhất (từ lúc client gửi request đăng nhập sai cho đến khi server trả về trang JSP kèm thông báo). Sau khi trang tải xong, dữ liệu này tự hủy. Điều này đúng với bản chất của thông báo lỗi: chỉ cần hiện một lần.

Hậu quả nếu dùng Session Scope: Session tồn tại xuyên suốt phiên làm việc. Nếu lưu lỗi vào Session, thông báo lỗi sẽ "dính rết" ở đó. Trừ khi bạn chủ động xóa nó bằng code (session.removeAttribute()), người dùng dù có tải lại trang (F5) hay quay lại sau đó vẫn sẽ thấy dòng chữ "Sai mật khẩu" hiển thị, gây trải nghiệm rất tệ (bug UI).

2. Tại sao totalViewCount phải lưu vào Application Scope? Nếu lưu vào Session Scope thì sao?

Application Scope: Đây là vùng nhớ dùng chung cho toàn bộ ứng dụng và tất cả người dùng. Vì nghiệp vụ yêu cầu đếm tổng số đơn hàng được xem trên toàn hệ thống, chúng ta bắt buộc phải lưu ở đây để mọi nhân viên đều đọc và cập nhật chung một biến.

Hậu quả nếu dùng Session Scope: Session là vùng nhớ riêng biệt của từng người dùng. Nếu lưu biến đếm vào đây, nhân viên A xem 5 lần sẽ thấy số 5, nhân viên B vừa đăng nhập xem 1 lần sẽ thấy số 1. Bộ đếm lúc này biến thành "lượt xem của cá nhân" chứ không còn là của toàn hệ thống nữa.

3. Race Condition là gì và tại sao đoạn code trên gây lỗi? Đề xuất cách phòng tránh:

Race Condition (Điều kiện tranh dò): Là hiện tượng xảy ra khi nhiều luồng (threads) cùng đọc và ghi vào một vùng dữ liệu dùng chung (application scope) tại cùng một thời điểm, dẫn đến kết quả cuối cùng bị sai lệch do các luồng "ghi đè" lên nhau.

Giải thích lỗi: Đoạn code trên thực hiện 3 bước tách biệt: Đọc (Read) -> Tăng (Modify) -> Ghi (Write). Nếu Nhân viên A và B cùng truy cập một lúc, cả hai có thể cùng Đọc được giá trị là 1, cùng tăng lên 2, và cùng Ghi vào là 2. Lẽ ra tổng phải là 3, nhưng do Race Condition, nó bị kẹt ở 2.

Đề xuất cách phòng tránh: Sử dụng khối đồng bộ synchronized khóa đối tượng ServletContext (Application scope) để đảm bảo tại một thời điểm chỉ có 1 request được phép thực hiện chuỗi Đọc-Tăng-Ghi này.