### Các thành phần giao diện

- Giao diện chính của Ambinity được chia làm 2 phần : Side Menu ( Menu bên tay trái) và phần nội dung

#### Side menu

- Giao diện Side Menu bao gồm Các menu chính ở trên và bên dưới là Danh sách các Hiệu ứng (Profile)

##### Phần Menu chính:

![Screenshot 2025-05-15 at 17 31 35](https://github.com/user-attachments/assets/160f56b8-e7dc-4a90-a4f7-13801a396a35)


*   Dashboard là giao diện ban đầu khi mở App, bao gồm một danh sách các hiệu ứng được cập nhật từ Ambinity Store, người dùng có thể nhấn tải về ngay ở giao diện này. Để xem tất cả các hiệu ứng trên Store, vui lòng chọn "See All" hoặc truy cập "Ambinity Store".
*   Devices là giao diện hiển thị tất cả các thiết bị đã và đang kết nối, Các thiết bị đang kết nối sẽ có dòng chữ "Connected" bên dưới, nếu thiết bị có vấn đề về kết nối hoặc đã bị rút ra, dòng chữ này sẽ chuyển thành "Disconnected". Click vào từng thẻ của thiết bị để cài đặt các vấn đề liên quan đến phần cứng của thiết bị.
*   Store là nơi người dùng có thể tải về các profile chia theo từng danh mục, các profile đã tải về sẽ có dòng chữ "Installed" ở góc phải bên dưới.
*   Layout có nhiệm vụ hiển thị vị trí mặc định của các thiết bị theo không gian thực, các vị trí này mang tính tương đối và người dùng có thể điều chỉnh theo ý muốn hoặc thay đổi toàn bộ cấu hình thiết bị. Vị trí này rất quan trọng khi đồng bộ hiệu ứng toàn hệ thống.
*   Settings chứa các cài đặt của App, phần này sẽ thay đổi theo từng hệ điều hành.


##### Phần Danh sách hiệu ứng

![Screenshot 2025-05-15 at 17 31 44](https://github.com/user-attachments/assets/d5491bf1-d6de-467d-9060-30ac1da0d89f)


*   Danh sách hiệu ứng được hiển thị theo dạng cây thư mục, đứng trên cùng là các hạng mục "Category" ví dụ như Default, Download...
*   Người dùng có thể thêm các hạng mục để chứa các profile có cùng đặc tính.
*   Tất cả các profile tải về từ Aminity Store sẽ được lưu ở hạng mục Download.
*   Để mở rộng hoặc thu hẹp hiển thị hạng mục, click vào tên hoặc biểu tượng mũi tên bên cạnh hạng mục.
*   Mỗi một Profile sẽ có Tên, Biểu tượng và các nút điều khiển, ví dụ như Play là để chạy hoặc pause là để dừng hiệu ứng.
*   Để cài đặt chi tiết proifle, người dùng chọn vào tên của proifle đó để truy cập giao diện chỉnh sửa.


#### Phần Giao diện chính
   Giao diện chính của App sẽ hiển thị theo đối tượng được chọn ở Side Menu

![Screenshot 2025-05-15 at 17 34 34](https://github.com/user-attachments/assets/7002dded-11f5-4da2-9c84-7c13553fca56)


### Cài đặt Vị trí và Cấu hình thiết bị

#### Vị trí thiết bị
*   Vị trí thiết bị là một bản đồ dựa trên vị trí thực tế của thiết bị LED có thể thay đổi được. Vị trí này sẽ ảnh hưởng trực tiếp đến việc hiển thị các hiệu ứng đang chạy. 
*   Di chuyển vị trí các thiết bị ra ngoài vùng hiệu ứng sẽ làm cho LED trên các thiết bị không sáng
*   Vùng nét đứt màu xanh bên ngoài là vùng giới hạng vị trí, bạn có thể sửa lại vùng giới hạng trong cài đặt App, mặc định là 1000*500px. Không nên và không cần thiết di chuyển thiết bị ra ngoài phạm vi này
*   Mỗi thiết bị được hỗ trợ sẽ hiển thị hình ảnh ở trên màn hình
*   Để chỉnh sửa Thứ tự LED cũng như hình dạng thực tế, click vào từng thiết bị để mở ra tùy chọn ở bên tay phải


https://github.com/user-attachments/assets/8ed5099f-0b03-4297-84e3-159f15e82441


#### Cấu hình thiết bị và thứ tự LED

### Hiệu ứng - Lighting Profile

*  Hiệu ứng là phần quan trọng nhất trong App Ambinity, mọi hình ảnh hiển thị truyền ra LED đều dựa trên việc tổng hợp (render) các hiệu ứng
*  Hiệu ứng là một model có chứa các vùng hiệu ứng con ( gọi là Lighting Zone), mỗi vùng này có kích thước và vị trí cài đặt sẵn và chỉ có thể chỉnh sửa khi dừng lại

![Screenshot 2025-05-15 at 17 40 04](https://github.com/user-attachments/assets/764597cc-7229-495a-bf91-30e2138fcb95)


*  Khi hiệu ứng chạy, mỗi vùng hiệu ứng dựa vào các thông số và màu sắc đã cài đặt sẽ tổng hợp ra một bức ảnh(bitmap) với độ phân giải chính là kích thước đã được cài đặt ( mặc định là 1000*500px), từng thiết bị ở trên bản đồ sẽ sao chép màu sắc tức thời đúng theo vị trí của nó và gửi ra LED, với tần số lấy mẫu là 60fps

![Screenshot 2025-05-15 at 17 41 11](https://github.com/user-attachments/assets/1bd4885b-7a45-45db-8481-14b699842137)
   
   `Ví dụ về một vùng hiệu ứng đang tổng hợp riêng dành cho dây nguồn Ambino Neon`

### Vùng hiệu ứng - Lighting Zone

* Lighting Zone trong App Ambinity là một Model có nhiệm vụ hiển thị (paint) lên bức ảnh bitmap dựa theo thời gian và toạ độ

* Mỗi Lighting Zone gắn với một Lighting Engine, Lighting Engine sẽ quy định Lighting Zone hiển thị cái gì

Dưới đây là một ví dụ về Lighting Zone

![Screenshot 2025-05-15 at 17 43 47](https://github.com/user-attachments/assets/3b1966f4-f6f5-4599-aa41-d837618ce124)

_**`Zone được chọn sẽ có viền là nét đứt và overlay như hình, bảng điều chỉnh sẽ hiện ra bên tay phải, tương tự như Figma hay Photoshop`**_

![Screenshot 2025-05-15 at 17 44 05](https://github.com/user-attachments/assets/1cb0eee3-0a18-42ff-bea0-4b0b9c126215) 

_**`Đây là số lượng màu hiện tại Lighting Zone này sử dụng, tuỳ theo loại Color Engine mà Bảng điều chỉnh này sẽ hiển thị khác nhau`**_




![Screenshot 2025-05-15 at 17 44 13](https://github.com/user-attachments/assets/0454146e-0c25-453e-93ea-dc61ceffa9ea) 

_**`Đây là các tuỳ chọn nâng cao hơn về chuyển động của màu sắc trong zone này`**_



#### Lighting Engine
 Lighting Engine có 3 loại ở thời điểm hiện tại

 SelfGeneratedColorEngine: Lấy dữ liệu màu sắc và chuyển động được cài đặt sẵn sau đó tự tổng hợp và render, dữ liệu màu có thể nhận vào là 1 hoặc 128 màu tối đa, nếu số màu là 1, LED sẽ hiển thị màu tĩnh, nếu số màu lớn hơn 1, màu sẽ bắt đầu chuyển động

![Screenshot 2025-05-15 at 17 51 50](https://github.com/user-attachments/assets/36269b73-8d03-448a-8829-23625f20a0fe)

ScreenCaptureEngine: Lấy dữ liệu màu sắc từ Màn hình, đây là core engine của Ambilight

![Screenshot 2025-05-15 at 17 52 21](https://github.com/user-attachments/assets/a3b48975-6f45-4162-8f7a-0d553c7a3e2e)

AnimationEngine: lấy dữ liệu màu sắc từ một LottieAnimation hoặc Gif

![Screenshot 2025-05-15 at 17 52 45](https://github.com/user-attachments/assets/199e5d4b-2a80-4693-b49d-b1009e1ea3a8)


**_`Thiết bị trùng với vị trí của Lighting Zone sẽ hiển thị màu sắc của zone đó, như vậy cùng 1 profile, người dùng có thể phối hợp các kiểu sáng khác nhau và thay đổi bằng 1 click, thậm chí cùng 1 đoạn LED trên một thiết bị, có thể hiển thị 2 loại khác nhau, chẳng hạn đối với LED cạnh bàn, Phần chính giữa có thể sáng theo màn hình, 2 phần còn lại 2 bên có thể sáng theo dải màu...`_**
