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

- **Yêu cầu:** Hoàn thành phân tích Q1 và Q2 trên bộ dữ liệu tai nạn Chicago dùng chung.
- **Hỗ trợ của AI:** Codex mở rộng notebook phân tích, đối chiếu quy tắc đổi giờ (DST) với NIST, viết thêm các phép so sánh và kiểm tra độ vững, kiểm tra kết quả sau khi chạy, và soạn phần diễn giải để rà soát.
- **Sinh viên rà soát:** Đang chờ. Phân tích và diễn giải Q1, Q2 có đóng góp của AI.

## 2026-11-20 - Codex (Q3–Q6)

- **Yêu cầu:** Chuẩn bị bản nháp notebook Q3–Q6 theo phân công câu hỏi của nhóm và kiểm tra với dữ liệu tai nạn đã xử lý.
- **Hỗ trợ của AI:** Codex lấy tập con dữ liệu trạm NOAA, viết và chạy code phân tích Q3–Q6, tạo biểu đồ, và soạn phần kết quả và hạn chế. Bản nháp Q4 dùng đầu vào chỉ gồm thông tin thời gian và chia tập theo thứ tự thời gian.
- **Sinh viên rà soát:** Đang chờ. Bản nháp này ghi nhận đóng góp của AI và không khẳng định rằng người phụ trách câu hỏi đã viết hay đã rà soát.

## 2026-11-20 - Codex (README và bài thuyết trình)

- **Yêu cầu:** Hoàn thiện README của đồ án và chuẩn bị file PDF cho bài thuyết trình 15 phút.
- **Hỗ trợ của AI:** Codex mô tả quy trình chạy các notebook, kiểm tra các tài liệu tham khảo công khai, và tóm tắt kết quả Q1–Q6 đã lưu vào README và bộ slide. Biểu đồ trong slide dùng số liệu từ output của notebook.
- **Sinh viên rà soát:** Đang chờ. Người trình bày cần kiểm tra các con số và giải thích phần phân tích của mình bằng lời của mình.

## 2026-12-03 - Codex (rút gọn Q1–Q2)

- **Yêu cầu:** Rà soát và rút gọn `02_analysis_q1_q2.ipynb` để dễ trả lời vấn đáp cá nhân mà vẫn giữ đủ yêu cầu của đồ án.
- **Hỗ trợ của AI:** Codex rút gọn phần Markdown và bảng bị lặp; giữ hai biểu đồ cho mỗi câu, khoảng tin cậy Wilson, kiểm tra đổi ngày bắt đầu của Q1, và phép ghép lịch, khoảng tin cậy của hiệu và kiểm tra đổi khung giờ của Q2. Đã bỏ các biểu đồ so với cùng kỳ năm trước và tỷ lệ thương tích theo tháng của Q1, các kiểm định z từng cặp với hiệu chỉnh Holm, kiểm tra giữ dòng trùng và kiểm tra tách riêng từng năm COVID, cùng các kiểm định Wilcoxon và z của Q2. Notebook gốc đã được sao lưu bên ngoài repository trước khi sửa.
- **Sinh viên rà soát:** Đang chờ. Người phụ trách cần rà soát code và phần diễn giải đã rút gọn, và giải thích được các phép tính và giả định còn giữ lại bằng lời của mình.

## 2026-12-06 - Codex (thay Q2)

- **Yêu cầu:** Thay Q2 về đổi giờ mùa thu bằng một so sánh ngắn hơn về tỷ lệ có thương tích giữa ngày thường và cuối tuần, gồm so sánh trong cùng khung giờ và khoảng tin cậy.
- **Hỗ trợ của AI:** Codex thay Q2, giữ nguyên phần nguồn của Q1, mô tả các biến dẫn xuất đã có, thêm hai biểu đồ có nhãn và khoảng tin cậy Newcombe cho hiệu chung và hiệu trong từng khung giờ, chạy notebook, và soạn kết quả và hạn chế mới. Đã cập nhật câu hỏi và kết quả trong README; bộ slide và các file PDF ôn tập trước đó vẫn mô tả Q2 cũ. Notebook trước khi thay đã được sao lưu bên ngoài repository.
- **Sinh viên rà soát:** Đang chờ. Người phụ trách cần kiểm tra output và giải thích được mẫu số, các phép so sánh theo khung giờ, khoảng tin cậy và hạn chế bằng lời của mình.

## 2026-12-06 - Codex (cập nhật slide Q1–Q2)

- **Yêu cầu:** Chỉ cập nhật nội dung Q1–Q2 trong file `slides.pdf` tiếng Anh hiện có, giữ nguyên phần của các thành viên khác.
- **Hỗ trợ của AI:** Đối chiếu slide Q1 với notebook; thay slide Q2 về đổi giờ bằng tỷ lệ thương tích ngày thường/cuối tuần và hiệu trong từng khung giờ. Chỉ sửa câu tóm tắt liên quan và bỏ nguồn NIST không còn dùng. Bộ slide gốc đã được sao lưu bên ngoài repository.
- **Sinh viên rà soát:** Đang chờ. Hưng cần rà soát các phép so sánh, mẫu số và khoảng tin cậy của Q2 trước khi trình bày.

## 2026-11 - Claude (Kiệt: phân công, Q5–Q6, slide 8–10)

- **Yêu cầu:** Chia các phần việc còn lại cho các thành viên; hướng dẫn chạy đồ án trên VS Code (WSL) và GitHub Desktop; làm lại Q5–Q6 sau khi xóa bản nháp Codex trước đó; cập nhật dòng Q5–Q6 trong README và slide 8–10; kiểm tra kết quả sau khi merge.
- **Hỗ trợ của AI:** Claude soạn bảng phân công và các hướng dẫn cài đặt; viết và chạy notebook mới `02_analysis_q5_q6.ipynb` (gom nhóm nguyên nhân và loại va chạm, khoảng tin cậy Wilson, tỷ số nguy cơ, chuẩn hóa trực tiếp, odds ratio Mantel–Haenszel, kiểm tra độ vững) và soạn phần Markdown trả lời; dựng lại slide 8–10 từ kết quả notebook; sửa các lỗi chữ phát hiện khi rà soát; làm tài liệu ôn tập. Bản nháp Q5–Q6 của Codex ghi ở mục phía trên đã được xóa trong PR #2.
- **Sinh viên rà soát:** <Kiệt tự viết: đã đọc và kiểm tra những gì, đã sửa gì, phần nào giải thích được>


2026-12-13 - Codex (Hải: sửa đổi lỗi Q3)

- **Yêu cầu:** Kiểm tra lại phần sửa đổi Q3, sửa một số chỗ để lời dẫn tiếng Anh dễ trình bày và cập nhật nhật ký LLM. 
- **Hỗ trợ của AI:** Codex đề xuất phần sửa kết quả Q3, biên tập phần mô tả phép ghép và phần diễn giải có sẵn, đồng thời chỉnh biểu đồ để hiện thêm ước lượng dùng trọng số theo tổng số vụ. Giữ nguyên phép tính và dữ liệu phân tích.
- **Sinh viên rà soát:** Hải đọc lại, tự kiểm tra các thay đổi và ghi cách đã sử dụng hoặc điều chỉnh góp ý.

## 2026-11 - Claude (Kiệt: phân công, Q5–Q6, slide 8–10)

- **Yêu cầu:** Chia các phần việc còn lại cho các thành viên; hướng dẫn chạy đồ án trên VS Code (WSL) và GitHub Desktop; kiểm tra lại Q5–Q6 sau khi hoàn thành sơ bộ; cập nhật slide 8–10; kiểm tra kết quả sau khi merge.
- **Hỗ trợ của AI:** Claude soạn bảng phân công và các hướng dẫn cài đặt; gợi ý các vấn đề cần giải quyết (Q1–Q6); dựng lại slide 8–10 từ kết quả notebook; sửa các lỗi chữ phát hiện khi rà soát; đồng thời hỗ trợ kiểm tra lỗi (bug) và các sai phạm khi thực hiện Q5–Q6 cũng như sau khi merge vào nhánh main.
- **Sinh viên rà soát:** Tôi đã đọc từ Introduction (D2–D6) đến Mục 1–4 (Q5 & Q6) trong notebook Q5–Q6. Tôi tự kiểm tra số dòng lọc (209,306 -->  209,275 --> 181,051 vụ; 3.39% ca nặng), tính đầy đủ khi gom 5 nhóm va chạm và 11 nhóm nguyên nhân, cùng độ khớp giữa bảng code với CSV/biểu đồ (Impaired driver hạng 1: 10.73% thô / 12.64% chuẩn hóa; Speed hạng 4 lên 3). Tôi giải thích được khoảng Wilson, chuẩn hóa trực tiếp và OR = 0,85. Còn cần xem lại công thức Mantel–Haenszel qua các tầng (Q6), rolling window theo giờ và kết quả kiểm tra độ vững D6 ở cuối Q5.
