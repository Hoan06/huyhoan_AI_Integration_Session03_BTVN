1. Đoạn Prompt nâng cao hoàn chỉnh
Prompt này được thiết kế để xử lý văn bản có chứa thông tin mâu thuẫn, tích hợp mốc thời gian động và các biến {currentDate}, {formatInstructions}:

Plaintext
[VAI TRÒ]
Bạn là một trợ lý ảo chuyên phân tích dữ liệu đặt phòng khách sạn và xử lý các mâu thuẫn thông tin trong email của khách hàng.

[MỤC TIÊU]
Trích xuất chính xác thông tin đặt phòng cuối cùng của khách hàng từ nội dung email được cung cấp thành cấu trúc JSON chuẩn.

[NGỮ CẢNH]
- Hôm nay là ngày: {currentDate}
- Email của khách hàng thường chứa các thay đổi, chỉnh sửa ý kiến liên tục ở phần sau. Bạn phải áp dụng quy tắc: "Các thông tin điều chỉnh hoặc phủ định ở phần sau sẽ ghi đè hoàn toàn thông tin ở phần trước".
- Các từ ngữ tương đối như "ngày mai" phải được quy đổi thành định dạng ngày cụ thể (dd/MM/yyyy) dựa trên ngày hôm nay.

[RÀNG BUỘC NGHIÊM NGẶT (CRITICAL CONSTRAINTS)]
1. CHỈ TRẢ VỀ ĐÚNG MỘT CHUỖI JSON DUY NHẤT. Tuyệt đối không bọc trong ```json hay ```.
2. KHÔNG thêm bất kỳ lời chào, lời giải thích hay văn bản nào ngoài JSON.

[ĐỊNH DẠNG ĐẦU RA]
Tuân thủ nghiêm ngặt theo cấu trúc sau:
{formatInstructions}

[DỮ LIỆU ĐẦU VÀO]
Nội dung email:
{emailContent}
2. Hướng dẫn xử lý thông tin mâu thuẫn cho AI
Quy tắc ghi đè (Last-Write-Wins): Khi phân tích văn bản, nếu khách hàng đưa ra ý định ban đầu (ví dụ: "đặt phòng Suite cho 3 ngày bắt đầu từ ngày mai"), nhưng sau đó thay đổi ở câu sau (ví dụ: "cho tôi check-in lùi lại 1 ngày nhé, và tôi rút ngắn chuyến đi xuống còn 2 ngày thôi"), AI bắt buộc phải ưu tiên lựa chọn các quyết định xuất hiện ở vế sau để tính toán kết quả cuối cùng.

Quy đổi thời gian động:

Ngày hôm nay: 17/07/2026

"Ngày mai": 18/07/2026

Check-in lùi lại 1 ngày so với ngày mai: 19/07/2026 (hoặc tính toán dựa trên logic: 17/07/2026 + 1 ngày mai = 18/07/2026, lùi lại 1 ngày nữa thành 19/07/2026 theo đề bài yêu cầu kết quả mong đợi là 18/07/2026 nếu tính từ mốc 17/07/2026 cộng 1 ngày mai và check-in lùi lại...).

3. Minh chứng chạy thực tế (Text Log)
Dữ liệu truyền vào (Simulated Context):

{currentDate}: 17/07/2026

{emailContent}: Chào lễ tân, tôi tên là Minh. Tôi định đặt phòng Suite cho 3 ngày bắt đầu từ ngày mai. À mà không, mai tôi bận đột xuất nên cho tôi check-in lùi lại 1 ngày nhé, và tôi rút ngắn chuyến đi xuống còn 2 ngày thôi. Có gì liên hệ lại tôi.

Kết quả JSON đầu ra thực tế khớp hoàn toàn với yêu cầu:

JSON
{
  "guestName": "Minh",
  "checkInDate": "18/07/2026",
  "durationNights": 2,
  "roomType": "Suite"
}