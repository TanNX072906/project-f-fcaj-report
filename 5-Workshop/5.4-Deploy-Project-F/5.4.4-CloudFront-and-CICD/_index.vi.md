---
title: "CloudFront, WAF và GitHub Actions CI/CD"
weight: 4
chapter: false
pre: "<b>5.4.4. </b>"
---

Trong bước cuối cùng của phần triển khai, chúng ta sẽ tạo lớp bảo vệ biên **AWS WAF**, thiết lập mạng phân phối **Amazon CloudFront** hợp nhất cả giao diện S3 (`Default (*)`) và Backend ALB (`/api/*`) dưới một tên miền HTTPS duy nhất, rồi bấm **`Run workflow`** trên bản Fork GitHub để tự động đẩy toàn bộ ứng dụng lên AWS.

---

## Bước 1: Tạo CloudFront Function (`project-f-spa-rewrite`) cho định tuyến React SPA

Khi người dùng bấm tải lại trang ở một đường dẫn sâu như `/events` hoặc `/members`, S3 không có file vật lý tên là `/events`. Thay vì dùng *Custom Error Pages 403/404* (sẽ làm hỏng mã lỗi JSON của API `/api/*`), chúng ta dùng một **CloudFront Function** gọn nhẹ để chuyển các đường dẫn giao diện về `/index.html`:

1. Trên thanh tìm kiếm **AWS Console**, bạn gõ **`CloudFront`** và mở dịch vụ **Amazon CloudFront**.

![Tìm kiếm và mở dịch vụ CloudFront](/images/5-Workshop/5.4-deploy/4.4.2.1-cf-search.png)

2. Ở menu bên trái, bạn chọn **`Functions`** → bấm nút **`Create function`**:
   - **Name**: Điền `project-f-spa-rewrite`
   - **Runtime**: Chọn **`cloudfront-js-2.0`**.
   - Bấm **`Create function`**.

![Chọn Functions ở menu bên trái và bấm Create function](/images/5-Workshop/5.4-deploy/4.4.2.2-cf-functions-create.png)

![Tạo mới CloudFront Function project-f-spa-rewrite thành công](/images/5-Workshop/5.4-deploy/4.4.2.3-cf-function-created.png)

3. Tại tab **`Build`**, bạn xóa đoạn code mẫu trong ô **Function code** và dán đoạn code dưới đây vào, rồi bấm nút **`Save changes`**:

```javascript
function handler(event) {
    var request = event.request;
    var uri = request.uri;

    if (!uri.startsWith('/api/') && !uri.includes('.')) {
        request.uri = '/index.html';
    }

    return request;
}
```

![Dán mã nguồn project-f-spa-rewrite và bấm Save changes](/images/5-Workshop/5.4-deploy/4.4.2.4-cf-function-code-saved.png)

4. Chuyển sang tab **`Publish`** (nằm ngay cạnh tab *Test*) và bấm nút **`Publish function`**.

![Chuyển sang tab Publish và bấm Publish function](/images/5-Workshop/5.4-deploy/4.4.2.5-cf-function-publish.png)

---

## Bước 2: Tạo CloudFront Distribution với 2 Origins (S3 Web + ALB API)

### 2.1. Tạo Distribution kết nối Origin thứ nhất (S3 Frontend qua OAC)

1. Ở menu bên trái của **CloudFront**, chọn **`Distributions`** → bấm nút **`Create distribution`**.

![Chọn Distributions và bấm Create distribution](/images/5-Workshop/5.4-deploy/4.4.2.6-cf-distributions-create.png)

2. **Step 1 — Choose a plan**: Chọn **`Pay as you go`** → bấm **`Next`**.

![Chọn gói Pay as you go trên CloudFront](/images/5-Workshop/5.4-deploy/4.4.2.7-cf-choose-plan.jpg)

3. **Step 2 — Get started**:
   - **Distribution name**: Điền `project-f-cloudfront`
   - **Description - *optional***: Điền `Project F CloudFront Distribution`
   - **Distribution type**: Giữ **`Single website configuration`** → bấm **`Next`**.

![Điền Distribution name là project-f-cloudfront và bấm Next](/images/5-Workshop/5.4-deploy/4.4.2.8-cf-get-started.png)

4. **Step 3 — Specify origin**:
   - **Origin type**: Chọn **`Amazon S3`**.
   - **S3 origin**: Bấm `Browse S3` chọn bucket giao diện web **`project-f-fcode-web-<ten-ban>.s3.ap-southeast-1.amazonaws.com`**.

![Chọn Origin type là Amazon S3 và trỏ về bucket S3 Frontend](/images/5-Workshop/5.4-deploy/4.4.2.9-cf-specify-origin.png)

   - **Settings**: Giữ tích **`Allow private S3 bucket access to CloudFront - Recommended`** (CloudFront tự tạo OAC và tự cập nhật S3 Bucket Policy), giữ **`Use recommended origin settings`** và **`Use recommended cache settings tailored to serving S3 content`** → bấm **`Next`**.

![Giữ nguyên cấu hình Settings mặc định cho S3 Origin và bấm Next](/images/5-Workshop/5.4-deploy/4.4.2.10-cf-origin-settings.png)

5. **Step 4 — Enable security**:
   - Chọn tạm **`Do not enable security protections`** *(chúng ta sẽ tạo `project-f-waf` và gắn trực tiếp vào Distribution này ở Bước 3)* → bấm **`Next`**.

![Chọn tạm Do not enable security protections và bấm Next](/images/5-Workshop/5.4-deploy/4.4.2.11-cf-enable-security.png)

6. **Step 5 — Review and create**:
   - Kiểm tra lại thông tin và bấm **`Create distribution`**.

![Kiểm tra lại thông tin ở Review and create và bấm Create distribution](/images/5-Workshop/5.4-deploy/4.4.2.12-cf-review-create.png)

   - Sau khi tạo xong, vào tab **`General` → `Settings` → `Edit`** đặt **Default root object** là `index.html`; và vào tab **`Behaviors` → `Default (*)` → `Edit` → `Function associations` → `Viewer request`** gắn hàm **`project-f-spa-rewrite`** đã Publish ở Bước 1.

![Tên miền và cấu hình chung của CloudFront Distribution](../../../images/5-Workshop/5.4-Deploy-Project-F/17-create-cloudfront-distribution.png)

*Trường Default root object trong ảnh đang hiển thị `-`; cần đối chiếu cấu hình thực tế và SPA rewrite khi kiểm chứng bước đặt index.html.*

### 2.2. Cập nhật Bucket Policy cho S3 Frontend (`project-f-fcode-web-<ten-ban>`)

1. Ngay sau khi bấm `Create distribution`, một thanh thông báo màu xanh hiện ra ở đầu trang với nút **`Copy policy`** *(The S3 bucket policy needs to be updated)*. Bạn bấm nút **`Copy policy`**.
2. Mở dịch vụ **Amazon S3** → bấm vào bucket giao diện **`project-f-fcode-web-<ten-ban>`** → chọn tab **`Permissions`** → tại mục **Bucket policy** bấm **`Edit`** → dán đoạn JSON vừa copy vào và bấm **`Save changes`**.

![Chọn bucket S3 frontend project-f-fcode-web](../../../images/5-Workshop/5.4-Deploy-Project-F/18a-s3-frontend-bucket.png)

![Bucket Policy cho phép CloudFront đọc S3 frontend qua OAC](../../../images/5-Workshop/5.4-Deploy-Project-F/18-s3-frontend-oac-bucket-policy.png)
*(Hình 5.4.18: Copy policy OAC từ CloudFront và dán vào `Permissions → Bucket policy` của bucket `project-f-fcode-web-<ten-ban>`)*

### 2.3. Thêm Origin thứ hai (`project-f-alb`) và Behavior `/api/*`

1. Quay lại trang chi tiết của **CloudFront Distribution** vừa tạo → chuyển sang tab **`Origins`** → bấm nút **`Create origin`**:
   - **Origin domain**: Chọn **`project-f-alb`** (hoặc dán DNS name của ALB từ mục `5.4.3`).
   - **Protocol**: Chọn **`HTTP only`** (Port `80`).
   - **Name**: Đặt là `project-f-alb-origin` → bấm **`Create origin`**.
2. Chuyển sang tab **`Behaviors`** (nằm cạnh tab *Origins*) → bấm nút **`Create behavior`**:
   - **Path pattern**: Điền chính xác `/api/*`
   - **Origin and origin groups**: Chọn **`project-f-alb-origin`**.
   - **Viewer protocol policy**: Chọn **`Redirect HTTP to HTTPS`**.
   - **Allowed HTTP methods**: Chọn **`GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE`** *(để hỗ trợ đầy đủ các thao tác REST API)*.
   - Tại mục **Cache key and origin requests**:
     - Chọn **`Cache policy and origin request policy (recommended)`**.
     - **Cache policy**: Chọn **`CachingDisabled`** *(tuyệt đối không cache dữ liệu động của API)*.
     - **Origin request policy**: Chọn **`AllViewerExceptHostHeader`** *(để chuyển tiếp đầy đủ header `Authorization: Bearer ...` và query string về Spring Boot)*.
3. Bấm nút **`Create behavior`**.
4. Quay lại tab **`General`** của CloudFront Distribution, bạn copy lại **`Distribution ID`** (ví dụ: `E2LJYITZ24MT4R`) và **`Distribution domain name`** (ví dụ: `https://d1tfb39o1ucbfq.cloudfront.net`).

![Behavior API trỏ ALB với redirect HTTPS và đầy đủ HTTP methods](../../../images/5-Workshop/5.4-Deploy-Project-F/19-cloudfront-api-behavior.png)

![Hai origin S3 frontend và ALB API trên CloudFront](../../../images/5-Workshop/5.4-Deploy-Project-F/17c-cloudfront-origins.png)

![Hai behavior frontend và API dùng cache policy riêng](../../../images/5-Workshop/5.4-Deploy-Project-F/17d-cloudfront-behaviors.png)

![CachingDisabled và AllViewerExceptHostHeader cho API](../../../images/5-Workshop/5.4-Deploy-Project-F/19b-cloudfront-api-cache-policy.png)

![Behavior API không gắn function request hoặc response](../../../images/5-Workshop/5.4-Deploy-Project-F/19c-cloudfront-api-no-function.png)

*No association trong ảnh là của behavior API. Kiểm tra SPA rewrite trên behavior frontend Default, không suy ra thiếu rewrite từ ảnh API này.*
*(Hình 5.4.19: Cấu hình Behavior `/api/*` trỏ về `project-f-alb-origin` với `CachingDisabled` và `AllViewerExceptHostHeader`)*

---

## Bước 3: Tạo AWS WAF Protection pack / Web ACL (`project-f-waf`) gắn vào CloudFront

1. Trên thanh tìm kiếm **AWS Management Console**, bạn gõ **`WAF`** và mở dịch vụ **WAF & Shield**.

![Tìm kiếm và mở dịch vụ WAF & Shield](/images/5-Workshop/5.4-deploy/4.4.1.1-waf-search.png)

2. Ở menu bên trái, bạn chọn **`Protection packs (web ACLs)`** → tại ô **Region scope**, chọn **`CloudFront (Global)`** → bấm nút **`Create protection pack (web ACL)`**.

![Chọn Protection packs (web ACLs), Region scope CloudFront (Global) và bấm Create protection pack](/images/5-Workshop/5.4-deploy/4.4.1.2-waf-protection-packs.png)

3. Tại mục **Tell us about your app**:
   - **App category**: Chọn **`Other`** (hoặc **`Education`**).
   - **App focus**: Chọn **`Both API and web`** (vì Project F phục vụ cả React SPA và REST API `/api/*`).

![Điền mục Tell us about your app trên AWS WAF](/images/5-Workshop/5.4-deploy/4.4.1.3-waf-tell-us-about-app.png)

4. Tại mục **Select resources to protect**: Bấm **`Add resources` → `CloudFront distributions`** và tích chọn **CloudFront Distribution** vừa tạo ở Bước 2 *(hoặc bấm `Skip for now` rồi gắn sau trong tab Security của CloudFront)*.

![Chọn CloudFront Distribution trong Select resources to protect](/images/5-Workshop/5.4-deploy/4.4.1.4-waf-skip-resources.png)

5. Tại mục **Choose initial protections** và **Name and describe**:
   - Chọn **`Build your own pack`** (hoặc chọn gói chuẩn rồi tùy chỉnh) và thêm:
     - **Rate-based rule**: `RateLimit2000Per5Min` (`2000` requests / `5 minutes`, Action: `Block`).
     - **AWS Managed Rule Groups**: `Amazon IP reputation list`, `Common rule set` *(vào Edit chuyển riêng `SizeRestrictions_BODY` sang `Override to Count`)*, `Known bad inputs`, và `SQL database`.
   - **Name and describe**: Đặt tên **`project-f-waf`** → bấm **`Create protection pack (web ACL)`**.

![CloudFront Security xác nhận WAF project-f-waf Enabled](../../../images/5-Workshop/5.4-Deploy-Project-F/17b-cloudfront-waf-enabled.png)

---

## Bước 4: Điền biến vào bản Fork GitHub và bấm `Run workflow` để Deploy tự động

Bây giờ toàn bộ hạ tầng AWS đã sẵn sàng! Bạn mở trang GitHub **bản Fork của bạn** (`https://github.com/<github-username-cua-ban>/Project-F`) để kích hoạt luồng CI/CD tự động:

1. Vào tab **`Settings` → `Secrets and variables` → `Actions`**:
   - Tại tab **`Secrets`**: Kiểm tra đã có secret **`AWS_ROLE_ARN`** (ARN của role OIDC bạn tạo ở mục `5.2 - Bước 6`, hoặc 2 secrets `AWS_ACCESS_KEY_ID` và `AWS_SECRET_ACCESS_KEY`).
   - Tại tab **`Variables`**: Điền chính xác tên các tài nguyên bạn vừa tạo vào 7 biến:
     - `S3_FRONTEND_BUCKET`: `project-f-fcode-web-<ten-ban>`
     - `CLOUDFRONT_DISTRIBUTION_ID`: Mã Distribution ID của CloudFront (ví dụ: `E2LJYITZ24MT4R`)
     - `ECR_BACKEND_REPOSITORY`: `project-f-backend`
     - `ECS_CLUSTER`: `project-f-cluster`
     - `ECS_SERVICE`: `project-f-backend-service`
     - `ECS_TASK_DEFINITION_FAMILY`: `project-f-backend-task`
     - `ECS_CONTAINER_NAME`: `backend`
2. Trên thanh menu của bản Fork GitHub, bạn bấm vào tab **`Actions`**:
   - Ở cột bên trái, chọn workflow **`Deploy to AWS (S3/CloudFront & ECS Fargate)`**.
   - Bấm nút **`Run workflow`** ở góc phải → giữ tích chọn cả 2 ô **`Deploy Frontend to S3 & CloudFront`** và **`Build & Deploy Backend to ECR & ECS Fargate`** → bấm nút màu xanh **`Run workflow`**.
3. Sau khoảng 3–5 phút, cả 2 job **`Deploy Frontend (S3 + CloudFront)`** và **`Deploy Backend (ECR + ECS Fargate)`** sẽ hiện dấu tích xanh lá hoàn tất!

![GitHub Actions deploy frontend và backend thành công](../../../images/5-Workshop/5.4-Deploy-Project-F/20-github-actions-run-workflow-success.png)

*Run #10, nhánh main, commit `0be7025` có trạng thái Success; thời gian trong ảnh là 6 phút 49 giây. Cảnh báo Node.js vẫn hiển thị nhưng không làm run thất bại.*
*(Hình 5.4.20: Mở tab `Actions` trên bản Fork GitHub, bấm `Run workflow` và theo dõi cả 2 job Frontend & Backend deploy thành công)*

---

## Bước 5 (Tùy chọn Production): Xác minh tên miền gửi thư và xin quyền Amazon SES Production Access

Sau khi đã có đường link host CloudFront hoạt động thực tế (`https://<distribution-domain>.cloudfront.net`), nếu bạn muốn hệ thống gửi email tới bất kỳ thành viên nào mà không cần xác minh trước từng địa chỉ người nhận như ở chế độ Sandbox, hãy thực hiện các bước sau tại Region **`Asia Pacific (Singapore) ap-southeast-1`**:

![Trang thiết lập SES với Verify sending domain và Request production access](../../../images/5-Workshop/5.4-deploy/4.2.4.6-ses-production-access.png)
*(Hình 5.4.21: Trang `Get set up` trên Amazon SES với hai mục `Verify sending domain` và `Request production access`)*

### 5.1. Xác minh tên miền gửi thư (Sending Domain)
1. **Chuẩn bị tên miền:** Đảm bảo bạn đang sở hữu một tên miền (hoặc tên miền phụ) và có quyền chỉnh sửa bản ghi DNS công khai (trên Route 53, Cloudflare hoặc nhà cung cấp tên miền).
2. **Tạo Domain Identity trên SES:**
   - Ở menu bên trái **Amazon SES**, chọn **`Get set up`** → tại mục **Verify sending domain**, bấm **`Create identity`** (hoặc vào **`Identities` → `Create identity`**).
   - **Identity type**: Chọn **`Domain`**.
   - **Domain**: Nhập tên miền gửi thư của bạn (ví dụ: `mail.example.com`).
   - Tại mục **Advanced DKIM settings**:
     - Chọn **`Easy DKIM`** và **DKIM signing key length**: **`RSA_2048_BIT`**.
     - **Publish DNS records to Route53**:
       > **Lưu ý:** Chỉ tích chọn **`Enabled`** nếu tên miền của bạn đang được quản lý trên **Amazon Route 53** (SES sẽ tự động đẩy 3 bản ghi `CNAME` vào Hosted Zone). Nếu bạn đăng ký/quản lý DNS ở nhà cung cấp khác (Cloudflare, Namecheap, GoDaddy, TenTen...), **không cần tích** ô này — giữ nguyên mặc định và thêm bản ghi thủ công ở bước 3.
     - **DKIM signatures**: Giữ nguyên tích chọn **`Enabled`**.
   - Bấm **`Create identity`**.
3. **Lấy và cấu hình bản ghi DNS Records (DKIM):**
   - Sau khi tạo xong (hoặc từ menu bên trái **`Configuration` → `Identities`** rồi bấm vào tên miền vừa tạo), chọn tab **`Authentication`**.
   - Kéo xuống mục **DomainKeys Identified Mail (DKIM)** và mở rộng phần **`Publish DNS records`**.
   - Tại bảng hiển thị **3 bản ghi `CNAME`** (gồm các cột `Type`, `Name`, `Value`), bạn bấm biểu tượng sao chép ở từng dòng hoặc bấm **`Download .csv record set`** để tải về toàn bộ danh sách bản ghi.
   - Mở trình quản lý DNS của tên miền (Public Hosted Zone trên Route 53, Cloudflare, hoặc trang quản trị nhà đăng ký tên miền) và tạo đủ **3 bản ghi `CNAME`** tương ứng với `Name` (`<token>._domainkey.<domain>`) và `Value` (`<token>.dkim.amazonses.com`). *(Lưu ý: Nếu dùng Cloudflare, hãy tắt Proxy và để chế độ **`DNS only`** — biểu tượng đám mây xám).*
4. **Kiểm tra xác minh DNS thành công:**
   - Quay lại trang chi tiết Domain Identity trên **Amazon SES** (bấm nút làm mới ở góc trên bên phải nếu cần).
   - Sau khi DNS đồng bộ xong (thường mất vài phút, tối đa 72 giờ theo AWS), kiểm tra:
     - Tại khung **Summary**: mục **Identity status** hiển thị dấu tích xanh **`Verified`** và nút **`Send test email`** ở góc trên bên phải đã sẵn sàng.
     - Tại tab **`Authentication`**: mục **DKIM configuration** chuyển từ `Pending` sang **`Successful`**.
   - *(Tham khảo: [Hướng dẫn xác minh tên miền của AWS](https://docs.aws.amazon.com/ses/latest/dg/creating-identities.html))*

### 5.2. Gửi yêu cầu cấp quyền Production Access
1. **Mở biểu mẫu xin Production Access:**
   - Ở menu bên trái **Amazon SES**, chọn **`Get set up`** (hoặc **`Account dashboard` → `View Get set up page`**) → tại mục **Request production access**, bấm **`Request production access`**.
2. **Điền thông tin sử dụng:**
   - **Mail type**: Chọn **`Transactional`** (dùng cho email cấp tài khoản và đặt lại mật khẩu của Project F).
   - **Website URL**: Dán chính xác đường link host **CloudFront HTTPS** (`https://<distribution-domain>.cloudfront.net`) bạn vừa triển khai xong ở Bước 4 (hoặc custom domain của CLB).
   - **Use case description**: Mô tả ngắn gọn mục đích gửi email giao dịch cho thành viên CLB và cách bạn xử lý email bị trả lại (*bounces*) / khiếu nại (*complaints*).
   - **Contact language** & **Additional contacts**: Chọn ngôn ngữ liên hệ và nhập email có người theo dõi thường xuyên.
3. **Xác nhận và gửi yêu cầu:**
   - Đánh dấu xác nhận tuân thủ các điều khoản gửi thư của AWS → bấm **`Submit request`**. *(Tham khảo: [Hướng dẫn xin Production Access của AWS](https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html))*
4. **Cập nhật và kiểm thử sau khi được duyệt:**
   - Khi AWS phê duyệt (trạng thái tài khoản trong cùng Region `ap-southeast-1` chuyển từ `Sandbox` sang **`Production`**), cập nhật biến môi trường `AWS_SES_FROM_EMAIL` trong ECS Task Definition sang địa chỉ thuộc tên miền đã xác minh (ví dụ: `no-reply@mail.example.com`).
   - Thực hiện gửi thử một email tới địa chỉ bất kỳ chưa xác minh trong SES để xác nhận luồng gửi hoạt động bình thường.

[File workflow deploy.yaml](https://github.com/kazetani-SE/Project-F/blob/main/.github/workflows/deploy.yaml) · [Tài liệu AWS về CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
