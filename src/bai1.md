# 1.Khái niệm web service

* Web Service: Một phương pháp cho phép các ứng dụng giao tiếp với nhau qua mạng, sử dụng các giao thức và chuẩn mở để
  trao đổi dữ liệu và thực hiện các chức năng.
* Các ứng dụng có thể viết bằng ngôn ngữ khác nhau nhưng vẫn giao tiếp được thông qua:
HTTP
XML
JSON
SOAP
REST
* Ví dụ thực tế:
  * Ví dụ 1: Ứng dụng đặt vé máy bay
  App đặt vé gửi request đến server
  Server trả về:
  danh sách chuyến bay
  giá vé
  thời gian bay

Thông qua REST API/Web Service.

# 2. So sánh SOAP và REST

| Tiêu chí                        | soap                     | REST                  |
|---------------------------------|--------------------------|-----------------------|
| Giao thức truyền tải            | HTTP, SMTP, TCP, FTP,... | Chủ yếu HTTP/HTTPS    |
| Định dạng dữ liệu chính         | Chỉ XML                  | XML, JSON, Text, HTML |
| Trạng thái (stateful/stateless) | có thể là stateful       | stateless             |
| Tính dễ dàng triển khai         | phức tạp hơn             | dễ dàng hơn           |

# 3.Chuyen json sang xml
<sinhvien>
    <maso>SV001</maso>
    <hoten>Nguyễn Văn A</hoten>
    <diem>8.5</diem>
    <diem>7.0</diem>
    <diem>9.0</diem>
</sinhvien>

# 4.
- Ưu điểm 1: Ngắn gọn hơn

JSON ít thẻ đóng mở nên dữ liệu nhẹ hơn XML.

- Ưu điểm 2: Tốc độ xử lý nhanh hơn

JSON dễ parse và truyền tải nhanh hơn.