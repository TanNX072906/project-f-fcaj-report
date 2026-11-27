# [Blog 03] Thiết Kế Kiến Trúc AI Agent Tiết Kiệm Chi Phí & Chống Gián Đoạn Với Amazon Bedrock (Sydney)

> **Nơi đăng tải**: Cộng đồng [AWS Study Group — First Cloud AI Journey](https://www.facebook.com/groups/awsstudygroupfcj)  
> **Link bài đăng Facebook**: `<Dán link bài đăng AWS Study Group sau khi đăng>`

---

## 1. Thách Thức Khi Đưa Generative AI Vào Ứng Dụng Thực Tế

Việc gắn một model LLM mạnh nhất cho mọi nút bấm AI trong ứng dụng thường dẫn tới 3 vấn đề lớn:
1. **Chi phí token đắt gấp 12–15 lần mức cần thiết** cho các tác vụ hỏi đáp ngắn hoặc gợi ý form đơn giản.
2. **Gọi lặp lại lãng phí**: Hàng chục thành viên cùng mở một trang báo cáo tổng hợp khảo sát khiến hệ thống gọi lại Bedrock cho cùng một tập dữ liệu không đổi.
3. **Rủi ro phụ thuộc đơn điểm (Single Point of Failure)** khi vùng Bedrock gặp giới hạn tốc độ (`ThrottlingException`) hoặc cấu hình Inference Profile thay đổi.

---

## 2. Ba Lớp Tối Ưu Hóa Trong Kiến Trúc AI Của Project F

### 2.1. Định Tuyến Model Đa Tầng Theo Độ Phức Tạp (`AiModelRouter`) Tại Sydney (`ap-southeast-2`)
Trên **Amazon Bedrock (`ap-southeast-2`)**, `AiModelRouter` tự động đo độ dài ngữ cảnh và từ khóa phân tích trước khi gọi **Cross-Region Inference Profile**:
- **Tầng `FAST` (`apac.anthropic.claude-3-haiku-20240307-v1:0`)**: Xử lý 90% tác vụ tốc độ cao (~1 giây) như điền nháp sự cố 5-Whys, gợi ý FAQ và câu hỏi tra cứu ngắn với chi phí chỉ `$0.25 / 1M input tokens`.
- **Tầng `DEEP` (`apac.anthropic.claude-3-5-sonnet-20241022-v2:0`)**: Chỉ kích hoạt khi tổng hợp báo cáo điều hành từ `>= 25` phiếu khảo sát hoặc các truy vấn so sánh chiến lược đa mùa.

> **Kinh nghiệm thực chiến với IAM & Inference Profile tại Sydney**: Khi dùng profile `apac.*`, IAM Task Role của ECS Fargate cần được cấp quyền `bedrock:InvokeModel` trên cả hai ARN `arn:aws:bedrock:*::foundation-model/*` và `arn:aws:bedrock:*:<account-id>:inference-profile/*`.

### 2.2. Chống Gọi Lặp Bằng Kỹ Thuật Snapshot Watermark Trên PostgreSQL
Mỗi bản báo cáo AI tổng hợp Feedback được lưu kèm 2 dấu mốc (`feedback_count_snapshot` và `latest_feedback_at_snapshot`) trong RDS PostgreSQL. Khi người dùng mở trang, nếu chưa có phiếu khảo sát mới được import thêm, Backend trả ngay kết quả từ DB trong `< 20ms` với **chi phí AI = \$0**; nếu có dữ liệu mới, giao diện hiện nhãn cảnh báo để quản trị viên chủ động bấm tổng hợp lại.

### 2.3. Chuyển Mạch Đa Nhà Cung Cấp Không Gián Đoạn (`Multi-Provider Fallback`)
`LlmGateway` được thiết kế theo chuỗi chịu lỗi 3 tầng:
`Amazon Bedrock (Sydney) -> Google Gemini API (SSM SecureString) -> LocalHeuristicAiEngine`.  
Ngay cả khi mạng ngoại vi hoặc hạn ngạch AI đám mây gặp sự cố, người dùng cuối vẫn nhận được phản hồi phân tích có cấu trúc JSON hợp lệ mà không gặp bất kỳ màn hình lỗi `500` nào.
