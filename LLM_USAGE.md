# Nhật ký sử dụng LLM


## 2026-11-06 - Codex


- **Yêu cầu:** Rà soát và phân tích 01_collection_exploration.ipynb theo các yêu cầu của đồ án cuối kỳ, bao gồm nguồn gốc và giấy phép sử dụng dữ liệu, khám phá dữ liệu số và dữ liệu phân loại, phân tích dữ liệu thiếu và các giá trị thay thế quy ước, mối quan hệ giữa các biến, trực quan hóa dữ liệu, kiểm tra tiền xử lý và tổng hợp kết quả khám phá dữ liệu.
- **Cách sử dụng câu trả lời:**  Codex rà soát và bổ sung mã nguồn phục vụ quá trình khám phá dữ liệu, trực quan hóa, kiểm tra tính hợp lệ và khả năng tái lập kết quả. Đồng thời, hỗ trợ làm rõ nguồn gốc, giấy phép sử dụng dữ liệu và soạn thảo nội dung diễn giải kết quả phân tích.
- **Sinh viên chỉnh sửa/rà soát:**  Sinh viên chạy lại notebook, rà soát mã nguồn, kiểm chứng tính chính xác của kết quả phân tích và thông tin về nguồn dữ liệu. Đồng thời, chỉnh sửa nội dung diễn giải, đơn giản hóa mã nguồn và loại bỏ những phần không cần thiết để đảm bảo nội dung phù hợp với yêu cầu đồ án.


## 2026-11-20 - Codex


- **Yêu cầu:** Hoàn thiện notebook 01 sau khi rà soát và kiểm tra rằng notebook chạy được từ một bản mới của repository.
- **Hỗ trợ của AI:** Codex hỗ trợ xử lý dữ liệu gốc, bổ sung mã nguồn kiểm tra tỷ lệ các giá trị thay thế quy ước theo tình trạng thương tích và điều kiện ánh sáng theo khung giờ. Đồng thời, hỗ trợ làm rõ nguồn gốc, giấy phép sử dụng dữ liệu và soạn thảo nội dung Markdown giải thích kết quả khảo sát.
- **Sinh viên rà soát:** sinh viên đã hoàn thành việc rà soát, chạy lại notebook, kiểm tra mã nguồn, phát hiện các vấn đề trong quá trình thực thi và kiểm chứng kết quả phân tích. Các nội dung có sự hỗ trợ của AI được đánh giá lại nhằm đảm bảo tính chính xác và phù hợp với yêu cầu đồ án.


## 2026-11-20 - Codex (Q1 và Q2)


- **Yêu cầu:** Kiểm tra thỏa mãn các tiêu chí D của Q1 và Q2 trên bộ dữ liệu tai nạn Chicago dùng chung.
- **Hỗ trợ của AI:** Hỗ trợ phân tích và đối chiếu kết quả với các tiêu chí D của Q1 và Q2, xác định những nội dung đã đáp ứng, phát hiện các điểm còn thiếu sót và đề xuất hướng cải thiện để đảm bảo đáp ứng đầy đủ yêu cầu đánh giá.
- **Sinh viên rà soát:** Đã kiểm tra code và kết quả, xác nhận Q1 đáp ứng D2 (tổng hợp theo tháng, trung bình trượt), D5 (khoảng tin cậy), D6 (thay đổi mốc thời gian); Q2 đáp ứng D4 (so sánh ngày thường và cuối tuần trong cùng khung giờ), D5 (khoảng tin cậy và mức chênh lệch tỷ lệ có thương tích).



## 2026-12-06 - Codex (cập nhật slide Q1–Q2)


- **Yêu cầu:** Chỉ cập nhật nội dung Q1–Q2 trong file `slides.pdf` tiếng Anh hiện có, giữ nguyên phần của các thành viên khác.
- **Hỗ trợ của AI:** Đối chiếu slide Q1 với notebook; thay slide Q2 về đổi giờ bằng tỷ lệ thương tích ngày thường/cuối tuần và hiệu trong từng khung giờ. Chỉ sửa câu tóm tắt liên quan và bỏ nguồn NIST không còn dùng. Bộ slide gốc đã được sao lưu bên ngoài repository.
- **Sinh viên rà soát:** Đã đối chiếu nội dung slide với notebook Q2, kiểm tra tính thống nhất của câu hỏi phân tích, phương pháp so sánh, số liệu và biểu đồ. Đồng thời rà soát phần kết luận để bảo đảm diễn giải đúng kết quả và thể hiện các hạn chế của phân tích.


## 2026-11 - Claude (Kiệt: phân công, Q5–Q6, slide 8–10)


- **Yêu cầu:** Chia các phần việc còn lại cho các thành viên; hướng dẫn chạy đồ án trên VS Code (WSL) và GitHub Desktop; kiểm tra lại Q5–Q6 sau khi hoàn thành sơ bộ; cập nhật slide 8–10; kiểm tra kết quả sau khi merge.
- **Hỗ trợ của AI:** Claude soạn bảng phân công và các hướng dẫn cài đặt; gợi ý các vấn đề cần giải quyết (Q1–Q6); dựng lại slide 8–10 từ kết quả notebook; sửa các lỗi chữ phát hiện khi rà soát; đồng thời hỗ trợ kiểm tra lỗi (bug) và các sai phạm khi thực hiện Q5–Q6 cũng như sau khi merge vào nhánh main.
- **Sinh viên rà soát:** Tôi đã đọc từ Introduction (D2–D6) đến Mục 1–4 (Q5 & Q6) trong notebook Q5–Q6. Tôi tự kiểm tra số dòng lọc (209,306 -->  209,275 --> 181,051 vụ; 3.39% ca nặng), tính đầy đủ khi gom 5 nhóm va chạm và 11 nhóm nguyên nhân, cùng độ khớp giữa bảng code với CSV/biểu đồ (Impaired driver hạng 1: 10.73% thô / 12.64% chuẩn hóa; Speed hạng 4 lên 3). Tôi giải thích được khoảng Wilson, chuẩn hóa trực tiếp và OR = 0,85. Còn cần xem lại công thức Mantel–Haenszel qua các tầng (Q6), rolling window theo giờ và kết quả kiểm tra độ vững D6 ở cuối Q5.


## 2026-12-13 - Codex (rà soát một phần Q3)


- **Yêu cầu:** Rà soát Q3, sửa lại phần trình bày và cập nhật nhật ký LLM.
- **Hỗ trợ của AI:** Codex đề xuất cách trình bày Q3, biên tập phần mô tả phép ghép và phần diễn giải có sẵn, đồng thời chỉnh biểu đồ để hiện thêm ước lượng dùng trọng số theo tổng số vụ. Giữ nguyên phép tính và dữ liệu phân tích.
- **Sinh viên rà soát:** Hải đọc lại, tự kiểm tra các thay đổi và ghi cách đã sử dụng hoặc điều chỉnh góp ý.

## 2026-12-13 - Codex (Hải: rà soát Q4 Machine Learning)

- **Yêu cầu:** Hỗ trợ rà soát notebook Q4, đối chiếu với câu hỏi nghiên cứu và bố cục đã thống nhất; xác định những nội dung cần cải thiện về phương pháp, kiểm chứng kết quả và cách trình bày.
- **Hỗ trợ của AI:** Codex hỗ trợ kiểm tra Markdown, code, bảng và biểu đồ; thực thi lại notebook trong môi trường tạm để đối chiếu kết quả. AI chỉ ra các điểm cần lưu ý về biến đầu vào, biến mục tiêu, cách chia dữ liệu theo thời gian, tiêu chí lựa chọn mô hình và ngưỡng dự đoán. Đồng thời, AI đề xuất bổ sung AP từng fold, confusion matrix và phân tích lỗi theo khung giờ.
- **Sinh viên rà soát:** Hải tự kiểm tra các góp ý, đánh giá tính phù hợp với câu hỏi nghiên cứu và quyết định những nội dung cần áp dụng. Kết quả rà soát của sinh viên sẽ được cập nhật sau khi hoàn tất.

## 2026-12-13 - Codex (Hải: sửa lại notebook Q4)

- **Yêu cầu:** Hỗ trợ tổ chức lại notebook Q4 theo bố cục đã thống nhất, cải thiện tính mạch lạc và nhất quán với cách trình bày của Q3..
- **Hỗ trợ của AI:**  Dựa trên bố cục đã thống nhất, Codex hỗ trợ chỉnh sửa cấu trúc notebook, biên tập lời dẫn và triển khai các đoạn code phục vụ kiểm tra dữ liệu, khảo sát trên tập training, đánh giá AP từng fold, confusion matrix và phân tích lỗi theo khung giờ. AI hỗ trợ thực thi lại notebook và đối chiếu kết quả nhằm phát hiện các vấn đề về tính nhất quán.
- **Sinh viên rà soát:** Hải chịu trách nhiệm kiểm tra các thay đổi, xác minh phương pháp và kết quả, tự diễn giải các phát hiện nghiên cứu và quyết định nội dung cuối cùng. Kết quả rà soát của sinh viên sẽ được cập nhật sau khi hoàn tất.
