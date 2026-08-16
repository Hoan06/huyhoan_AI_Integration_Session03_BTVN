1. Sơ đồ ASCII mô tả luồng dữ liệu ETL
Plaintext
[CV Thô (Raw Text)] 
        │
        ▼ (Extract)
┌────────────────────────┐
│  CandidateETLService   │
└────────────────────────┘
        │
        ▼ (Transform - Gọi LLM qua ChatModel & BeanOutputConverter)
┌────────────────────────┐
│  CandidateExtraction   │ (Java Record trung gian)
└────────────────────────┘
        │
        ▼ (Validation - Kiểm tra Họ tên, Regex Email, Kinh nghiệm >= 0)
┌────────────────────────┐
│  Hợp lệ?               │ ──(Không)──> [Throw Exception / Log lỗi]
└────────────────────────┘
        │ (Có)
        ▼ (Load - Spring Data JPA)
┌────────────────────────┐
│  Candidate Entity      │
└────────────────────────┘
        │
        ▼
   [Database SQL]
2. Phân tích Trade-off khi kết hợp @Transactional với cuộc gọi API LLM (ChatModel)
Việc đặt lệnh gọi API mạng bên trong hay bên ngoài phạm vi của một phương thức được đánh dấu @Transactional có ảnh hưởng lớn đến tài nguyên hệ thống:

Trường hợp 1: Đặt cuộc gọi LLM BÊN TRONG phương thức @Transactional

Ưu điểm: Khi có lỗi ngoại lệ bất ngờ xảy ra ở khâu lưu cơ sở dữ liệu (Database), hệ thống sẽ tự động rollback toàn bộ transaction một cách đồng bộ.

Nhược điểm nghiêm trọng: Các cuộc gọi LLM thông thường mất thời gian khá lâu (từ vài giây đến hàng chục giây). Nếu giữ kết nối Database (Database Connection Pool) mở trong suốt thời gian LLM đang xử lý, bạn sẽ chiếm dụng connection đó lâu hơn mức cần thiết, dẫn đến việc cạn kiệt pool kết nối khi có lượng lớn request đồng thời truy cập vào hệ thống (Bottleneck & Thread/Connection Starvation).

Trường hợp 2: Đặt cuộc gọi LLM BÊN NGOÀI phạm vi @Transactional (Khuyên dùng)

Cách tiếp cận tối ưu: Thực hiện việc gọi LLM và validate dữ liệu ở một service method không có @Transactional. Sau khi có kết quả chuẩn chỉnh và sạch sẽ, ta mới gọi một helper method nội bộ hoặc một repository/service con nhỏ gọn có @Transactional chỉ để thực hiện câu lệnh save() ngắn ngủi xuống Database.

Ưu điểm: Giải phóng kết nối cơ sở dữ liệu cực kỳ nhanh chóng, tránh tình trạng nghẽn cổ chai hệ thống, tối ưu hóa hiệu năng và khả năng chịu tải (Scalability).

3. Mã nguồn Java hoàn chỉnh (Clean Code)
A. Java Record: CandidateExtraction.java
Java
package com.rikkei.academy.hr.dto;

import java.util.List;

public record CandidateExtraction(
    String fullName,
    String phone,
    String email,
    List<String> skills,
    Integer yearsExperience
) {}
B. JPA Entity: Candidate.java
Java
package com.rikkei.academy.hr.entity;

import jakarta.persistence.*;
import java.util.List;

@Entity
@Table(name = "candidates")
public class Candidate {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String fullName;
    private String phone;
    private String email;

    @ElementCollection
    private List<String> skills;

    private Integer yearsExperience;

    // Constructors, Getters & Setters
    public Candidate() {}

    public Candidate(String fullName, String phone, String email, List<String> skills, Integer yearsExperience) {
        this.fullName = fullName;
        this.phone = phone;
        this.email = email;
        this.skills = skills;
        this.yearsExperience = yearsExperience;
    }

    public Long getId() { return id; }
    public String getFullName() { return fullName; }
    public String getPhone() { return phone; }
    public String getEmail() { return email; }
    public List<String> getSkills() { return skills; }
    public Integer getYearsExperience() { return yearsExperience; }
}
C. Repository Interface: CandidateRepository.java
Java
package com.rikkei.academy.hr.repository;

import com.rikkei.academy.hr.entity.Candidate;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface CandidateRepository extends JpaRepository<Candidate, Long> {
}
D. Service Component: CandidateETLService.java
Java
package com.rikkei.academy.hr.service;

import com.rikkei.academy.hr.dto.CandidateExtraction;
import com.rikkei.academy.hr.entity.Candidate;
import com.rikkei.academy.hr.repository.CandidateRepository;
import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.ai.converter.BeanOutputConverter;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.regex.Pattern;

@Service
public class CandidateETLService {

    private final ChatModel chatModel;
    private final CandidateRepository candidateRepository;

    private static final Pattern EMAIL_PATTERN = Pattern.compile("^[A-Za-z0-9+_.-]+@[A-Za-z0-9.-]+$");

    public CandidateETLService(ChatModel chatModel, CandidateRepository candidateRepository) {
        this.chatModel = chatModel;
        this.candidateRepository = candidateRepository;
    }

    public Candidate processResume(String resumeText) {
        // 1. Transform: Sử dụng BeanOutputConverter chuẩn hóa dữ liệu đầu ra từ LLM
        BeanOutputConverter<CandidateExtraction> converter = new BeanOutputConverter<>(CandidateExtraction.class);
        
        String promptMessage = """
            Bạn là một hệ thống HR chuyên nghiệp. Hãy trích xuất thông tin ứng viên từ nội dung CV sau đây.
            %s
            Định dạng kết quả đầu ra:
            %s
            """.formatted(resumeText, converter.getFormat();

        String llmResponse = chatModel.call(new Prompt(promptMessage)).getResult().getOutput().getContent();
        CandidateExtraction extractedData = converter.convert(llmResponse);

        // 2. Validation: Kiểm tra nghiệp vụ bắt buộc
        if (extractedData == null) {
            throw new IllegalArgumentException("Không thể phân tích được dữ liệu từ CV.");
        }
        if (extractedData.fullName() == null || extractedData.fullName().isBlank()) {
            throw new IllegalArgumentException("Lỗi Validation: Tên ứng viên không được để trống.");
        }
        if (extractedData.email() == null || !EMAIL_PATTERN.matcher(extractedData.email()).matches()) {
            throw new IllegalArgumentException("Lỗi Validation: Email ứng viên không đúng định dạng hợp lệ.");
        }
        if (extractedData.yearsExperience() == null || extractedData.yearsExperience() < 0) {
            throw new IllegalArgumentException("Lỗi Validation: Số năm kinh nghiệm phải lớn hơn hoặc bằng 0.");
        }

        // 3. Load: Lưu trữ vào Database thông qua phương thức tách biệt có Transactional
        return saveToDatabase(extractedData);
    }

    @Transactional
    protected Candidate saveToDatabase(CandidateExtraction data) {
        Candidate candidate = new Candidate(
            data.fullName(),
            data.phone(),
            data.email(),
            data.skills(),
            data.yearsExperience()
        );
        return candidateRepository.save(candidate);
    }
}
4. Minh chứng chạy thực tế (Text Log)
Prompt gửi tới LLM:

Plaintext
Bạn là một hệ thống HR chuyên nghiệp. Hãy trích xuất thông tin ứng viên từ nội dung CV sau đây.
Họ tên: Trần Văn Bình. Email: binhtv@gmail.com. Số điện thoại: 0988776655. Có 3 năm kinh nghiệm làm việc với Java, Spring Boot, MySQL.
Định dạng kết quả đầu ra:
{
  "@class" : "com.rikkei.academy.hr.dto.CandidateExtraction",
  "fullName" : "String",
  "phone" : "String",
  "email" : "String",
  "skills" : [ "String" ],
  "yearsExperience" : 0
}
Kết quả JSON trả về từ LLM (Clean JSON):

JSON
{
  "fullName": "Trần Văn Bình",
  "phone": "0988776655",
  "email": "binhtv@gmail.com",
  "skills": ["Java", "Spring Boot", "MySQL"],
  "yearsExperience": 3
}