Virtualization 

### ẢO HÓA LÀ GÌ ? ### 
Ảo hóa sử dụng phần mềm mô phỏng chức năng phần cứng để tạo ra một hệ thống ảo. Thực tiễn này cho phép các tổ chức CNTT vận hành nhiều hệ điều hành, nhiều hệ thống ảo và các ứng dụng khác nhau trên một máy chủ duy nhất. Các lợi ích của ảo hóa bao gồm hiệu quả cao hơn và tính kinh tế theo quy mô. Ảo hóa là việc tạo ra phiên bản ảo – chứ không phải thực – của một thứ gì đó. Chẳng hạn như hệ điều hành (OS), máy chủ, thiết bị lưu trữ hoặc tài nguyên mạng. Ảo hóa hệ điều hành là việc sử dụng phần mềm để cho phép một phần cứng chạy nhiều hình ảnh hệ điều hành cùng một lúc.

![image](https://github.com/ducnorth2712/Virtualization/assets/112828799/fb022214-b48c-4808-9c1e-bcebc953814c)

Ảo hóa mô tả một công nghệ trong đó ứng dụng, hệ điều hành khách (client OS) hoặc bộ lưu trữ dữ liệu được trừu tượng hóa khỏi phần cứng hoặc phần mềm cơ bản thực sự. Công dụng chính của công nghệ ảo hóa là ảo hóa máy chủ, sử dụng một lớp phần mềm – được gọi là siêu giám sát ([hypervisor]) – để mô phỏng phần cứng bên dưới. Hypervisor là một chương trình phần mềm mã nguồn mở chịu trách nhiệm quản lý các tương tác cấp thấp xảy ra giữa các máy ảo (VM – Virtual machine) và phần cứng vật lý. Nói cách khác, hypervisor cho phép tạo, thực thi và quản lý đồng thời các máy ảo khác nhau trong một môi trường vật lý.

Mặc dù hiệu suất của hệ thống ảo này không bằng hiệu suất của hệ điều hành chạy trên phần cứng thực, nhưng khái niệm ảo hóa hoạt động vì hầu hết các hệ điều hành khách và ứng dụng không cần sử dụng toàn bộ phần cứng bên dưới. Điều này cho phép linh hoạt hơn, kiểm soát và cách ly bằng cách loại bỏ sự phụ thuộc vào một nền tảng phần cứng nhất định. Mặc dù ban đầu có nghĩa là ảo hóa máy chủ, nhưng khái niệm ảo hóa đã lan rộng đến các ứng dụng, mạng, dữ liệu và máy tính để bàn.

![image](https://github.com/ducnorth2712/Virtualization/assets/112828799/5582b04f-0234-49c8-8d53-46c9e090e16d)

Môi trường ảo thường được gọi là máy khách hoặc máy ảo. Máy ảo – VM – hoạt động giống như một tệp dữ liệu duy nhất có thể được chuyển từ máy tính này sang máy tính khác và được mở trên cả hai; nó được mong đợi sẽ thực hiện theo cùng một cách trên mọi máy tính.

### CÁC LOẠI ẢO HÓA ### 

# Ảo hóa mạng
Ảo hóa mạng là phương pháp kết hợp các tài nguyên có sẵn trong mạng bằng cách chia băng thông khả dụng thành các kênh, mỗi kênh độc lập với các kênh khác và có thể được gán – hoặc chỉ định lại – cho một máy chủ hoặc thiết bị cụ thể trong thời gian thực.

Ý tưởng là ảo hóa che giấu sự phức tạp thực sự của mạng bằng cách tách nó thành các phần có thể quản lý được, giống như ổ cứng được phân vùng giúp bạn dễ dàng quản lý các tệp của mình hơn.

# Ảo hóa bộ nhớ

Ảo hóa bộ nhớ là tập hợp bộ nhớ vật lý từ nhiều thiết bị lưu trữ mạng thành một thiết bị lưu trữ duy nhất được quản lý từ bảng điều khiển trung tâm. Ảo hóa lưu trữ thường được sử dụng trong các mạng khu vực lưu trữ.

# Ảo hóa máy chủ

Ảo hóa máy chủ (ảo hóa server) là việc che giấu tài nguyên máy chủ – bao gồm số lượng và danh tính của từng máy chủ vật lý, bộ xử lý và hệ điều hành – khỏi người dùng máy chủ. Mục đích là giúp người dùng không phải hiểu và quản lý các chi tiết phức tạp của tài nguyên máy chủ trong khi tăng cường chia sẻ và sử dụng tài nguyên cũng như duy trì khả năng mở rộng sau này.

# Ảo hóa dữ liệu

Ảo hóa dữ liệu là trừu tượng hóa các chi tiết kỹ thuật truyền thống của dữ liệu và quản lý dữ liệu, chẳng hạn như vị trí, hiệu suất hoặc định dạng, có lợi cho quyền truy cập rộng hơn và khả năng phục hồi cao hơn gắn liền với nhu cầu kinh doanh.

# Ảo hóa máy tính để bàn

Ảo hóa máy tính để bàn là ảo hóa tải máy trạm thay vì máy chủ. Điều này cho phép người dùng truy cập máy tính để bàn từ xa, thường sử dụng một thin client tại bàn làm việc. Vì máy trạm về cơ bản đang chạy trong một máy chủ trung tâm dữ liệu, nên việc truy cập vào nó có thể an toàn hơn và di động hơn. Giấy phép hệ điều hành vẫn cần được tính đến như cơ sở hạ tầng.

# Ảo hóa ứng dụng

Ảo hóa ứng dụng là trừu tượng hóa lớp ứng dụng khỏi hệ điều hành. Bằng cách này, ứng dụng có thể chạy ở dạng đóng gói mà không bị phụ thuộc vào hệ điều hành bên dưới. Điều này có thể cho phép một ứng dụng Windows chạy trên Linux và ngược lại, ngoài việc tăng thêm mức độ cô lập.
