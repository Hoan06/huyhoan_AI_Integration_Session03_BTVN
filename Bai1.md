1. Đoạn Prompt nâng cao hoàn chỉnh
Prompt này được thiết kế theo cấu trúc chuyên nghiệp (Vai trò, Mục tiêu, Ngữ cảnh, Ràng buộc nghiêm ngặt, Định dạng đầu ra), tích hợp các biến {email} và {formatInstructions} để ứng dụng Spring AI xử lý an toàn:

Plaintext
[VAI TRÒ]
Bạn là một chuyên gia trích xuất dữ liệu và xử lý văn bản tự động cho hệ thống Backend Java.

[MỤC TIÊU]
Trích xuất chính xác tên khách hàng và số điện thoại từ nội dung email được cung cấp.

[NGỮ CẢNH]
Dữ liệu trích xuất sẽ được tự động chuyển đổi sang đối tượng Java thông qua BeanOutputConverter của Spring AI. Do đó, kết quả đầu ra phải tuân thủ tuyệt đối cấu trúc JSON Schema được yêu cầu.

[RÀNG BUỘC NGHIÊM NGẶT (CRITICAL CONSTRAINTS)]
1. CHỈ TRẢ VỀ ĐÚNG MỘT CHUỖI JSON DUY NHẤT. Tuyệt đối không bao bọc JSON trong các thẻ markdown fence như ```json hoặc ```.
2. KHÔNG thêm bất kỳ lời chào, lời giải thích, bình luận, tiêu đề hay văn bản mở đầu/kết luận nào ngoài cấu trúc JSON.
3. Nếu không tìm thấy thông tin nào, hãy để giá trị là null hoặc chuỗi rỗng theo đúng định dạng JSON Schema nhưng KHÔNG được giải thích lý do bằng lời.

[ĐỊNH DẠNG ĐẦU RA]
Tuân thủ nghiêm ngặt theo hướng dẫn định dạng sau đây:
{formatInstructions}

[DỮ LIỆU ĐẦU VÀO]
Email cần xử lý:
{email}
2. Các điểm tối ưu (Ràng buộc triệt tiêu lỗi)
Loại bỏ Markdown Fence: Ràng buộc số 1 yêu cầu rõ ràng việc cấm dùng các khối mã Markdown (```json), đây là nguyên nhân hàng đầu khiến hàm .convert() của Jackson trong Spring AI bắn ngoại lệ (Deserialize Fail) do hiểu nhầm ký tự định dạng là văn bản thường.

Chặn lời hội thoại thừa: Ràng buộc số 2 ngăn chặn hiện tượng LLM tự ý sinh ra các câu quen thuộc như "Dưới đây là thông tin bạn cần...".

Tích hợp linh hoạt: Đặt {formatInstructions} ở phần Định dạng đầu ra giúp mô hình nhìn rõ cấu trúc Schema ngay trước khi sinh token dữ liệu thực tế.

3. Minh chứng chạy thực tế (Text Log)
Prompt gửi đi (Mô phỏng thực tế):

Plaintext
[VAI TRÒ]
Bạn là một chuyên gia trích xuất dữ liệu và xử lý văn bản tự động cho hệ thống Backend Java.

[MỤC TIÊU]
Trích xuất chính xác tên khách hàng và số điện thoại từ nội dung email được cung cấp.

[NGỮ CẢNH]
Dữ liệu trích xuất sẽ được tự động chuyển đổi sang đối tượng Java thông qua BeanOutputConverter của Spring AI. Do đó, kết quả đầu ra phải tuân thủ tuyệt đối cấu trúc JSON Schema được yêu cầu.

[RÀNG BUỘC NGHIÊM NGẶT (CRITICAL CONSTRAINTS)]
1. CHỈ TRẢ VỀ ĐÚNG MỘT CHUỖI JSON DUY NHẤT. Tuyệt đối không bao bọc JSON trong các thẻ markdown fence như ```json hoặc ```.
2. KHÔNG thêm bất kỳ lời chào, lời giải thích, bình luận, tiêu đề hay văn bản mở đầu/kết luận nào ngoài cấu trúc JSON.
3. Nếu không tìm thấy thông tin nào, hãy để giá trị là null hoặc chuỗi rỗng theo đúng định dạng JSON Schema nhưng KHÔNG được giải thích lý do bằng lời.

[ĐỊNH DẠNG ĐẦU RA]
Tuân thủ nghiêm ngặt theo hướng dẫn định dạng sau đây:
{
  "@class" : "com.example.dto.CustomerInfo",
  "customerName" : "Tên khách hàng",
  "phoneNumber" : "Số điện thoại"
}

[DỮ LIỆU ĐẦU VÀO]
Email cần xử lý:
Chào shop, tôi là Nguyễn Văn An, số điện thoại liên hệ của tôi là 0912345678, hãy giao hàng cho tôi vào chiều thứ Hai nhé.
Kết quả JSON sạch do AI trả về (Clean JSON Output):

JSON
{
  "customerName": "Nguyễn Văn An",
  "phoneNumber": "0912345678"
}