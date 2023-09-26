# 1. Khảo sát hiện trạng 
## 1.1 Hiện trạng tổ chức 
- Chủ quán: Chịu trách nhiệm quản lý quán về mọi mặt.
- Nhân viên: Chịu trách nhiệm quản lý bàn, tiếp nhận đơn hàng, xem menu và xác định doanh thu cá nhân trước khi kết thúc phiên làm việc. 
## 1.2 Hiện trạng nghiệp vụ
- Nghiệp vụ Quản lý bàn
- Nghiệp vụ Quản lý menu
- Nghiệp vụ Quản lý nhân viên
- Nghiệp vụ Quản lý hóa đơn
- Nghiệp vụ Quản lý khách hàng
- Nghiệp vụ Lập báo cáo thống kê.
- Nghiệp vụ Quản lý nhập nguyên liệu.
## 1.3 Hiện trạng tin học 
- Quán có trang bị máy tính để bàn.
- Chủ quán và nhân viên đều biết sử dụng máy tính.

# 2. Danh sách các yêu cầu phần mềm
## 2.1 Các yêu cầu thực tế ban đầu của từng nhóm đối tượng
### 2.1.1 Yêu cầu chung
+ Hệ thống phải đảm bảo việc lưu trữ, truy xuất các thông tin một cách nhất quán, nhanh chóng và có độ chính xác cao. 
+ Giao diện thân thiện với người dùng. Dễ sử dụng và tương tác.
### 2.1.2 Đối với chủ quán cafe
+ Chủ quán muốn quản lý tất cả các hoạt động trong quán.
+ Chủ quán sẽ quản lý các nhân viên và thông tin của họ cũng như cấp tài khoản cho nhân viên sử dụng hệ thống.
+ Quản lý bàn thay đổi các thông số đối với bàn.
+ Quản lý các đồ uống trong quán. 
+ Quản lý việc nhập các nguyên liệu vào quán.
+ Biết được doanh thu theo thời gian nhằm quản lý tình hình kinh doanh của quán.
### 2.1.3 Đối với người làm trong thư viện
+ Nhận đơn hàng:
  + Có thể xem và nhận đơn hàng từ khách hàng.
  + Có quyền thêm món vào đơn hàng và thực hiện.
+ Quản lý bàn:
  + Có thể thay đổi trạng thái của các bàn (được sử dụng, đang trống, đang dọn dẹp).
  + Cập nhật thông tin về tình trạng của bàn.
+ Xem menu:
  + Xem danh sách các món ăn và đồ uống trên menu.
+ Báo cáo tình hình: Có thể tạo báo cáo về tình hình làm việc khi kết thúc phiên làm việc.
### Từ các yêu cầu trên. Thông qua các phân tích và tìm hiểu rút ra một số yêu cầu như sau
## 2.2 Yêu cầu nghiệp vụ
### 2.2.1 Đối với chủ quán

### 2.2.2 Đối với nhân viên 

### 2.2.3 Các yêu cầu chung: Người dùng quản lý tài khoản cá nhân để thực hiện một số nghiệp vụ sau
- Đăng nhập vào ứng dụng.
- Thực hiện đổi mật khẩu sau khi đăng nhập thành công
- Quên mật khẩu
## 2.3 Yêu cầu chất lượng
### 2.3.1 Yêu cầu tiến hóa
- Thay đổi số lượng bàn trong quán
- Thay đổi trạng thái tài khoản của nhân viên
### 2.3.2 Yêu cầu tương thích
- Biểu đồ thể hiện các món có số lượng bán ra - doanh thu cao trong quán. 
- Biểu đồ doanh thu của quán theo thời gian **Xuất ra file excel** 
## 2.4 Yêu cầu hệ thống
### 2.4.1 Yêu cầu bảo mật
Hệ thống mặc định chia người sử dụng hệ thống thành hai nhóm người dùng: Quản lý và nhân viên thu ngân. Mỗi nhóm người dùng sẽ có các quyền hạn sau
|Chức năng|Quản lý|Nhân viên thu ngân|
|-|-|-|
|Quản lý bàn |x |x |
|Quản lý đồ uống|x|x|
|Tạo hóa đơn|x|x|
|Quản lý khách hàng|x|x|
|Quản lý nhập hàng|x||
|Quản lý báo cáo|x||
|Quản lý người dùng và phân quyền|x||
|Thay đổi quy định trong hệ thống|x||
### 2.4.2 Yêu cầu an toàn
- Không cho phép xóa nhóm người dùng đang có người dùng
- Không cho phép xóa người dùng "admin"
- Không cho phép phân quyền và quản lý người dùng đối với các nhóm người dùng không được cấp quyền.
