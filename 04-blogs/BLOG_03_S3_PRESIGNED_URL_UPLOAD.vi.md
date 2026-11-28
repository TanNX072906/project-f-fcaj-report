---
title: "Blog 4: Upload file thẳng lên S3 bằng Pre-signed URL — Backend còn phải làm gì?"
date: 2026-11-28
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

# Upload file thẳng lên S3 bằng Pre-signed URL: Backend còn phải làm gì?

Khi thiết kế tính năng lưu trữ tài liệu cho **Project F — hệ thống hỗ trợ quản lý sự kiện câu lạc bộ**, mình gặp một câu hỏi khá quen thuộc: file có cần đi qua Spring Boot rồi mới được đưa lên S3 không?

Ứng dụng có những tệp như tài liệu kế hoạch, ảnh hóa đơn và ấn phẩm sự kiện. Nếu backend chủ yếu nhận file rồi chuyển tiếp sang kho lưu trữ, mình muốn tìm hiểu một hướng khác: để trình duyệt upload trực tiếp lên **Amazon S3**, còn backend quản lý quyền và nghiệp vụ.

Bài viết chia sẻ luồng thiết kế đó và những điểm cần chú ý khi áp dụng **S3 Pre-signed URL**. Các bước xác nhận, kiểm tra nội dung và dọn file được trình bày như yêu cầu thiết kế; bài không khẳng định toàn bộ các bước đã được triển khai hoặc có kết quả benchmark thực tế.

> 📌 **Link bài viết gốc:** [Xem bài đăng trên AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj) *(Lưu ý: Bài viết được đăng tải trong Group cộng đồng nội bộ First Cloud AI Journey)*

![Ảnh chụp màn hình bài viết đã đăng trên Group](../images/3-blogs/blog3/blog3-post.png)

---

### 1. Vì sao cân nhắc upload trực tiếp lên S3?

Luồng dễ hình dung nhất là:

```text
Frontend → Backend nhận file → Amazon S3
```

Cách này vẫn phù hợp khi backend cần xử lý dữ liệu ngay trong lúc tiếp nhận. Nhưng nếu nhiệm vụ chủ yếu là lưu file, mình có thể tách việc truyền nội dung nhị phân khỏi API nghiệp vụ:

```text
Frontend xin URL từ Backend
    → Frontend upload trực tiếp lên S3
    → Backend xác nhận và lưu thông tin tài liệu
```

Backend không phải tiếp nhận toàn bộ nội dung file trong luồng direct upload này. Đổi lại, ứng dụng phải quản lý rõ quyền upload, thời hạn URL và trạng thái của file sau khi tải lên. Đây là một lựa chọn kiến trúc cần cân nhắc theo nhu cầu, không phải bằng chứng rằng mọi hệ thống đều sẽ nhanh hơn hoặc rẻ hơn.

---

### 2. Đặt luồng upload vào bối cảnh Project F

![Luồng upload S3 bằng Pre-signed URL: browser xin URL từ EC2, upload trực tiếp lên S3, xác nhận file và lưu metadata vào RDS](../images/4-blogs/blog3/s3-presigned-upload-flow.png)

*Sơ đồ minh họa riêng cho bài blog, đánh số theo bảy bước bên dưới. EC2 được dùng làm ví dụ nơi chạy backend Spring Boot; đây không phải sơ đồ triển khai tổng thể của Project F. Với backend chạy trên ECS Fargate, nguyên tắc upload trực tiếp vẫn tương tự nhưng ứng dụng sử dụng IAM Task Role thay cho EC2 Instance Profile.*

Các thành phần liên quan đến bài toán upload:

| Thành phần | Vai trò trong luồng |
| :--- | :--- |
| **Frontend / Browser** | Chọn file, xin quyền upload, gửi file và hiển thị kết quả. |
| **Amazon EC2 — Spring Boot (ví dụ trong hình)** | Chạy backend để kiểm tra quyền, tạo object key, ký URL và xử lý xác nhận. |
| **IAM Role / EC2 Instance Profile** | Cấp quyền AWS phù hợp cho backend minh họa trên EC2, không cần hardcode access key. |
| **Amazon S3 — Application files** | Nhận và lưu nội dung file trong bucket private. |
| **Amazon RDS for PostgreSQL** | Lưu metadata và quan hệ giữa file với tài liệu, hóa đơn hoặc sự kiện. |

**CloudFront và bucket frontend** phục vụ giao diện. Chúng không phải nơi backend “gửi yêu cầu cấp Pre-signed URL”. Việc ký URL được thực hiện tại backend bằng AWS SDK với credential và quyền của ứng dụng.

---

### 3. Một lần upload diễn ra như thế nào?

Pre-signed URL cho phép thực hiện một thao tác cụ thể trên một object S3 trong thời gian giới hạn. Ví dụ, backend ký URL cho `PutObject`, rồi frontend dùng HTTP `PUT` để gửi file. Người dùng không cần giữ AWS Access Key hay Secret Key trên trình duyệt.

Luồng chính có thể chia thành bảy bước:

| Bước | Thao tác | Mục đích |
| :--- | :--- | :--- |
| **1** | Frontend xin URL, gửi thông tin file và ngữ cảnh sự kiện. | Backend kiểm tra người dùng có được thêm file vào đúng sự kiện hay không. |
| **2** | Backend tạo object key và trả URL ký sẵn. | Xác định nơi lưu và cấp quyền upload có thời hạn. Có thể lưu phiên `PENDING` trước khi trả URL. |
| **3** | Frontend `PUT` file trực tiếp lên S3. | Nội dung file không đi qua backend để được chuyển tiếp. |
| **4** | Sau khi PUT thành công, frontend gọi API xác nhận. | Báo cho ứng dụng biết lần upload nào đã hoàn tất. |
| **5** | Backend tra phiên và kiểm tra object bằng `HeadObject`. | Đối chiếu sự tồn tại, kích thước và metadata với thông tin dự kiến. |
| **6** | Backend lưu tham chiếu tài liệu vào RDS nếu hợp lệ. | Gắn object key với đúng dữ liệu nghiệp vụ. |
| **7** | Backend trả kết quả cho frontend. | Hiển thị trạng thái đã ghi nhận hoặc bước xử lý tiếp theo. |

Tên gốc có thể lưu riêng để hiển thị. Với object key, backend nên tự tạo giá trị để tránh phụ thuộc vào tên người dùng đặt, chẳng hạn:

```text
pending-uploads/{eventId}/{uploadId}/document.pdf
```

Đường dẫn trên chỉ là ví dụ thiết kế, không phải yêu cầu phải dùng đúng cấu trúc này. API xác nhận cũng nên xử lý được việc gọi lại mà không tạo hai tài liệu cho cùng một lần upload.

---

### 4. File đi thẳng lên S3, backend vẫn chịu trách nhiệm gì?

#### 4.1. Kiểm tra quyền trước khi ký URL

Backend cần xác định ai đang upload, file thuộc sự kiện nào và sự kiện có còn cho chỉnh sửa không. Kiểm tra giới hạn loại file và kích thước khai báo giúp phát hiện sớm yêu cầu không hợp lệ, nhưng chưa chứng minh file được gửi thực tế đúng với khai báo.

#### 4.2. Phân biệt “đã upload” và “đã lưu tài liệu”

Người dùng có thể upload thành công rồi đóng tab trước bước xác nhận. File đã nằm trên S3 nhưng chưa có tài liệu nghiệp vụ nào tham chiếu đến nó. Vì vậy, cần đối soát phiên quá hạn và dọn file không được sử dụng.

Nếu ứng dụng cần kiểm tra định dạng hoặc quét mã độc, nên có trạng thái `PROCESSING` trước khi cho phép sử dụng. `HeadObject` lấy metadata, không đọc và xác nhận toàn bộ nội dung file an toàn.

#### 4.3. Bảo vệ URL và bản file được chấp nhận

Pre-signed URL **không mặc định dùng một lần**. URL có thể được sử dụng lại khi còn hiệu lực; thời hạn thực tế còn bị giới hạn bởi credential dùng để ký. Không nên chia sẻ URL tùy tiện hoặc ghi đầy đủ URL vào log.

Đặc biệt, cập nhật `READY` trong database không tự vô hiệu hóa URL upload cũ. Nếu cần bảo đảm file đã được duyệt không bị thay đổi, thiết kế phải chốt phiên bản object cụ thể hoặc chuyển bản được chấp nhận sang vị trí mà URL cũ không ghi được.

#### 4.4. Kiểm tra riêng quyền download

Được thêm hóa đơn không có nghĩa là được đọc mọi hóa đơn trong hệ thống. Backend vẫn cần kiểm tra quyền với tài liệu cụ thể trước khi cấp URL tải xuống.

---

### 5. Checklist áp dụng vào đồ án

1. **Bucket private:** Giữ S3 Block Public Access; cấp quyền cần thiết cho IAM role của backend.
2. **Object key do backend quản lý:** Gắn mỗi lần upload với người dùng và dữ liệu nghiệp vụ tương ứng.
3. **URL có thời hạn phù hợp:** Frontend gửi đúng method và các header được yêu cầu khi ký URL.
4. **CORS cho browser:** Chỉ cấu hình origin, method và header cần thiết. CORS không thay thế phân quyền.
5. **Xác nhận sau upload:** Đối chiếu object thực tế; không chỉ tin thông báo thành công từ frontend.
6. **Vòng đời file rõ ràng:** Xử lý việc xác nhận lặp, upload bỏ dở và tách file tạm khỏi tài liệu đang sử dụng trước khi áp dụng quy tắc dọn dẹp.

Ba tình huống đáng thử là: upload xong rồi đóng tab, gọi API xác nhận hai lần và dùng lại URL upload cũ. Những phép thử này giúp nhìn rõ vòng đời tài liệu hơn việc chỉ thử một lần upload thành công.

---

### 6. Điều mình rút ra

**Pre-signed URL thay đổi đường đi của file; quyền truy cập và việc công nhận file vẫn thuộc trách nhiệm của ứng dụng.**

Với bài toán tài liệu trong Project F, điều đáng học không chỉ là gọi SDK để lấy URL, mà là thiết kế đủ luồng từ lúc người dùng chọn file cho đến khi file được gắn vào đúng tài liệu. Cách này cũng có thể dùng để phân tích các bài toán upload CV, bài tập, hồ sơ hoặc ảnh chứng từ.

Mọi người thường dùng API xác nhận từ frontend hay sự kiện S3 để xử lý tiếp sau upload? Với file đã upload nhưng người dùng bỏ dở, mọi người đang xử lý như thế nào?

---

### Tài liệu tham khảo

- [AWS — Uploading objects with presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html)
- [AWS — Download and upload objects with presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)
- [AWS — HeadObject API](https://docs.aws.amazon.com/AmazonS3/latest/API/API_HeadObject.html)
- [AWS — Configuring cross-origin resource sharing (CORS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/enabling-cors-examples.html)
- [AWS — IAM roles for Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html)
- [AWS — Amazon ECS task IAM role](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html)

#AWS #AWSStudyGroup #AmazonS3 #PresignedURL #SpringBoot #CloudSecurity
