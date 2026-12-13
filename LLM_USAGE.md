# Nhật ký sử dụng LLM

## 2026-11-06 - Codex

- **Yêu cầu:** Rà soát và hoàn thiện `01_collection_exploration.ipynb` theo yêu cầu của đồ án, gồm nguồn gốc và giấy phép dữ liệu, khảo sát biến số và biến phân loại, phân tích giá trị thiếu và nhãn giữ chỗ, quan hệ giữa các biến, biểu đồ, kiểm tra tiền xử lý, và một bản nháp đầy đủ của phần tóm tắt khảo sát.
- **Cách sử dụng câu trả lời:** Codex thêm các ô code khảo sát chạy được, biểu đồ có nhãn, các lệnh kiểm tra tính tái lập, một đoạn mô tả nguồn và giấy phép thận trọng, và một bản nháp rà soát có ghi rõ là có hỗ trợ của LLM. Thành viên phụ trách phải chạy lại notebook, kiểm tra mọi output và mọi thông tin về nguồn, sửa phần diễn giải theo hiểu biết của mình, và giải thích được từng dòng trước khi nộp.
- **Sinh viên chỉnh sửa/rà soát:** Sinh viên sẽ hoàn thành sau khi rà soát notebook đã chạy.

## 2026-11-20 - Codex

- **Yêu cầu:** Hoàn thiện notebook 01 sau khi rà soát và kiểm tra rằng notebook chạy được từ một bản sao mới của repository.
- **Hỗ trợ của AI:** Codex viết phần giải nén dữ liệu gốc và xuất file CSV đã kiểm tra, thêm phần kiểm tra tỷ lệ nhãn giữ chỗ theo tình trạng thương tích và điều kiện ánh sáng theo khung giờ, làm rõ nguồn gốc và giấy phép dữ liệu, và soạn các phát hiện khảo sát cùng phần Markdown giải thích.
- **Sinh viên rà soát:** Đang chờ. Các phát hiện và code ở trên có đóng góp của AI.

## 2026-11-20 - Codex (Q1 và Q2)

- **Yêu cầu:** Kiểm tra thỏa mãn các tiêu chí D của Q1 và Q2 trên bộ dữ liệu tai nạn Chicago dùng chung.
- **Hỗ trợ của AI:** Hỗ trợ phân tích và đối chiếu kết quả với các tiêu chí D của Q1 và Q2, xác định những nội dung đã đáp ứng, phát hiện các điểm còn thiếu sót và đề xuất hướng cải thiện để đảm bảo đáp ứng đầy đủ yêu cầu đánh giá.
- **Sinh viên rà soát:** đã rà soát và thấy Q1,Q2 thỏa mãn tiêu chí.


## 2026-11-20 - Codex (Q3–Q6)

- **Yêu cầu:** Chuẩn bị bản nháp notebook Q3–Q6 theo phân công câu hỏi của nhóm và kiểm tra với dữ liệu tai nạn đã xử lý.
- **Hỗ trợ của AI:** Codex lấy tập con dữ liệu trạm NOAA, viết và chạy code phân tích Q3–Q6, tạo biểu đồ, và soạn phần kết quả và hạn chế. Bản nháp Q4 dùng đầu vào chỉ gồm thông tin thời gian và chia tập theo thứ tự thời gian.
- **Sinh viên rà soát:** Đang chờ. Bản nháp này ghi nhận đóng góp của AI và không khẳng định rằng người phụ trách câu hỏi đã viết hay đã rà soát.

## 2026-11-20 - Codex (README và bài thuyết trình)

- **Yêu cầu:** Hoàn thiện README của đồ án và chuẩn bị file PDF cho bài thuyết trình 15 phút.
- **Hỗ trợ của AI:** Codex mô tả quy trình chạy các notebook, kiểm tra các tài liệu tham khảo công khai, và tóm tắt kết quả Q1–Q6 đã lưu vào README và bộ slide. Biểu đồ trong slide dùng số liệu từ output của notebook.
- **Sinh viên rà soát:** Đang chờ. Người trình bày cần kiểm tra các con số và giải thích phần phân tích của mình bằng lời của mình.


## 2026-12-06 - Codex (cập nhật slide Q1–Q2)

- **Yêu cầu:** Chỉ cập nhật nội dung Q1–Q2 trong file `slides.pdf` tiếng Anh hiện có, giữ nguyên phần của các thành viên khác.
- **Hỗ trợ của AI:** Đối chiếu slide Q1 với notebook; thay slide Q2 về đổi giờ bằng tỷ lệ thương tích ngày thường/cuối tuần và hiệu trong từng khung giờ. Chỉ sửa câu tóm tắt liên quan và bỏ nguồn NIST không còn dùng. Bộ slide gốc đã được sao lưu bên ngoài repository.
- **Sinh viên rà soát:** Đã rà soát slide với nội dung trong notebook Q2.

## 2026-11 - Claude (Kiệt: phân công, Q5–Q6, slide 8–10)

- **Yêu cầu:** Chia các phần việc còn lại cho các thành viên; hướng dẫn chạy đồ án trên VS Code (WSL) và GitHub Desktop; làm lại Q5–Q6 sau khi xóa bản nháp Codex trước đó; cập nhật dòng Q5–Q6 trong README và slide 8–10; kiểm tra kết quả sau khi merge.
- **Hỗ trợ của AI:** Claude soạn bảng phân công và các hướng dẫn cài đặt; viết và chạy notebook mới `02_analysis_q5_q6.ipynb` (gom nhóm nguyên nhân và loại va chạm, khoảng tin cậy Wilson, tỷ số nguy cơ, chuẩn hóa trực tiếp, odds ratio Mantel–Haenszel, kiểm tra độ vững) và soạn phần Markdown trả lời; dựng lại slide 8–10 từ kết quả notebook; sửa các lỗi chữ phát hiện khi rà soát; làm tài liệu ôn tập. Bản nháp Q5–Q6 của Codex ghi ở mục phía trên đã được xóa trong PR #2.
- **Sinh viên rà soát:** <Kiệt tự viết: đã đọc và kiểm tra những gì, đã sửa gì, phần nào giải thích được>

## 2026-12-13 - Codex (rà soát một phần Q3)

- **Yêu cầu:** Rà soát Q3, sửa một số chỗ để lời dẫn tiếng Anh dễ trình bày và cập nhật nhật ký LLM.
- **Hỗ trợ của AI:** Codex đề xuất cách đọc kết quả Q3, biên tập phần mô tả phép ghép và phần diễn giải có sẵn, đồng thời chỉnh biểu đồ để hiện thêm ước lượng dùng trọng số theo tổng số vụ. Giữ nguyên phép tính và dữ liệu phân tích.
- **Sinh viên rà soát:** Chờ Hải đọc lại, tự kiểm tra các thay đổi và ghi cách đã sử dụng hoặc điều chỉnh góp ý.
