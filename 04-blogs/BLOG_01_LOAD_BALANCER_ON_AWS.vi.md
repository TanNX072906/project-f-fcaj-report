---
title: "Blog 1: Hành trình đưa hệ thống lên AWS — Từ HTTP, HTTPS không cần domain đến 3 cách làm Load Balancer"
date: 2026-11-29
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

# Hành trình đưa hệ thống lên AWS: Từ HTTP, HTTPS không cần domain đến 3 cách làm Load Balancer

Mình có một hệ thống nhỏ gồm frontend (FE) và backend (BE). Bài này kể lại hành trình mình đem nó lên AWS: từ bản chạy được bằng HTTP thuần, sang bật HTTPS mà không tốn đồng nào mua domain, rồi loay hoay thử qua 3 cách làm Load Balancer để chịu tải cho nhiều server. Cứ đụng đâu gỡ đó, vấp cái gì thì sửa cái nấy.

> 📌 **Link bài viết gốc:** [Xem bài đăng trên AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj) *(Lưu ý: Bài viết được đăng tải trong Group cộng đồng nội bộ First Cloud AI Journey)*

![Ảnh chụp màn hình bài viết đã đăng trên Group](../images/4-blogs/blog1/blog1-post.png)

---

### 1. Giai đoạn 1: Chạy được trước đã (S3 + EC2 qua HTTP thuần)

Bản đầu tiên mình làm theo kiểu đơn giản nhất có thể: build FE thành file tĩnh rồi ném lên **Amazon S3**, bật tính năng *Static website hosting* cho nó phát ra một đường link HTTP. Dưới BE thì dựng một con **EC2** trong VPC, mở cổng `8080` trong Security Group, rồi cấu hình FE gọi thẳng vào `http://<IP-EC2>:8080`.

Mọi thứ chạy ngon ơ vì cả hai đầu đều là HTTP. Nhưng đem đi khoe hay dùng thật thì hơi cấn: trình duyệt gắn mác **Not Secure** đỏ lòm ngay thanh địa chỉ, chưa kể nhiều tính năng trình duyệt đời mới (như copy clipboard, camera, geolocation...) sẽ khóa thẳng tay nếu trang không có HTTPS.

---

### 2. Giai đoạn 2: Bật HTTPS mà không cần mua domain bằng CloudFront

Muốn có HTTPS trên AWS bằng chứng chỉ miễn phí (ACM) thì bắt buộc phải có tên miền riêng để xác minh quyền sở hữu. Đang lúc chưa muốn mua domain, mình nhớ ra **Amazon CloudFront** cấp sẵn đuôi `dxxxx.cloudfront.net` có hỗ trợ HTTPS mặc định.

Thế là mình dựng ngay 1 CloudFront Distribution để gánh cả FE lẫn BE:
- **Origin 1 (S3):** Tắt static website hosting, khóa public bucket lại, chỉ cho CloudFront đọc qua **Origin Access Control (OAC)**.
- **Origin 2 (EC2):** Trỏ về Public DNS của EC2 ở cổng `8080` (giao thức HTTP).
- **Chia luồng (Behaviors):** Request nào có dạng `/api/*` thì đẩy xuống EC2 và tắt cache (`CachingDisabled`); còn lại (`Default *`) thì đẩy vào S3 để lấy giao diện.

Kết quả cực kỳ gọn: cả web lẫn API dùng chung một tên miền `https://dxxxx.cloudfront.net`, và trang web đã có ổ khóa màu xanh.

---

### 3. Giai đoạn 3: Thử nghiệm 3 cách làm Load Balancer cho Backend

Sau đó, mình muốn scale BE lên 2 con EC2 để chia tải và dự phòng lỡ một con lăn ra chết. Lúc này bài toán đặt ra là: CloudFront chỉ trỏ được về một điểm vào (Origin) cố định cho `/api/*`, vậy làm sao điều phối request đều sang 2 con EC2?

Mình đã thử lần lượt qua 3 cách, từ "chữa cháy" ở client cho đến dùng hàng managed của AWS.

#### Cách 1: Chia tải bằng code ở Frontend (Client-Side Round-Robin)
Ý tưởng đầu tiên lóe lên trong đầu là: việc gì phải dựng thêm server chia tải cho tốn tiền, cứ ném danh sách URL của cả 2 con BE vào file `.env` của FE, viết một hàm xoay vòng gọi lần lượt từng con là xong.

Nhưng vừa bắt tay vào làm thì vấp ngay 3 vấn đề:
1. Muốn FE (đang chạy HTTPS) gọi được vào 2 con EC2 mới thì lại phải tạo thêm 2 cái CloudFront bọc HTTPS cho từng con — vừa cồng kềnh vừa lộ hết danh sách endpoint BE ra ngoài code client.
2. Trình duyệt lại dính bài toán **CORS** vì gọi chéo domain.
3. Khó chịu nhất là nếu một con EC2 chết bất đắc kỳ tử, FE không hề hay biết và vẫn hồn nhiên chia 50% lượng request của người dùng đâm đầu vào server chết đó.

Mình dẹp ý tưởng này ngay trong vòng một nốt nhạc.

![Cách 1: Chia tải trực tiếp ở Frontend (Client-Side Round-Robin)](../images/4-blogs/blog1/image1.jpg)

#### Cách 2: Tự dựng Nginx làm Reverse Proxy / Load Balancer trên EC2
Bỏ hướng chia tải ở FE, mình gom việc điều phối về tầng BE. Mình dựng thêm một con EC2 nhỏ chạy **Nginx** làm cổng trung gian, CloudFront sẽ chỉ trỏ `/api/*` vào duy nhất con Nginx này, rồi Nginx mới chia tải vào 2 con BE nằm ở subnet bên trong.

Cấu hình Nginx mình viết khá gọn:

```nginx
upstream backend {
    server 10.0.1.10:8080 max_fails=2 fail_timeout=10s;
    server 10.0.2.20:8080 max_fails=2 fail_timeout=10s;
}

server {
    listen 80;
    location / {
        proxy_pass http://backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $http_x_forwarded_proto;
        proxy_next_upstream error timeout http_502 http_503;
    }
}
```

Test thử với Nginx 1.24 thấy chạy rất mượt: mình thử tắt đột ngột một con BE, bắn liên tục 10 request vẫn trả về `200` đều tăm tắp; bật lại sau 10 giây (`fail_timeout`) thì node đó tự động quay lại vòng xoay, các header gốc như `X-Forwarded-Proto` cũng được giữ nguyên.

![Cách 2: Tự dựng EC2 chạy Nginx làm Reverse Proxy / Load Balancer](../images/4-blogs/blog1/image2.jpg)

Dùng một lúc thì mình nhận ra mô hình này vẫn còn cấn:
- **Health check bị động:** Bản Nginx open-source chỉ biết node chết khi có request thật của người dùng đâm vào và bị lỗi, chứ không tự ping trước để né.
- **Single Point of Failure (SPOF):** Toàn bộ hệ thống phụ thuộc vào một con EC2 Nginx duy nhất. Nó mà treo hoặc quá tải là cả hệ thống sập theo, chưa kể mình lại phải tự lo chuyện vá lỗi OS, gia hạn cấu hình cho nó.

#### Cách 3: Chuyển sang AWS Application Load Balancer (ALB)
Để giải quyết triệt để hai điểm yếu của Nginx tự dựng, mình quyết định thay con EC2 Nginx bằng **AWS Application Load Balancer (ALB)**. Chuyển sang ALB thấy nhẹ đầu hẳn:
- **Active health check:** ALB tự động ping định kỳ vào endpoint `/health` của từng con BE. Con nào phản hồi chậm hoặc lỗi là bị gạch tên khỏi danh sách nhận tải ngay lập tức trước khi người dùng kịp nhận ra.
- **Managed & Multi-AZ:** AWS tự quản lý, tự phân tán ALB qua nhiều Availability Zone (AZ) và tự co giãn theo lượng truy cập, không còn cảnh nơm nớp lo sập một con server trung gian.
- **Bảo mật chặt hơn:** Security Group của 2 con EC2 BE chỉ cần mở cổng `8080` cho duy nhất Security Group của ALB (`sg-alb`), chặn đứng mọi truy cập trực tiếp từ bên ngoài.

![Cách 3: Sử dụng AWS Application Load Balancer (ALB) kết hợp CloudFront](../images/4-blogs/blog1/image3.jpg)

---

### 4. Checklist 6 bước dựng lại kiến trúc chuẩn (CloudFront + S3 + ALB)

Nếu bạn muốn tự dựng lại kiến trúc cuối cùng này (giả sử BE chạy cổng `8080` và có endpoint `/health` trả về `200` không cần auth), đây là checklist các bước mình đã làm để tránh lỗi vặt:

1. **Security Group:** Tạo `sg-alb` mở cổng `80` cho `0.0.0.0/0`; tạo `sg-ec2` mở cổng `8080` với Source chỉ định là `sg-alb`.
2. **EC2 (2 instances):** Dựng 2 con ở 2 AZ khác nhau, gắn `sg-ec2`. Nhớ cấu hình app lắng nghe ở `0.0.0.0:8080` (đừng để `127.0.0.1` kẻo ALB không gọi tới được).
3. **Target Group:** Tạo Target Group kiểu *Instances*, giao thức HTTP cổng `8080`, health check đường dẫn `/health` (kỳ vọng mã `200`), sau đó đăng ký 2 con EC2 vào. Lúc mới tạo nó báo *Unused* là bình thường.
4. **ALB:** Tạo ALB loại *internet-facing*, chọn tối thiểu 2 AZ kèm 2 public subnet tương ứng, gắn `sg-alb`, cấu hình Listener HTTP cổng `80` trỏ về Target Group trên. Đợi vài phút ALB chuyển *Active* là 2 con EC2 sẽ lên *Healthy*.
   - *Mẹo debug:* Nếu báo *Request timed out* thì kiểm tra lại Security Group hoặc `0.0.0.0`; *Connection refused* là app chưa chạy/sai cổng; `401/403/404` là sai đường dẫn `/health`.
5. **S3 Bucket:** Tạo bucket, giữ nguyên *Block all public access = ON* (không tắt). Upload toàn bộ file build của FE lên.
6. **CloudFront (1 Distribution duy nhất):**
   - **Origin 1 (S3):** Trỏ về S3 bucket, chọn **Origin Access Control (OAC)** và nhớ bấm *Copy policy* dán ngược lại vào Bucket Policy của S3. Đặt *Default root object* là `index.html`. Nếu dùng SPA (React/Vue Router), vào tab *Error pages* map lỗi `403` và `404` về `/index.html` trả mã `200` để bấm F5 không bị lỗi trang.
   - **Origin 2 (ALB):** Trỏ về DNS của ALB, chọn giao thức *HTTP only* ở cổng `80` (đừng chọn HTTPS ở chặng này vì ALB chưa có chứng chỉ SSL, dễ bị lỗi `502/504`).
   - **Behaviors:** Tạo behavior `/api/*` trỏ về Origin ALB (bật đủ HTTP methods, Cache policy = `CachingDisabled`, Origin request policy = `AllViewer`), Behavior `Default (*)` giữ về S3, cả hai đều *Redirect HTTP to HTTPS*.
   - *Lưu ý path:* CloudFront forward nguyên `/api/xxx` xuống ALB nên cần cấu hình BE lắng nghe dưới prefix `/api` hoặc dùng CloudFront Function để cắt bỏ `/api`. Kiểm tra bằng cách mở `https://dxxxx.cloudfront.net/api/health` $\rightarrow$ trả `200` là hoàn tất.

---

### 5. Những giới hạn thực tế & Bài toán chi phí

#### Giới hạn cần lưu ý
- **Chưa mã hóa End-to-End:** Chặng từ người dùng tới CloudFront là HTTPS, nhưng chặng nội bộ từ CloudFront xuống ALB vẫn đi qua HTTP cổng `80`. Muốn mã hóa kín cả hai chặng, bạn vẫn phải mua domain để xin chứng chỉ ACM gắn vào ALB.
- **Tên miền mặc định:** Đuôi `.cloudfront.net` không có tính thương hiệu, đôi khi còn bị một số mạng công ty chặn nhầm, và cũng không dùng để cấu hình gửi email từ domain riêng được.
- **Điểm nghẽn Database:** Hai con `t3.micro` gánh code BE thì ổn, nhưng khi lượng truy cập tăng thật sự thì Database mới là chỗ nghẽn đầu tiên.

#### Ước tính chi phí (Region Sydney — chạy 24/7, 730 giờ/tháng)
- **Đặt EC2 ở Public Subnet (không dùng NAT Gateway):** Tốn khoảng **~$54/tháng** (gồm 2 EC2 `t3.micro` ~$19.27, ổ cứng EBS `2×8GB` ~$1.54, ALB cố định ~$18.40 + LCU ~$0.40, và phí Public IPv4 ~$14.60).
- **Đặt EC2 ở Private Subnet + dựng NAT Gateway:** Đội lên khoảng **~$94/tháng** (riêng NAT Gateway đã ngốn tầm ~$43/tháng).
- **S3 dung lượng nhỏ và CloudFront:** Nằm gọn trong gói Free Tier.

> ⚠️ **Lưu ý dọn dẹp tài nguyên:** Đặt sẵn AWS Budget alert để tránh phát sinh chi phí ngoài ý muốn. Khi xóa tài nguyên nhớ làm theo đúng thứ tự: **Disable rồi Delete CloudFront $\rightarrow$ Empty rồi Delete S3 $\rightarrow$ ALB $\rightarrow$ Target Group $\rightarrow$ EC2 $\rightarrow$ Security Group** (xóa `sg-ec2` trước `sg-alb` vì chúng đang tham chiếu lẫn nhau).

---

### 6. Tổng kết: Chọn cách nào cho phù hợp?

| Phương án | Ưu điểm | Nhược điểm | Phù hợp khi nào |
| :--- | :--- | :--- | :--- |
| **Cách 1: FE Round-Robin** | Nhanh gọn, không tốn thêm chi phí server trung gian. | Lộ danh sách endpoint ở client, dính CORS, không tự loại được node chết. | Test tư duy Client-Side Load Balancing hoặc làm PoC chạy thử cực nhanh. |
| **Cách 2: EC2 chạy Nginx** | Kiểm soát cấu hình sâu, tiết kiệm ~$18–20/tháng phí cố định của ALB. | Dễ thành điểm chết duy nhất (SPOF), health check bị động, tự lo vận hành server. | Môi trường dev/staging, đồ án ít người hoặc thực hành Linux & Reverse Proxy. |
| **Cách 3: CloudFront + ALB** | Chịu tải tốt, active health check, chạy Multi-AZ và gom FE/BE về chung 1 domain HTTPS. | Chi phí duy trì hàng tháng cao hơn, nhiều bước cấu hình ban đầu. | Bảo vệ đồ án tốt nghiệp hoặc làm quen kiến trúc thực tế trước khi lên Production. |

Từ một hệ thống chạy HTTP đơn sơ ban đầu đến lúc dựng được cụm đa AZ có HTTPS hoàn chỉnh, mỗi lần gặp lỗi lại là một lần mình hiểu sâu hơn cách trình duyệt kiểm tra bảo mật và cách một Load Balancer thực sự bảo vệ hệ thống phía sau.

---

### Tài liệu tham khảo

**Tài liệu kỹ thuật:**
- [Cấu hình CloudFront Origin Access Control (OAC) cho S3](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [Điều hướng nhiều Origin theo Path Pattern (`/api/*`) trên CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/distribution-web-values-specify.html#DownloadDistValuesPathPattern)
- [Cấu hình Target Group & Active Health Check cho ALB](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)
- [Cấu hình Nginx Reverse Proxy & Upstream Failover](https://nginx.org/en/docs/http/ngx_http_upstream_module.html)

**Tham khảo chi phí AWS:**
- [AWS Pricing Calculator](https://calculator.aws/)
- [Amazon VPC Pricing (Public IPv4 & NAT Gateway)](https://aws.amazon.com/vpc/pricing/)
- [Elastic Load Balancing Pricing (ALB & LCU)](https://aws.amazon.com/elasticloadbalancing/pricing/)
- [Amazon CloudFront Pricing](https://aws.amazon.com/cloudfront/pricing/)
- [Amazon S3 Pricing](https://aws.amazon.com/s3/pricing/)
- [Amazon EBS Pricing](https://aws.amazon.com/ebs/pricing/)