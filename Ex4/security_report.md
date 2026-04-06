1. XSS là gì? Tại sao <c:out> an toàn hơn ${}?

XSS (Cross-Site Scripting): Là lỗ hổng xảy ra khi ứng dụng web nhận dữ liệu đầu vào độc hại từ người dùng (thường là mã JavaScript) và in trực tiếp ra HTML mà không qua xử lý (escape). Khi nạn nhân mở trang, trình duyệt sẽ hiểu nhầm đó là mã hợp lệ và thực thi nó, dẫn đến lộ cookie, session, hoặc bị điều hướng đến trang lừa đảo.

Tại sao <c:out> an toàn: Mặc định, thẻ <c:out> có thuộc tính escapeXml="true". Nó sẽ tự động mã hóa các ký tự đặc biệt của HTML (như <, >, &, "', "'). Trong khi đó, biểu thức ${}` mặc định sẽ in nguyên văn chuỗi ra ngoài (trừ khi server được cấu hình đặc biệt).

So sánh HTML Output: Với input là <script>alert(1)</script>:

Dùng ${keyword} in ra: <script>alert(1)</script> -> Trình duyệt hiển thị Popup.

Dùng <c:out value="${keyword}"/> in ra: &lt;script&gt;alert(1)&lt;/script&gt; -> Trình duyệt chỉ hiển thị dưới dạng văn bản tĩnh, vô hại.

2. Khác biệt giữa <c:if> và <c:choose>? Nên dùng cái nào cho bài này?

<c:if>: Dùng để kiểm tra một điều kiện đơn lẻ (không có else). Nếu bạn dùng nhiều <c:if>, hệ thống sẽ phải kiểm tra tất cả các điều kiện dù điều kiện trước đó đã đúng.

<c:choose> / <c:when> / <c:otherwise>: Hoạt động giống cấu trúc if - else if - else trong Java. Nó dùng để rẽ nhánh nhiều trường hợp loại trừ lẫn nhau. Nếu một <c:when> khớp, các nhánh dưới sẽ bị bỏ qua.

Lựa chọn cho "Giá vé" và "Vé còn lại": Bắt buộc phải dùng <c:choose>. Lý do là các trạng thái của vé (Hết vé / Sắp hết / Còn nhiều) hoặc giá (Miễn phí / Có phí) là các trạng thái loại trừ lẫn nhau. Dùng <c:choose> sẽ đảm bảo logic chặt chẽ, tối ưu hiệu năng và code dễ đọc hơn.

3. <c:url> giải quyết vấn đề gì?

Tự động thêm Context Path: Khi bạn deploy ứng dụng lên server (VD: Tomcat), ứng dụng có thể không chạy ở thư mục gốc (/) mà nằm ở một sub-path như /ticketing.

Nếu hardcode href="/events/1/book", link sẽ trỏ về localhost:8080/events/1/book -> Lỗi 404.

Nếu dùng <c:url value="/events/1/book"/>, Spring/JSTL sẽ tự động chèn context path vào đầu, biến thành /ticketing/events/1/book -> Chạy đúng ở mọi môi trường.

Ngoài ra, <c:url> còn tự động thêm chuỗi jsessionid vào URL (URL Rewriting) trong trường hợp trình duyệt của người dùng tắt tính năng Cookie, giúp duy trì phiên đăng nhập.