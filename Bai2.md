1. Phân tích nguyên nhân lỗi cốt lõi
Đoạn mã gốc gặp phải tình trạng phản hồi đồng bộ (blocking) thay vì streaming thời gian thực do các nguyên nhân chính sau:

Thiếu cấu hình Media Type (produces): Annotation @GetMapping("/api/v1/ai/stream") không khai báo thuộc tính produces = MediaType.TEXT_EVENT_STREAM_VALUE. Do đó, Spring MVC/WebFlux không nhận diện được rằng đây là một luồng dữ liệu Server-Sent Events (SSE), dẫn đến việc server xử lý và trả về dưới định dạng JSON/Text thông thường (gom toàn bộ kết quả rồi mới đóng connection).

Thiếu cơ chế keep-alive/flush từng chunk từ tầng client-server: Không thiết lập đúng định dạng luồng sự kiện SSE chuẩn (mỗi bản tin phải bắt đầu bằng cú pháp data: và kết thúc bằng 2 ký tự xuống dòng \n\n), khiến trình duyệt client hiểu nhầm đây là một HTTP Response dài và ép buộc buffer lại toàn bộ cho đến khi kết thúc vòng đời request.

2. Giải trình kỹ thuật chi tiết về cơ chế Stream SSE của Spring WebFlux
Cơ chế Non-blocking Reactive Streams: chatModel.stream(...) trong Spring AI trả về một Flux<ChatResponse> (đại diện cho một luồng phản ứng bất đồng bộ không chặn luồng server). Khi mỗi token chữ từ LLM sinh ra, nó được phát (emit) ngay lập tức xuống tầng mạng mà không chờ toàn bộ câu trả lời hoàn tất.

Vai trò của MediaType.TEXT_EVENT_STREAM_VALUE (text/event-stream): Giao thức SSE yêu cầu một kết nối HTTP mở liên tục (persistent connection). Khi trình duyệt client nhận được header này kết hợp với Flux, nó kích hoạt chế độ EventSource, tự động cắt nhỏ và render từng đoạn dữ liệu ngay thời điểm nhận được mà không đợi đóng HTTP connection.

3. Đoạn mã Java Controller hoàn chỉnh sau khi tối ưu
Java
import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.http.MediaType;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import reactor.core.publisher.Flux;

@RestController
public class AiStreamController {

    private final ChatModel chatModel;

    public AiStreamController(ChatModel chatModel) {
        this.chatModel = chatModel;
    }

    @GetMapping(value = "/api/v1/ai/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public Flux<String> getStreamResponse(@RequestParam String message) {
        return chatModel.stream(new Prompt(message))
                .map(response -> {
                    if (response.getResult() != null 
                            && response.getResult().getOutput() != null 
                            && response.getResult().getOutput().getText() != null) {
                        return response.getResult().getOutput().getText();
                    }
                    return "";
                });
    }
}