---
title: "CloudFront, WAF và GitHub Actions CI/CD"
weight: 4
chapter: false
pre: "<b>5.4.4. </b>"
---

Trong bước cuối cùng của phần triển khai, chúng ta sẽ tạo lớp bảo vệ biên **AWS WAF**, thiết lập mạng phân phối **Amazon CloudFront** hợp nhất cả giao diện S3 (`Default (*)`) và Backend ALB (`/api/*`) dưới một tên miền HTTPS duy nhất, rồi bấm **`Run workflow`** trên bản Fork GitHub để tự động đẩy toàn bộ ứng dụng lên AWS.

---

## Bước 1: Tạo AWS WAF Web ACL (`project-f-waf`) cho CloudFront

1. Trên thanh tìm kiếm **AWS Management Console**, bạn gõ **`WAF`** và mở dịch vụ **WAF & Shield**.
2. Ở menu bên trái, bạn chọn **`Web ACLs`**.
3. Tại ô chọn **Region** của bảng Web ACLs, bạn xổ danh sách và chọn **`Global (CloudFront)`** → bấm nút màu cam **`Create web ACL`**.
4. Tại bước **Step 1: Describe web ACL and associate it with AWS resources**:
   - **Resource type**: Chọn **`CloudFront distributions`**.
   - **Name**: Điền `project-f-waf`
   - Bấm **`Next`**.
5. Tại bước **Step 2: Add rules and rule groups**:
   - **5.1. Thêm Rate-based rule chống spam / DDoS**:
     - Bấm **`Add rules` → `Add my own rules and rule groups`** → chọn **`Rule builder`**.
     - **Name**: Điền `RateLimit2000Per5Min`
     - **Type**: Chọn **`Rate-based rule`**.
     - **Rate limit**: Điền `2000` (Evaluation window: `5 minutes`).
     - **Action**: Chọn **`Block`** → bấm **`Add rule`**.
   - **5.2. Thêm các bộ luật AWS Managed Rules**:
     - Bấm **`Add rules` → `Add managed rule groups`** → mở rộng nhóm **`AWS managed rule groups`**.
     - Bật công tắc **`Add to web ACL`** cho 4 bộ luật miễn phí tích hợp sẵn:
       1. **`Amazon IP reputation list`**
       2. **`Common rule set`** *(Bấm nút **`Edit`** ở dòng `Common rule set` → tìm rule `SizeRestrictions_BODY` và gạt sang **`Override to Count`** để không chặn nhầm các request JSON khảo sát sự kiện lớn hơn 8KB → bấm **`Save rule`**)*.
       3. **`Known bad inputs`**
       4. **`SQL database`**
     - Bấm **`Add rules`** → bấm **`Next`**.
6. Đi qua các bước *Set rule priority* và *Configure metrics* với mặc định → bấm **`Create web ACL`**.

![Tạo AWS WAF Web ACL project-f-waf ở phạm vi Global (CloudFront)](../../../images/5-Workshop/5.4-Deploy-Project-F/15-create-waf-web-acl.png)
*(Hình 5.4.15: Khung đỏ xác định Web ACL `project-f-waf`, số lượng 5 rules và scope `CloudFront (Global)`.)*

![Danh sách rate-based rule và bốn AWS Managed Rule Groups của project-f-waf](../../../images/5-Workshop/5.4-Deploy-Project-F/15b-waf-rules.png)

*(Hình 5.4.15b: Khung đỏ bao quanh rate-based rule và bốn managed rule groups. Ảnh danh sách chưa thể hiện chi tiết action, evaluation window hoặc override `SizeRestrictions_BODY`; cần mở rule tương ứng để xác minh các thiết lập đó.)*

---

## Bước 2: Tạo CloudFront Function (`project-f-spa-rewrite`) cho định tuyến React SPA

Khi người dùng bấm tải lại trang ở một đường dẫn sâu như `/events` hoặc `/members`, S3 không có file vật lý tên là `/events`. Thay vì dùng *Custom Error Pages 403/404* (sẽ làm hỏng mã lỗi JSON của API `/api/*`), chúng ta dùng một **CloudFront Function** gọn nhẹ để chuyển các đường dẫn giao diện về `/index.html`:

1. Trên thanh tìm kiếm **AWS Console**, bạn gõ **`CloudFront`** và mở dịch vụ **Amazon CloudFront**.
2. Ở menu bên trái, bạn chọn **`Functions`** → bấm nút **`Create function`**:
   - **Name**: Điền `project-f-spa-rewrite`
   - **Runtime**: Chọn **`cloudfront-js-2.0`**.
   - Bấm **`Create function`**.
3. Tại tab **`Build`**, bạn xóa đoạn code mẫu trong ô **Function code** và dán đoạn code dưới đây vào:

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
4. Bấm nút **`Save changes`**, sau đó chuyển sang tab **`Publish`** (nằm ngay cạnh tab *Build*) và bấm nút **`Publish function`**.

![Tên function project-f-spa-rewrite, bản Development và đoạn code rewrite về index.html](../../../images/5-Workshop/5.4-Deploy-Project-F/16-cloudfront-function-spa-rewrite.png)

*(Hình 5.4.16: Khung đỏ làm nổi bật tên function, bản `Development` đang được chọn và đoạn code SPA rewrite.)*

> **Đối chiếu minh chứng:** Ảnh có thông tin Live runtime nhưng ô code đang chọn `Development`. Ảnh này chưa chứng minh nội dung code trên bản `Live` hoặc association `Viewer request` của behavior `Default (*)`. Khi kiểm tra triển khai, mở bản Live và association của behavior frontend để đối chiếu; không suy ra function chưa publish chỉ từ ảnh này.

---

## Bước 3: Tạo CloudFront Distribution với 2 Origins (S3 Web + ALB API)

### 3.1. Tạo Distribution kết nối Origin thứ nhất (S3 Frontend qua OAC)

1. Ở menu bên trái của **CloudFront**, chọn **`Distributions`** → bấm nút màu cam **`Create distribution`**.
2. Tại mục **Origin**:
   - **Origin domain**: Bấm vào ô và chọn bucket giao diện web **`project-f-fcode-web-<ten-ban>.s3.ap-southeast-1.amazonaws.com`**.
   - **Origin access**: Chọn **`Origin access control settings (recommended)`** → bấm nút **`Create new OAC`** → giữ mặc định (*Sign requests*) và bấm **`Create`**.
3. Tại mục **Default cache behavior**:
   - **Viewer protocol policy**: Chọn **`Redirect HTTP to HTTPS`**.
   - **Allowed HTTP methods**: Chọn **`GET, HEAD, OPTIONS`**.
   - **Cache policy**: Giữ mặc định **`CachingOptimized`**.
   - Kéo xuống mục **Function associations**:
     - Tại dòng **Viewer request**: Chọn **`CloudFront Functions`** → chọn hàm **`project-f-spa-rewrite`** vừa Publish ở Bước 2.
4. Tại mục **Web Application Firewall (WAF)**:
   - Chọn **`Enable security protections`** → chọn **`Use existing WAF configuration`** và chọn **`project-f-waf`** đã tạo ở Bước 1.
5. Tại mục **Settings**:
   - **Default root object - optional**: Điền `index.html`
   - **Description**: Điền `Project F CloudFront Distribution`
6. Bấm nút **`Create distribution`**.

![CloudFront Distribution domain name và Default root object trong tab General](../../../images/5-Workshop/5.4-Deploy-Project-F/17-create-cloudfront-distribution.png)

*(Hình 5.4.17: Khung đỏ đánh dấu domain CloudFront và trường `Default root object` đang hiển thị `-` tại thời điểm chụp.)*

> **Điểm cần kiểm tra:** Lab hướng dẫn đặt `Default root object = index.html`, nhưng ảnh thực tế đang để trống. Cần đối chiếu cấu hình trước khi kết luận đã hoàn tất bước này. Trường trống không tự chứng minh website lỗi nếu CloudFront Function đã rewrite `/` về `/index.html`.

![CloudFront Security cho thấy project-f-waf đang Enabled](../../../images/5-Workshop/5.4-Deploy-Project-F/17b-cloudfront-waf-enabled.png)

*(Hình 5.4.17b: Tab `Security` xác nhận WAF `project-f-waf (WAFv2)` đang `Enabled` trên distribution.)*

### 3.2. Cập nhật Bucket Policy cho S3 Frontend (`project-f-fcode-web-<ten-ban>`)

![Chọn đúng bucket frontend project-f-fcode-web trong danh sách S3](../../../images/5-Workshop/5.4-Deploy-Project-F/18a-s3-frontend-bucket.png)

*(Hình 5.4.18a: Khung đỏ chỉ bucket `project-f-fcode-web` đang dùng trong minh chứng. Khi tự dựng lab, chọn bucket tương ứng của bạn, tránh nhầm với bucket media hoặc các bucket có hậu tố khác.)*

1. Ngay sau khi bấm `Create distribution`, một thanh thông báo màu xanh hiện ra ở đầu trang với nút **`Copy policy`** *(The S3 bucket policy needs to be updated)*. Bạn bấm nút **`Copy policy`**.
2. Mở dịch vụ **Amazon S3** → bấm vào bucket giao diện **`project-f-fcode-web-<ten-ban>`** → chọn tab **`Permissions`** → tại mục **Bucket policy** bấm **`Edit`** → dán đoạn JSON vừa copy vào và bấm **`Save changes`**.

![Dán Bucket Policy cho phép CloudFront OAC đọc riêng tư từ bucket S3 Frontend](../../../images/5-Workshop/5.4-Deploy-Project-F/18-s3-frontend-oac-bucket-policy.png)
*(Hình 5.4.18: Khung đỏ đánh dấu Block Public Access `On`, principal `cloudfront.amazonaws.com`, quyền `s3:GetObject`, resource bucket frontend và điều kiện `AWS:SourceArn` giới hạn theo distribution.)*

### 3.3. Thêm Origin thứ hai (`project-f-alb`) và Behavior `/api/*`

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

![Tạo Behavior /api/* chuyển tiếp tới ALB Origin với CachingDisabled và AllViewerExceptHostHeader](../../../images/5-Workshop/5.4-Deploy-Project-F/19-cloudfront-api-behavior.png)
*(Hình 5.4.19: Các trường cần đối chiếu là path `/api/*`, origin ALB, `Redirect HTTP to HTTPS` và nhóm đầy đủ HTTP methods cho REST API.)*

![CloudFront Origins có S3 frontend dùng OAC và origin ALB cho API](../../../images/5-Workshop/5.4-Deploy-Project-F/17c-cloudfront-origins.png)

*(Hình 5.4.17c: Hai origins đang có: S3 frontend với OAC ID tại cột `Origin access`, và Elastic Load Balancing origin cho backend.)*

![Hai CloudFront behaviors tách API và frontend với cache policy tương ứng](../../../images/5-Workshop/5.4-Deploy-Project-F/17d-cloudfront-behaviors.png)

*(Hình 5.4.17d: `/api/*` đi ALB với `CachingDisabled`; `Default (*)` đi S3 với `CachingOptimized`. Cả hai chuyển HTTP sang HTTPS.)*

![Cache policy CachingDisabled và origin request policy AllViewerExceptHostHeader của API](../../../images/5-Workshop/5.4-Deploy-Project-F/19b-cloudfront-api-cache-policy.png)

*(Hình 5.4.19b: Khung đỏ làm rõ hai policy của behavior API: `CachingDisabled` và `AllViewerExceptHostHeader`.)*

![Behavior API không gắn function tại các sự kiện request hoặc response](../../../images/5-Workshop/5.4-Deploy-Project-F/19c-cloudfront-api-no-function.png)

*(Hình 5.4.19c: Behavior đang chỉnh là API; các ô `No association` ở đây không phải bằng chứng thiếu SPA rewrite. Function rewrite phải được đối chiếu trên behavior frontend `Default (*)`.)*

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

![Kích hoạt Run workflow trên tab Actions của bản Fork GitHub](../../../images/5-Workshop/5.4-Deploy-Project-F/20-github-actions-run-workflow-success.png)
*(Hình 5.4.20: Run #10 của repo `kazetani-SE/Project-F`, nhánh `main`, commit `0be7025`, có trạng thái `Success` và cả hai job frontend/backend đều xanh. Tổng thời gian ghi nhận trong ảnh là 6 phút 49 giây; thời gian thực tế không cố định 3–5 phút. Các cảnh báo Node.js phía dưới vẫn được giữ lại, không phải lỗi làm run thất bại.)*

Các ảnh đã thêm khung đỏ để hướng sự chú ý đến trường cấu hình cần đối chiếu. Bản chụp gốc được giữ trong thư mục `images/5-Workshop/5.4-Deploy-Project-F/originals/` để tra cứu.

[File workflow deploy.yaml](https://github.com/kazetani-SE/Project-F/blob/main/.github/workflows/deploy.yaml) · [Tài liệu AWS về CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
