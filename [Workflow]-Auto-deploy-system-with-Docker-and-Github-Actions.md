Việc deploy trở nên cần thiết khi dự án đến giai đoạn kiểm thử và bắt đầu có người sử dụng. Chúng ta có thể deploy lên server bằng cách thủ công như sau:
- ssh vào server, tải repo lên server bằng git hoặc copy tay
- chuẩn bị các file env cho server
- khởi động database
- run lần lượt từng folder (back-end, front-end, bin)

Lặp lại các bước với mỗi lần deploy. \
Với việc đẩy code lên hàng ngày, team muốn code sẽ được deploy hàng ngày lên server để hôm sau mọi người có thể test được chức năng mới. Với flow deploy thủ công đã có, chỉ cần team áp dụng thêm Docker để đóng gói các services, Github Actions để thực hiện quá trình tự động hoá việc build, deploy là đã có thể tạo 1 flow deploy hàng ngày.

Dưới đây là chi tiết các bước xây dựng workflow:

## Chuẩn bị
- 1 server (lấy sẵn ssh key hoặc username/password)
- Kiến thức cơ bản về Github Actions, Docker


## Workflow



