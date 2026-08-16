1. Mã nguồn Java hoàn chỉnh (SelfHealingExtractionService.java)
Java
package com.rikkei.academy.hr.service;

import com.rikkei.academy.hr.dto.CandidateExtraction;
import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.ai.converter.BeanOutputConverter;
import org.springframework.stereotype.Service;

@Service
public class SelfHealingExtractionService {

    private final ChatModel chatModel;

    public SelfHealingExtractionService(ChatModel chatModel) {
        this.chatModel = chatModel;
    }

    public CandidateExtraction extractWithRetry(String rawText, int maxRetries) {
        BeanOutputConverter<CandidateExtraction> converter = new BeanOutputConverter<>(CandidateExtraction.class);
        
        String currentPrompt = """
            Bạn là một hệ thống HR chuyên nghiệp. Hãy trích xuất thông tin ứng viên từ nội dung CV sau đây.
            %s
            
            Định dạng kết quả đầu ra bắt buộc tuân theo:
            %s
            """.formatted(rawText, converter.getFormat());

        int attempt = 0;
        while (attempt <= maxRetries) {
            try {
                String llmResponse = chatModel.call(new Prompt(currentPrompt)).getResult().getOutput().getContent();
                // Nếu parse thành công, trả về kết quả chuẩn
                return converter.convert(llmResponse);
            } catch (Exception e) {
                attempt++;
                if (attempt > maxRetries) {
                    break; // Đã vượt quá số lần thử lại tối đa
                }
                
                // Cơ chế Error Feedback Loop: Gói thông điệp lỗi của Jackson vào prompt để yêu cầu AI tự sửa
                currentPrompt = """
                    Lần trích xuất trước đã thất bại do lỗi cấu trúc JSON sau:
                    "%s"
                    
                    Hãy phân tích lỗi trên, sửa chữa lại toàn bộ dữ liệu từ nội dung CV gốc dưới đây và ĐẢM BẢO kết quả trả về phải khớp tuyệt đối với định dạng yêu cầu bên dưới (tuyệt đối không kèm theo lời giải thích nào khác ngoài JSON).
                    
                    Nội dung CV gốc:
                    %s
                    
                    Định dạng JSON Schema:
                    %s
                    """.formatted(e.getMessage(), rawText, converter.getFormat());
            }
        }

        // 3. Fallback mặc định khi vượt quá maxRetries mà vẫn thất bại
        return new CandidateExtraction("Không rõ (Fallback)", "N/A", "unknown@rikkei.edu.vn", null, 0);
    }
}
2. Phân tích Trade-off của cơ chế Self-Healing
Tiêu chí đánh giá	Ưu điểm (Pros)	Nhược điểm (Cons)
Độ tin cậy của hệ thống (Reliability)	Giảm thiểu tối đa tình trạng sập luồng ETL hay trả về lỗi 500 khi mô hình AI trả về JSON sai cú pháp, giúp ứng dụng có khả năng "tự chữa lành" cao.	Vẫn có rủi ro nếu sau số lần retry tối đa mà LLM vẫn tiếp tục lỗi, hệ thống phải kích hoạt fallback object thay vì dữ liệu thật.
Latency (Độ trễ phản hồi)	Giúp khôi phục ngay lập tức trong cùng một request chu kỳ mà không cần chờ can thiệp thủ công từ kỹ sư hay lập trình viên.	Mỗi lần retry đồng nghĩa với việc phải gọi thêm một vòng API request mới tới LLM, làm tăng thời gian phản hồi (latency) tỷ lệ thuận với số lần lặp.
Chi phí Token (Token Cost)	Tận dụng tối đa ngữ cảnh sẵn có, giúp sửa lỗi cục bộ thay vì phải xử lý lại từ đầu các pipeline phức tạp.	Làm tiêu tốn thêm lượng token đầu vào (prompt tokens tăng lên do phải cộng dồn thông báo lỗi e.getMessage() và lịch sử prompt cũ qua mỗi vòng lặp).